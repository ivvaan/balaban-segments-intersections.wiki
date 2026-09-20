# Rectangles algorithm

> **Branch:** `degenerate_cases` only · in `master` the flag `-a32` selects [Bentley & Ottmann](Bentley-Ottmann)  
> **Level:** overview · [branch differences](Branches)

This algorithm finds segment intersections using **axis-aligned bounding rectangles** as a fast
candidate filter, then validates every candidate with an exact segment intersection check.

Selected with `-a32` on the command line, `_Algorithm::rectangles` in code.

Unlike pure rectangle-overlap reporting, the result is exact: each candidate pair is verified
through the collection API (`SSCurSegIntWith`), the same call the
[simple plane sweep](Simple-plane-sweep) uses.

## High-level idea

Each segment gets a bounding rectangle in `(x, y)`, from the min and max of its endpoint
coordinates. Two segments can intersect only if their rectangles overlap on both axes.

The algorithm sweeps along `X` over rectangle bounds and keeps the active rectangles in
`Y`-oriented structures:

- at a rectangle's start (`x_min`): query the structures for active rectangles overlapping it in
  `Y`, report the candidate pairs with deduplication, verify each one exactly, then insert the
  rectangle into the active structures;
- at its end (`x_max`): remove it from the active endpoint list and mark it deleted, for lazy
  cleanup of the tree node arrays.

## Data structures

Both live in `rectangles_isect.h`, inside `rect_find_intersections`.

### `SegmentTreeAndList::STree`

A segment tree over the `2N` `Y` endpoint ranks. It is used to locate the active rectangles
relevant to a `Y` position (`locate`) and to insert a rectangle's coverage interval
`[y_min_rank, y_max_rank)` (`insert_range`). How that insertion works is the interesting part —
see [approximate insertion](#approximate-insertion) below.

### `SegmentTreeAndList::TreeList<P = 4>`

A combined tree and linked list over the `Y` endpoint ranks. It maintains the active `Y`
endpoints in sorted order, lets the sweep iterate the endpoints between `y_min_rank` and
`y_max_rank` cheaply, and supports `list_insert`, `list_delete` and `get_next`. This is what
catches the additional overlapping candidates that are cheap to enumerate through active corners.

The tree is `2^P`-ary rather than binary. `P = 4` is the default: a wider tree is shallower and
more cache-friendly. `P = 3` has smaller constant factors and is better on small inputs.

## Approximate insertion

It is natural to read this algorithm as "find the pairs of bounding rectangles that overlap, then
check the segments of each such pair". The implementation does something slightly different, and
faster: each rectangle is inserted into the tree **wider in `Y` than it really is**.

Decomposing a rectangle's `Y` interval exactly means descending the tree to the precise boundary
and emitting a node at every level — up to `O(log n)` of them per side, which is what
`insert_left` and `insert_right` do. `insert_left_fast` and `insert_right_fast` stop after at most
two nodes each, covering the tail of the interval with a span wider than the interval itself.

The cost is that the broad phase now reports pairs whose rectangles do not actually overlap in
`Y`. More candidates means more exact segment checks afterwards. Nothing is ever *missed*, so the
answer stays correct.

The gain is twofold: the insertion itself is cheaper, and each rectangle occupies far fewer node
slots, so the per-node arrays are much smaller. **The memory saving is the larger of the two**,
and it more than pays for the extra checks — the widened insertion is worth roughly **20 %**
overall.

The exact versions are kept in the source alongside the fast ones, which makes the trade easy to
re-measure.

## Algorithm flow, as implemented

1. Build the sorted endpoint-rank arrays — `get_sorted_bounds(..., false)` for the `X` bounds and
   `get_sorted_bounds(..., true)` for the `Y` bounds.
2. Convert point ranks to rectangle ids.
3. Pre-pass over the `X` events to estimate the maximum occupancy of each tree node
   (`count_info`), and allocate compact per-node arrays from those counts.
4. Main `X` sweep. At a left endpoint: `coll.SetCurSeg(rect_id)`, query the tree path with
   `st.locate` and verify each candidate with `coll.SSCurSegIntWith(other)`, insert the
   rectangle's interval into the tree nodes with `st.insert_range`, insert both `Y` endpoints into
   the `TreeList`, then scan the active endpoints between the begin and end `Y` ranks and verify
   the remaining candidates. At a right endpoint: remove both `Y` endpoints from the `TreeList`
   and mark the rectangle removed, for lazy deletion from the node arrays.
5. Duplicate suppression: `dublicate_checker[other] == rect_id` prevents a pair from being
   reported twice.

## Correctness notes

The widened insertion described above produces **extra** candidate pairs but never loses one, and
every candidate is checked by exact geometry through `SSCurSegIntWith`. Over-reporting in the
broad phase is therefore invisible in the result.

Lazy deletion only delays physical removal from the node arrays. Removed rectangles are skipped
and compacted during `locate`.

## Complexity, in practice

With `N` segments and `C` candidate pairs generated by rectangle overlap:

- preprocessing and sorting — `O(N log N)`;
- sweep, candidate generation and verification — roughly `O(N log N + C)`.

Memory is linear, plus per-node storage sized to the peak occupancy measured in the first pass.

## Performance and degenerate cases

### Against Balaban fast

In practical tests [Balaban fast](Suboptimal-algorithm) is consistently several times faster than
`rectangles`. Speed is not why this algorithm is here.

### Robustness

Robustness on degenerate input is. The method reduces to pairwise exact segment checks after a
broad-phase rectangle filter, and degenerate rectangle-overlap situations are easy to handle
correctly.

That matters because of how the alternative had to be built. For the Balaban family, full
degeneracy handling required reducing line-segment processing to [integer
geometry](Degenerate-cases). With `rectangles`, robust handling can be implemented for
**floating-point** segment representations as well — which is the only practical option for

- circular arcs,
- other non-linear objects,

where an integer representation is significantly harder and may demand very high-precision
integer arithmetic beyond the 128-bit operations that are practically available — see
[Exact integer arithmetic](Exact-integer-arithmetic) for where that ceiling comes from.

### Against the simple sweep

On degeneracy robustness, `rectangles` is most comparable to the
[simple plane sweep](Simple-plane-sweep). The sweep can be faster in two regimes:

- **very sparse intersections** — on average at most ~0.5 intersections per segment;
- **very dense intersections** — more than `N/100` intersections per segment on average.

In both the advantage is usually moderate, about 1.5× to 2×. In the mid-range of
intersections-per-segment density `rectangles` is often faster, sometimes by a large margin.

## When to use it

When robustness on degenerate input is a primary requirement; when floating-point segment
representations must be supported robustly; when non-linear primitives such as arcs matter; or
when a rectangle-overlap broad phase suits the expected input family.

As with the other algorithms, the registrar type controls what is stored — count only,
per-segment statistics, or pairs and points. See [Intersection registrars](Intersection-registrars).

## Integration points

| Concern | Where |
|---|---|
| Main implementation | `rect_find_intersections` in `rectangles_isect.h` |
| Dispatch | `find_int`, `RegisterAllIntersection` in `test_coll.cpp` |
| CLI help | `options_base.h` (`A=32`) |
| Enum and name | `utils.h` — `_Algorithm::rectangles`, `alg_names` |
| Bounding boxes | `get_sorted_bounds`, `get_seg_min`, `get_seg_max` in the collections |

## See also

- [Simple plane sweep](Simple-plane-sweep) — the same final intersection test, no filter
- [Suboptimal algorithm](Suboptimal-algorithm) — faster, less robust
- [Degenerate cases](Degenerate-cases) — the integer route to the same robustness
- [Exact integer arithmetic](Exact-integer-arithmetic) — and its 128-bit ceiling
- [Bentley & Ottmann](Bentley-Ottmann) — what `-a32` means in `master`
- [Branches](Branches)
