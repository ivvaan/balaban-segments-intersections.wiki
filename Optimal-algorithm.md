# Optimal Algorithm

> **Branch:** both branches · differences flagged inline  
> **Level:** overview · [branch differences](Branches)

## Overview

This implementation is based on the original paper by Ivan J. Balaban: "An optimal algorithm for finding segments intersections," Proceedings of the Eleventh Annual Symposium on Computational Geometry, pp. 211–219, June 5–7, 1995, Vancouver, British Columbia, Canada. ([Available from ACM Digital Library](https://dl.acm.org/doi/pdf/10.1145/220279.220302))

The optimal algorithm builds on all improvements described in the [Suboptimal Algorithm](Suboptimal-algorithm) documentation, including:
- Segment "bubbling up" to efficiently find internal intersections
- Adaptive stripe subdivision strategy for improved performance

The key enhancement is inheritance of ancestor staircase segments, which reduces the recursion depth and achieves O(N log N + K) complexity.

## Key Differences from the Paper

The original paper's splitting procedure for the optimal algorithm is unnecessarily complicated. Specifically, Condition 3 (p. 216) is redundant and has been removed from this implementation.

Additionally, instead of inheriting one stair in four as the paper suggests, this implementation
inherits roughly one in sixteen. The constant is `inherit_each`: **15** in the New implementation
(`optimal_finder.h`) and **16** in the [Old implementation](Old-implementation). The first stair
inherited is at `inherit_offset = inherit_each / 2`, and every `inherit_each`-th stair after it.
This trades a slightly more complex staircase for a shallower recursion.

## Recursion depth control

The [suboptimal algorithm](Suboptimal-algorithm) may repeat `Split` on the same stripe instead of
cutting it, whenever `Split` found enough intersections to pay for itself. Left unbounded that
breaks the complexity guarantee, so the optimal algorithm caps the number of consecutive
repetitions at `max_call`: **32** in `optimal_finder.h`, **16** in the
[Old implementation](Old-implementation). `FindR` also tightens the cap as it descends — it
subtracts 2 (or 4, when cutting into four parts) on each level.

This is the one place where the two variants really differ in kind: the fast variant applies no
such cap at all, which is part of why it is O(N log² N + K) rather than O(N log N + K).

## Optimal Split Procedure

The optimal Split procedure constructs a new staircase D and updates the active segment list L using the parent staircase F and the current L. The procedure follows these steps:

### Initialization
1. Set the first inherited stair (specifically, the stair at position `inherit_offset`) as the *candidate to inherit*
2. Initialize the constructed staircase D as empty (with an implicit sentinel as the *last stair*)
3. Initialize the *current segment* as the first segment in L

### Main Loop

Repeat until both the parent staircase F and the active list L are exhausted:

1. **Inherit steps from parent staircase:** While the *candidate to inherit* is positioned "left below" the *current segment* (see definition below):
   - Add the *candidate to inherit* to staircase D, making it the new *last stair*
   - Advance the *candidate to inherit* by `inherit_each` positions (approximately every 16 stairs)

2. **Process current segment:**
   - If the *current segment* has an endpoint inside the current stripe, **or** it intersects the *last stair*, **or** it intersects the *candidate to inherit*:
     - Add it to the new L (segments not covering the stripe or needing further processing)
   - Otherwise:
     - Add it to staircase D, making it the new *last stair*
   
   - Advance to the next segment in L

### Definition

**Segment s1 is "left below" segment s2** if s1 is positioned below s2 on the left vertical boundary of the current stripe.

## Adaptive Strategy: Suboptimal Fallback

An additional performance optimization uses the suboptimal (faster) procedures when the parent staircase is "small" — that is, when it has fewer than `big_staircase_threshold` stairs (currently 64 in the new implementation, 128 in the old implementation).

This hybrid approach leverages the strengths of both algorithms:
- For small parent staircases, the simpler suboptimal procedures are faster
- For large parent staircases, the optimal procedures reduce recursion depth

## Performance on the Mixed distribution

The [Mixed distribution](Mixed-distribution) was added specifically to build a case where the
optimal algorithm wins: one third nearly x-parallel "long" segments, two thirds "short" ones.
That combination produces the deep recursion with large staircases that staircase inheritance is
designed for.

### Performance results

[[/img/fast_vs_optimal.png|alt=Fast (suboptimal) versus optimal on the Mixed distribution]]

Running time divided by `N`. The two curves cross at roughly **N = 1.1·10⁷**: below that the
suboptimal variant wins, above it the optimal one does, and the gap widens from there. So the
optimal algorithm needs **millions** of segments before it comes out ahead. See
[Mixed distribution](Mixed-distribution#where-the-crossover-is) for the exact parameters and for
how far the crossover has moved over time.

On this distribution the optimal algorithm also outperforms
[Bentley & Ottmann](Bentley-Ottmann).

**Practical note:** the Mixed distribution is highly artificial and does not resemble real-world
data. For practical use the suboptimal (fast) algorithm remains the recommendation.

## Code Pointers

**New implementation** — `COptimalIntFinder` in `optimal_finder.h`, in both branches.

The methods are plain overrides and carry **no `opt` prefix**: `FindR`, `Split`, `Merge`,
`InsDel`, `FindInt`, `FindIntI`. The `opt*` names belong to the Old implementation only.
Constants: `inherit_each`, `inherit_offset`, `big_staircase_threshold`, `max_call`, `undef_loc`.
The inheritance bookkeeping lives in the `father_loc` array: a negative or zero entry marks an
*original* stair, a positive one an *inherited* stair and also records where it sat in the parent
staircase, which is what lets `FindIntI` start its binary search in a range of `inherit_each`
rather than the whole staircase.

**[master] Old implementation** — `CIntersectionFinder<is_line_seg>::optFindR`, `optSplit`,
`optMerge`, `optFindInt`, `optFindIntI`, `optInsDel` in `intersection_finder.cpp`.

Two structural notes about `COptimalIntFinder`:

- it has its **own** `FindR`, and does not use `FindRNoChecks`, `MultipleCutting` or `SISFindR`
  (see [Cut-dispatching functions](Cut-dispatching-functions)). It either repeats `Split`, or
  cuts the stripe into 2, or into 4;
- it has **no parallel version** and no `from`/`to` overload, so `-a16` always runs the fast
  variant.

## See also

- [Suboptimal algorithm](Suboptimal-algorithm) — the foundation; read it first
- [Split](Split) — including the inheriting variant
- [Cut-dispatching functions](Cut-dispatching-functions) — how this algorithm's `FindR` differs
- [Mixed distribution](Mixed-distribution) — the test case above
- [Old implementation](Old-implementation) — where the `opt*` names come from
- [Branches](Branches)