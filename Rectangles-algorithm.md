# Rectangles Algorithm

## Overview

This algorithm finds segment intersections using **axis-aligned bounding rectangles** as a fast candidate filter, then validates candidates with exact segment intersection checks.

In the project it is available as algorithm flag:

- `A=32` in CLI (`-a32`)
- `_Algorithm::rectangles` in code

Unlike pure rectangle-overlap reporting, this implementation remains exact because each candidate pair is verified through the collection API (`SSCurSegIntWith`).

---

## Implementation Status

- At the moment, this algorithm is implemented only in the `degenerate_cases` branch.

---

## High-Level Idea

For each segment, define its bounding rectangle in `(x, y)` by min/max endpoint coordinates.  
Two segments can intersect only if their bounding rectangles overlap in both axes.

The algorithm performs an **X-sweep** over rectangle endpoints and maintains active rectangles in Y-oriented structures:

1. On rectangle start (`x_min`):
   - Query structures for active rectangles that overlap in Y.
   - Report candidate pairs (with deduplication), then verify exact segment intersection.
   - Insert current rectangle into active structures.
2. On rectangle end (`x_max`):
   - Remove rectangle from active endpoint list.
   - Mark it deleted for lazy cleanup in tree node arrays.

---

## Data Structures

Implementation is in `rectangles_isect.h` (`rect_find_intersections`), with two internal structures:

### 1) `SegmentTreeAndList::STree`
A segment tree over Y ranks (`2N` endpoint ranks), used to:

- locate active rectangles relevant to a Y position (`locate`)
- insert rectangle coverage interval `[y_min_rank, y_max_rank)` (`insert_range`)

The implementation uses fast interval decomposition (`insert_left_fast`, `insert_right_fast`) for better constants/cache behavior.

### 2) `SegmentTreeAndList::TreeList<P=4>`
A combined tree + linked-list structure over Y endpoint ranks, used to:

- maintain active Y endpoints in sorted order
- quickly iterate endpoints between `y_min_rank` and `y_max_rank`
- support `list_insert`, `list_delete`, `get_next`

This captures additional overlapping candidates that are cheap to enumerate through active corners.

---

## Algorithm Flow (as implemented)

1. Build sorted endpoint-rank arrays:
   - X bounds: `get_sorted_bounds(..., false)`
   - Y bounds: `get_sorted_bounds(..., true)`
2. Convert point ranks to rectangle IDs.
3. Pre-pass over X events to estimate per-tree-node max occupancy (`count_info`) and allocate compact node arrays.
4. Main X-sweep:
   - If left endpoint:
     - `coll.SetCurSeg(rect_id)`
     - query tree path (`st.locate`) and verify with `coll.SSCurSegIntWith(other)`
     - insert current rectangle interval into tree nodes (`st.insert_range`)
     - insert both Y endpoints into `TreeList`
     - scan active endpoints between begin/end Y ranks and verify remaining candidates
   - If right endpoint:
     - remove both Y endpoints from `TreeList`
     - mark rectangle as removed (lazy deletion from node arrays)
5. Duplicate suppression:
   - `dublicate_checker[other] == rect_id` prevents repeated pair reporting.

---

## Correctness Notes

- Tree insertion uses a faster decomposition that may introduce **extra rectangle candidates**.
- This does **not** affect correctness because every candidate is checked by exact geometry (`SSCurSegIntWith`).
- Lazy deletion only delays physical removal from node arrays; removed rectangles are skipped and compacted during locate.

---

## Complexity (practical view)

Let:

- `N` = number of segments
- `C` = number of generated candidate pairs (rectangle overlap candidates)

Then practical cost is:

- preprocessing/sorting: `O(N log N)`
- sweep + candidate generation/verification: approximately `O(N log N + C)`

Memory is linear plus per-node storage sized by observed peak occupancy (precomputed in the first pass).

---

## Practical Performance and Degenerate Cases

### Relative speed vs Balaban fast

- In practical tests, `Balaban fast` is consistently several times faster than `rectangles`.

### Robustness to degeneracies

- The key strength of `rectangles` is robustness for degenerate input.
- The method naturally reduces to pairwise exact segment checks after broad-phase rectangle filtering.
- Degenerate rectangle-overlap situations are easy to handle correctly.

For the Balaban family, full degeneracy handling required reducing line-segment processing to integer geometry.  
With `rectangles`, robust handling can be implemented for floating-point segment representations as well.

This is especially important for:

- circular arcs
- other non-linear objects

For such objects, integer representations are significantly harder and may require very high-precision integer arithmetic beyond practically available 128-bit operations.

### Comparison with simple sweep

In terms of degeneracy robustness, `rectangles` is most comparable to `simple sweep`.

`simple sweep` can be faster in two regimes:

1. **Very sparse intersections**: on average, at most ~0.5 intersections per segment.
2. **Very dense intersections**: more than `N/100` intersections per segment on average.

In those regimes, the speed advantage is usually moderate (about `1.5x–2x`).

In the mid-range of intersections-per-segment density, `rectangles` is often faster, sometimes by a large margin.

---

## Integration Points

- Main implementation: `rectangles_isect.h` → `rect_find_intersections`
- Dispatch: `test_coll.cpp` (`find_int`, `RegisterAllIntersection`)
- CLI help: `options_base.h` (`A=32`)
- Enum/name: `utils.h` (`_Algorithm::rectangles`, `alg_names`)

---

## When to Use

This algorithm is useful when:

- robustness for degenerate cases is a primary requirement;
- floating-point segment representations must be supported robustly;
- non-linear primitives (e.g., arcs) are important;
- a broad-phase based on rectangle overlap is beneficial for the expected input family.

As with other algorithms, registrar type controls what is stored (count only, per-segment stats, pairs/points).