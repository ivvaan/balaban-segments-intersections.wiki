This is the algorithm called "Intermediate" in the original paper by Ivan J. Balaban:
"Ivan J. Balaban, An optimal algorithm for finding segments intersections", Proc. 11th
ACM Symposium on Computational Geometry, p.211–219, June 05–07, 1995.
(see the paper for figures and the formal description: https://dl.acm.org/doi/pdf/10.1145/220279.220302)

This page uses the paper's terminology and focuses on implementation details and
practical improvements used in this codebase.

Overview
--------
The algorithm works with the list of endpoints sorted by X: `p[0..2N-1]`. The main
recursive procedure (named `TreeSearch` in the paper) is implemented as `FindR` in
the code. `FindR` processes a vertical stripe `[l, r]` (endpoints `p[l]`..`p[r]`)
and manipulates three integer arrays of segment indices: `L`, `Q` and `R`.

- `L` — active list of segments that cross the left boundary of the current stripe;
  stored in Y order at the left boundary (<<sub>l</sub> - Y order along the vertical line through p[l]).
- `Q` — ladder / staircase elements produced by `Split`; `Q` stores stairs for
  the current and ancestor calls (stacked).
- `R` — temporary storage used during `Merge` (some variants avoid `R`; see
  Suboptimal-with-smaller-memory-usage).

The arrays are sized using the vertical cardinality VC(S) — the maximal number of
segments crossing any vertical line for the set `S`. The allocator (`AllocMem`)
computes `LR_len = VC(S) + 1` (see `prepare_ends` in `CFastIntFinder` / `CommonImpl`)
and allocates `L`, `Q`, and `R` accordingly.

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
  Split (L,Q,l,r) // split L into new staircase D (push to Q) and new L   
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

Key implementation notes and differences from the paper
-----------------------------------------------------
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


Now we don't use _I_ (a set of internal segments for the current staircase), instead we use segments "bubbling up" when inserting the segment into L inside InsDel function. 

The key observation is: when the segment _s_ inserted into L inside InsDel function it can be internal only for currents staircase or staircases above it in the procedure call stack. So the structure named ProgramStackRec is used to keep linked list of necessary data for all the procedure calls above current.  The necessary data contain position of Q delimiting current staircase from staircases above and the index of right bound of the current stripe.  So the segment _s_ is "bubbling up" through the procedure call stack using ProgramStackRec list until it encounter the stripe having right bound index bigger than right endpoint of _s_. That means we have found the first staircase for which _s_ is internal and for all staircases above it _s_ is internal too. Then the segment _s_ continues to "bubble up" but in each step we search its intersection with current staircase using the procedure for the internal segment described in the article.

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
Stripe subdivision strategy (practical tuning)
---------------------------------------------
- The paper describes binary subdivision of the stripe; the implementation uses a
  more adaptive strategy that may:
  - not subdivide (repeat `Split`) if a large number of intersections are
    discovered on `Split`, or
  - subdivide into 2, 4, or even many parts at the top level (for short segments),
  depending on heuristics.

- Rationale:
  - For distributions with many intersections (e.g., Random, O(N^2) pairs),
    repeating `Split` without subdividing may be profitable (and this actually boosts perfomance): the cost of `Split`
    can be amortized by the intersections it finds .
  - For distributions with very short segments (Short distribution), deep recursion
    produces many empty staircases near the top of recursion; in such cases a
    broader initial subdivision (e.g., 4 or more parts, up to 16 in practice)
    reduces recursion depth and improves throughput. The implementation measures
    and adapts using statistics collected in `prepare_ends` (average vertical
    cardinality) and uses a heuristic threshold to decide subdivision granularity.

- Heuristic used for choosing "repeat Split" vs subdivide:
  - If the number of intersections found during `Split` |Int(D, L)| is larger
    than `|L| + cut_margin` the code sets a flag `dont_cut_stripe`. In the new
    implementation `cut_margin` is defined (see `CommonImpl::cut_margin` in
    `new_int_finder.h`). When `dont_cut_stripe` is true the procedure avoids
    subdividing at the next cut stage and may call `Split` again instead.

Practical constants and limits
------------------------------
- `LR_len = VC(S) + 1` is computed by `prepare_ends` (see `CommonImpl::prepare_ends`).
  `VC(S)` is approximated from endpoints during preparation; this bounds L/Q/R sizes.
- Repeating `Split` unboundedly may break theoretical guarantees; the optimal
  implementation limits the number of consecutive `Split` calls without division
  (see `max_call` constants in `intersection_finder` / `optimal_finder`).
  The note in `Optimal-algorithm.md` is relevant: limit repetitions to preserve
  O(N log N + K) bound.

Code pointers (where to look)
----------------------------
- New implementation (template SHF)
  - High-level control and heuristics: `CommonImpl` / `CFastIntFinder` / `COptimalIntFinder`
    in `new_int_finder.h`, `fast_finder.h`, `optimal_finder.h`.
  - `prepare_ends`, `Split`, `FindR`, `Merge`, `InsDel` are implemented across
    `CommonImpl`, `CFastIntFinder` and `COptimalIntFinder`.
- Old implementation (function-pointer SHF)
  - `CIntersectionFinder<true/false>` methods implemented in `intersection_finder.cpp`.
  - `FindR`, `Split`, `Merge`, `FindIntI` illustrate the bubbling and binary search logic.
- Test harness and collection creation: `test_coll.cpp` (`create_test_collection`, `delete_test_collection`,
  `find_intersections`, registrator glue).
- Visualization / debug: `write_SVG` (in `test_coll.cpp`) and `seg_int.cpp` (SVG HTML template).

Relation to the Balaban paper
-----------------------------
- The implementation preserves Balaban's overall structure: staircase splitting,
  recursive stripe processing and merging. The main practical differences are
  engineering choices:
  - replace explicit `I` sets with bubbling-up searches via `ProgramStackRec`,
  - adaptive stripe subdivision heuristics (repeat `Split` vs subdivide into many parts),
  - memory/performance tradeoffs (variants with and without `R`).

Notes and suggestions
---------------------
- To understand detailed low‑level behavior, inspect `Split`, `FindInt`, `FindIntI`
  and `Merge` in both `intersection_finder.cpp` (old implementation) and
  `fast_finder.h` / `optimal_finder.h` (new implementation). The binary search
  inside `FindIntI` and the use of `father_loc` in the optimal variant are
  especially important for performance on the "Mixed" distribution.
- The code contains several compile‑time and runtime knobs (e.g. `inherit_each`,
  `max_call`, `cut_margin`) that tune behavior; see the header constants in
  `optimal_finder.h` and `new_int_finder.h`.

References
----------
- Balaban, I. J. (1995). An optimal algorithm for finding segments intersections.
  Proc. 11th ACM Symposium on Computational Geometry, 211–219.
- See repository files listed above for concrete implementation and comments.
