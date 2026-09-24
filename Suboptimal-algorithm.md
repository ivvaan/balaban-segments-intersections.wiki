# Suboptimal (“fast”) algorithm

> **Branch:** both branches · differences flagged inline  
> **Level:** overview · [branch differences](Branches)

This is the algorithm called "Intermediate" in the original paper by Ivan J. Balaban:
"Ivan J. Balaban, An optimal algorithm for finding segments intersections", Proc. 11th
ACM Symposium on Computational Geometry, p.211–219, June 05–07, 1995.
(see the paper for figures and the formal description: https://dl.acm.org/doi/pdf/10.1145/220279.220302)

This page uses the paper's terminology and focuses on implementation details and
practical improvements used in this codebase.

## Terminology

This wiki uses the paper's word **[staircase](Staircase)** for the monotone chain of pairwise
non-intersecting segments that `Split` extracts, and **stair** for one of its elements. The source code and some
of the figures call the same thing a *ladder*; the two words mean the same here. `L` is the
**active list**, `<`<sub>`l`</sub> and `<`<sub>`r`</sub> the vertical orders on the left and right
stripe boundaries.

## Overview
The algorithm works with the list of endpoints sorted by X: `p[0..2N-1]`. The main
recursive procedure (named `TreeSearch` in the paper) is implemented as `FindR` in
the code. `FindR` processes a vertical stripe `[l, r]` (endpoints `p[l]`..`p[r]`)
and manipulates three integer arrays of segment indices: `L`, `Q` and `R`.

- `L` — active list of segments that cross the left boundary of the current stripe;
  stored in Y order at the left boundary (<<sub>l</sub> - Y order along the vertical line through p[l]).
- `Q` — the staircases produced by `Split`; `Q` stores the stairs of
  the current and ancestor calls (stacked). See [Staircase](Staircase) for the properties of a
  staircase, the layout of `Q` and why a single `VC(S)`-sized array holds the whole stack.
- `R` — temporary storage used during `Merge` (some variants avoid `R`; see
  Suboptimal-with-smaller-memory-usage).

The arrays are sized from the **vertical cardinality** VC(S) — the largest number of segments
crossing any single vertical line. It is measured while the endpoints are sorted, together with
the *average* number of segments on a vertical line, which the stripe-cutting heuristics use
later (see [Cut-dispatching functions](Cut-dispatching-functions)).

**[master]** `CommonImpl::prepare_ends` computes `LR_len = VC(S) + 3`. The `+3` is headroom for
[sentinels and guards](Sentinels-and-guards); the arrays themselves are allocated by each
finder's `find_intersections`, which also leaves one cell in front of `L` and `R`. In the
[Old implementation](Old-implementation) the same job is done by `prepare_ends` plus `AllocMem`.

**[degenerate_cases]** the measurement moved into the collection: `CollectionBase::Prepare()`
returns a `PrepareResult` carrying the event count, `max_segm_on_vline` and the average.

High-level pseudocode (same structure as the paper)


```
// precondition: L is ordered according to <_l
TreeSearch(L,Q,l,r) //finds intersections of in a vertical strip [l,r] and gets R set
                    //ordered according to <r stored in L
begin
  // Recursion exit stage
  if r-l==1 SearchInStrip(L,Q,l,r)  // stripe without endpoints;  
         return;                    //reorder L according to <r return.

  //Split stage
  Split (L,Q,l,r) // split L into a new staircase D (push to Q) and a new L   
                  //find D vs L intersections 

  //Stripe division stage
  m=(l+r)/2
  TreeSearch(L,Q,l,m)
  InsDel(L,Q,m) // insert/delete segment with endpoint p[m] into/from L; 
                //bubble inserted segment up the stack and find internal intersections 
  
  TreeSearch(L,Q,m,r)

  //Merge stage (see the Merge page)
  Merge(L,Q,l,r) // pop staircase D from Q, 
                 //find intersections with non-spanning segments  of L and D, 
                 //merge D and L (into R), swap R/L
end
```

You can look at the figure 6 in the article to get a picture how the algorithm works. 

If you compare the procedure above and the procedure TreeSearch p.215 in the article, 
you can find that now steps 5,10 and 11 are omitted. 
It is because dealing with intersections of internal (see the article for the definition) 
segments are solved very different more effective way. 

## Bubbling up

The paper keeps an explicit set `I` of the segments that lie entirely inside a stripe, and threads
it through `TreeSearch`. The implementation does not build that set. When a segment is inserted into
`L` — inside `InsDel` — the staircases it can be internal for are exactly the ones on the recursion
stack, so the code walks that stack instead, from the current call towards the root, and searches
each staircase for which the segment is internal. The stack is available as a linked list of
`ProgramStackRec` records, one per `FindR` frame.

That is the "very different, more effective way" mentioned above: nothing has to be built, stored,
passed down or merged back, because the information is already in hand at the one moment it is
needed. The search itself is `FindIntI`.

**[master]** `CommonImpl::FindIntI` (`new_int_finder.h`), `COptimalIntFinder::FindIntI`
(`optimal_finder.h`), `CIntersectionFinder::FindIntI` / `optFindIntI` (`intersection_finder.cpp`).
**[degenerate_cases]** `CFastIntFinder::FindIntI` (`fast_finder.h`).

See [InsDel and bubbling up](InsDel-and-bubbling-up) for the code, the cost, the meaning of "up",
and what the `degenerate_cases` branch does differently.

Now let's take a look to the stripe subdivision stage. 

## Stripe subdivision strategy (practical tuning)
- The paper describes binary subdivision of the stripe; the implementation uses a
  more adaptive strategy that may:
  - not subdivide (repeat `Split`) if a large number of intersections are
    discovered on `Split`, or
  - subdivide into 2, 4, or even many parts at the top level (for short segments),
  depending on heuristics.

### Rationale:
  - For distributions with many intersections (e.g., Random, O(N²) pairs),
    repeating `Split` without subdividing may be profitable (and this actually boosts performance): the cost of `Split`
    can be amortized by the intersections it finds.
  - For distributions with very short segments (Short distribution), deep recursion
    produces many empty staircases near the top of recursion; in such cases a
    broader initial subdivision (up to 16 or more in practice)
    reduces recursion depth and improves throughput. The implementation measures
    and adapts using statistics collected in `prepare_ends` (average vertical
    cardinality) and uses a heuristic threshold to decide subdivision granularity.

- Heuristic used for choosing "repeat Split" vs subdivide:
  - If the number of intersections found during `Split` |Int(D, L)| is larger
    than `|L| + cut_margin` the code sets a flag `dont_cut_stripe`. In the new
    implementation `cut_margin` is defined (see `CommonImpl::cut_margin` in
    `new_int_finder.h`). When `dont_cut_stripe` is true the procedure avoids
    subdividing at the next cut stage and may call `Split` again instead.
  - The accounting behind that comparison — what repeating `Split` costs, what it earns, and
    why the estimate is allowed to be rough — is set out in
    [Split](Split#stripe-cutting-decision), which is where the flag is actually set.

## Limiting repeated `Split`

Repeating `Split` without bound would break the theoretical guarantee, so the number of
  consecutive repetitions has to be capped. **Only the optimal algorithm actually does this** —
  `max_call` is 32 in `COptimalIntFinder` and 16 in the [Old implementation](Old-implementation).
  The fast variant deliberately does not: the call that would pass a limit into `FindR` is
  commented out in `CFastIntFinder::find_intersections`, and `FindRNoChecks` recurses without a
  counter. `get_max_call()` in `new_int_finder.h` is left over from that experiment and is not
  called. This is a speed-for-guarantee trade, and it is
  independent of the extra logarithm in O(N log² N + K), which comes from
  [bubbling up](InsDel-and-bubbling-up#where-the-second-logarithm-comes-from) and not from repeated
  `Split`. See [Optimal algorithm](Optimal-algorithm).

## Code pointers

**[master]**

| Concern | Where |
|---|---|
| Endpoint preparation, VC statistics | `CommonImpl::prepare_ends` — `new_int_finder.h` |
| Stripe-cutting control flow | `CommonImpl::FindR`, `FindRNoChecks`, `MultipleCutting`, `SISFindR` — `new_int_finder.h` |
| Staircase search around one location | `CommonImpl::FindInt` — `new_int_finder.h` |
| Bubbling up | `CommonImpl::FindIntI` — `new_int_finder.h`, see [InsDel and bubbling up](InsDel-and-bubbling-up) |
| Split, Merge, InsDel, SearchInStrip | `CFastIntFinder` — `fast_finder.h` |
| Terminal stripe | `CommonImpl::SearchInStripLineSeg`, `SearchInStripNonLineSeg` — `new_int_finder.h` |
| Old implementation | `CIntersectionFinder<true/false>::FindR`, `Split`, `Merge`, `FindIntI` — `intersection_finder.cpp` |

**[degenerate_cases]**

All of the above live in `CFastIntFinder` (`fast_finder.h`) as ordinary member functions;
`CommonImpl` does not exist. Endpoint preparation moved into the collection —
`CollectionBase::Prepare` in `collection_base.h`.

**Both**

| Concern | Where |
|---|---|
| Test harness, collection creation | `test_coll.cpp` |
| SVG output | `write_SVG` in `test_coll.cpp`; HTML template in `seg_int.cpp`, **[degenerate_cases]** in `svg_player.html` — see [SVG output](SVG-output) |

## Relation to Balaban's paper

The overall structure is the paper's: staircase splitting, recursive stripe processing, merging.
The differences are engineering ones.

- The explicit set `I` of internal segments is replaced by the bubbling-up search described above
  (steps 5, 10 and 11 of `TreeSearch` on p. 215 disappear).
- The stripe is not always halved; see the subdivision heuristics above and
  [Cut-dispatching functions](Cut-dispatching-functions).
- The recursion stops early, at a stripe narrower than `min_strip_width` endpoints, rather than
  at width 1.
- There are variants that trade memory for speed in both directions — see
  [Suboptimal algorithm with smaller memory usage](Suboptimal-with-smaller-memory-usage).

## See also

- [Staircase](Staircase) — the central data structure and the `Q` array
- [Split](Split) — the procedure that does most of the work
- [Merge](Merge) — the closing stage, and which intersections it is responsible for
- [InsDel and bubbling up](InsDel-and-bubbling-up) — advancing `L`, and `FindIntI` in full
- [SearchInStrip](Search-in-strip) — the bottom of the recursion
- [Cut-dispatching functions](Cut-dispatching-functions) — how the subdivision decision is acted upon
- [Sentinels and guards](Sentinels-and-guards) · [SetCurSeg functions](SetCurSeg-functions)
- [Optimal algorithm](Optimal-algorithm) — the same skeleton with staircase inheritance
- [Suboptimal, parallel](Suboptimal-parallel) · [Suboptimal, smaller memory](Suboptimal-with-smaller-memory-usage)
- [Fantastic speed for the Random distribution](Fantastic-speed-for-Random-distribution)

## Reference

Balaban, I. J. (1995). *An optimal algorithm for finding segments intersections.*
Proc. 11th ACM Symposium on Computational Geometry, 211–219.
[ACM Digital Library](https://dl.acm.org/doi/pdf/10.1145/220279.220302)
