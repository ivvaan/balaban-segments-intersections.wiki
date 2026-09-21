# SearchInStrip Procedure: Terminal Stage of the Algorithm

> **Branch:** both branches  
> **Level:** internals · [branch differences](Branches)

This page describes the [New implementation](New-implementation). The
[Old implementation](Old-implementation) keeps the recursive, paper-faithful version described
under *Early approach* below.

## Overview

The `SearchInStrip` procedure is the **terminal (base) procedure** of the recursive Balaban algorithm. It executes at the deepest recursion levels when:

- The current vertical stripe contains **no segment endpoints**
- The stripe **will not be further subdivided**
- All remaining active segments **cross the entire stripe** from left to right

## Primary Task

Given an **ordered set L** of segments crossing the left boundary of the current stripe, sorted by their vertical ordering at the left edge (denoted as **<_l**):

**Find** all intersection points within the stripe **and** reorder L according to the vertical ordering at the right stripe boundary (denoted as **<_r**).

The resulting reordered set is denoted as **R**.

The vertical ordering at the right boundary of the current stripe **R** equals the vertical ordering at the left boundary of the next stripe **L**.

## Two Implementation Paths

The implementation is optimized into **two different functions** depending on segment type:

### Non-line segments — `SearchInStripNonLineSeg`

**Early Approach** (original paper-based implementation):

Used the same recursive logic as higher recursion levels, but without stripe subdivision:

1. Extract a [staircase](Staircase) D from L (a subset of segments used for intersection detection)
2. Find all intersections between D and remaining segments L'
3. Recursively apply the procedure to L' to get R'
4. Merge R' with D to produce final result R

**Modern Optimization** (current implementation):

Replaced recursion with iteration and eliminated the merge step:

**Step 1: Replace recursion with iteration**
- Recursion → Loop-based processing
- **Benefit**: Lower memory usage, better compiler optimization opportunities

**Step 2: Eliminate merge phase**
- After all iterations, the result consists of **multiple ordered subsequences** (one per staircase)
- These subsequences are individually sorted by **<_r**, but not globally ordered
- **Solution**: Apply a single **quicksort** instead of merging **m** ordered sequences 
of totally **n** segments

**Trade-off**: 
- **Old**: O(**m n**) - **m** merge of pre-sorted sequences O(**n**) each
- **New**: O(**n** log **n**) quicksort (suboptimal sorting, but no merge overhead)
- **Net result**: Faster due to elimination of complex merge logic and staircase management

**Practical note**: 
- Cases where **n** > 4 segments occur **extremely rarely** during normal execution
- Cases with **n** ≈ **N** (total segments number) only happen in specially constructed distributions (e.g., [Circle](Circle-distribution) )
- Therefore, the quicksort provides quite a bit of a speed up in practice

### Line segments — `SearchInStripLineSeg`

**Key Mathematical Observation**:

For two line segments **q <_l s** (**<_l** vertical order on the left strip boundary) in the current stripe,
ordering them by **<_r** (vertical order on the right strip boundary) is **equivalent** to testing for intersection in the stripe:

```
s and q intersect in the strip  ⟺ q <_l s and s <_r q
(under conditions: non-degeneracy)

```

**What this means**:
- At the **left edge**: segments are sorted by **<_l** (precondition)
- At the **right edge**: segments must be sorted by **<_r**
- **Intersection detection = vertical order reversal detection**

**Algorithm**:

Simple **[insertion sort](https://en.wikipedia.org/wiki/Insertion_sort)** with intersection detection procedure as a comparison mechanism.

**How intersection sort works**:
- We inserting segments in **<_l** order. So currently inserting segment is greater when all 
previously resorted segments **q** according to **<_l** (**q <_l s**).
- When inserting segment **s**, we compare it with previously sorted segments **q** using the intersection test, 
- If segments **intersect** (detected via intersection check), then **s <_r q**  → reorder **s** **q**, continue with next **q**
- If segments **don't intersect**, then **q <_r s** holds → no reorder, stop
- **The reordering process itself discovers all intersections**

Once again, the Algorithm uses intersection detection as vertical order reversal detection.
Interestingly, the [Intersecting-pairs-only](Intersecting-pairs-only-algorithm) modification does the opposite: 
by caching the Y coordinates of the segments on the strip's right boundary, the intersection-finding 
procedure is seamlessly replaced by an equivalent fast **<_r** comparison.

## Why SearchInStrip is Critical

This procedure represents **the deepest recursion level** of the entire algorithm:

- **Called frequently**: at every leaf of the recursion tree, and `SISFindR` calls it once per
  unit-width stripe over a whole range (see [Cut-dispatching functions](Cut-dispatching-functions))
- **Heavily optimized**: separate implementations for line and non-line segments

**[master]** both functions live in `CommonImpl` (`new_int_finder.h`); each finder's
`SearchInStrip` picks between them with `if constexpr` on
`get_coll_flag(_Coll_flags::line_segments)`. **[degenerate_cases]** they moved into
`CFastIntFinder` (`fast_finder.h`).

Even small inefficiencies here accumulate to noticeable slowdowns across millions of calls.

## Related Procedures

- [**`Split`**](Split) — splits `L`, at the left stripe boundary, into a staircase and the rest `L'`
- [**`Merge`**](Merge) — the inverse, at the right stripe boundary
- [**`InsDel`**](InsDel-and-bubbling-up) — maintains the active set as endpoints are passed
- **`FindInt`** — searches a staircase up and down around one location

## See also

- [Staircase](Staircase) — the structure `D` above, and the `Q` array it lives in
- [Suboptimal algorithm](Suboptimal-algorithm) — the recursion this terminates
- [Split](Split) — the same ideas one level up
- [Cut-dispatching functions](Cut-dispatching-functions) — how execution gets here
- [Intersecting pairs only](Intersecting-pairs-only-algorithm) — the inverse trick
- [Circle distribution](Circle-distribution) — the case that makes `n ≈ N` here

