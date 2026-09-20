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

This wiki uses the paper's word **staircase** for the monotone chain of pairwise non-intersecting
segments that `Split` extracts, and **stair** for one of its elements. The source code and some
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
  the current and ancestor calls (stacked).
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

  //Merge stage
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

> **Which way is "up".** Throughout this wiki *up* means **towards the root of the recursion**,
> that is towards the outer, older calls and the staircases they own. In the code that direction
> is `stack_pos->prev`. This is the same sense as the everyday "the exception propagates up the
> call stack", and it matches a recursion tree drawn with its root at the top. It is the opposite
> of a memory-layout diagram in which the newest frame sits on top — that picture is not used
> here.

### Differences from the paper
- The implementation omits the paper's explicit `I` set (internal segments) and
  replaces it with a *"bubbling up"* approach. When a segment `s` is inserted
  into `L` (inside `InsDel`), it can be internal only for the current staircase
  or for staircases above it in the recursion stack. To locate those staircases
  efficiently the code keeps a linked stack of staircase descriptors:
  `ProgramStackRec` (see `new_int_finder.h` / `fast_finder.h` / `intersection_finder.h`).

- Bubbling up is implemented by walking `ProgramStackRec` from the current
  call upwards until the first staircase whose right bound exceeds `s`'s right
  endpoint is found. From that point upward `s` is internal for each staircase,
  and the code searches intersections with each such staircase. This logic is
  implemented in `FindIntI` / `optFindIntI` (see `intersection_finder.cpp` and
  `fast_finder.h` for the new implementation).


Implementation "bubbling up" part can be written this way

```
void FindIntI(uint4 r_index, ProgramStackRec * stack_pos, PSeg seg)
{
 //"bubbling up" the segment seg, r_index is the index of its right endpoint
  while (stack_pos->right_bound <= r_index)
    stack_pos = stack_pos->prev;// go from bottom to top and find first staircase
                                //for which seg is internal.
  int4 l, r, m, QB, QE = stack_pos->Q_pos;
  for (stack_pos = stack_pos->prev; stack_pos; stack_pos = stack_pos->prev)
  // for all staircases above find intersections with seg.
  {
    l = QB = stack_pos->Q_pos;
    r = QE + 1;
    // current staircase stairs have indexes greater than l and smaller than r 
    while ((r - l)>1)// binary search
    {
      m=(r+l)/2;
      if (_Under(Scoll[Q[m]], seg))//checks if stair #m is under seg
        l = m;
      else
        r = m;
    }
    // now l is position of the segment seg in the current staircase
    // defined by QB and QE
    FindInt(QB, QE, l, seg);// find intersections of current staircase with seg
                            // using l
    QE = QB; // move staircase bound to parent staircase
  };
}

```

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
  called. This is a speed-for-guarantee trade: the fast variant is O(N log² N + K) anyway, so
  there is less to protect. See [Optimal algorithm](Optimal-algorithm).

## Code pointers

**[master]**

| Concern | Where |
|---|---|
| Endpoint preparation, VC statistics | `CommonImpl::prepare_ends` — `new_int_finder.h` |
| Stripe-cutting control flow | `CommonImpl::FindR`, `FindRNoChecks`, `MultipleCutting`, `SISFindR` — `new_int_finder.h` |
| Staircase search around one location | `CommonImpl::FindInt` — `new_int_finder.h` |
| Bubbling up | `CommonImpl::FindIntI` — `new_int_finder.h` |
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
| SVG output | `write_SVG` in `test_coll.cpp`, HTML template in `seg_int.cpp` |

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

- [Split](Split) — the procedure that does most of the work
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
