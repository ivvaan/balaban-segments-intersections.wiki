# New implementation (templates)

> **Branch:** both branches · the two branches differ substantially; differences flagged inline  
> **Level:** overview · [branch differences](Branches)

The algorithms never touch coordinates. They work with **integer indices** — segment numbers and
endpoint numbers — and ask a *segment collection* every geometric question they have. The
collection is a template parameter, so those questions are resolved at compile time and inline,
with no indirection.

```cpp
template<class SegmentsColl>
void find_intersections(SegmentsColl& segments);
```

This is the difference from the [Old implementation](Old-implementation), where the same
questions went through function pointers and `void*` segments. Two consequences matter more than
the speed:

- the compiler sees through the whole call chain and can specialize the inner loops;
- **all geometry lives in one place**, so a collection can change what "below", "under" or
  "intersects" mean without a line of algorithm code changing. That is what made
  [degenerate-case handling](Degenerate-cases) possible in `degenerate_cases`.

## The `SegmentsColl` contract

**[degenerate_cases]** the contract is written down in the code as C++20 concepts in
`collection_base.h`, layered so that each algorithm requires only what it uses:

```
SegCollCore ──┬─ TrivialSegColl                      (CTrivialIntFinder)
              ├─ SweepSegColl                        (CSimpleSweepIntFinder)
              └─ BalabanSegCollBase ─┬─ FastSegColl ─── ParallelSegColl
                                     └─ OptimalSegColl
```

Those concepts are the authoritative list; the table below is the readable version of it.

**[master]** there are no concepts — the requirement is plain duck typing, and a missing method
shows up as a template error deep inside the finder.

### Endpoint and segment numbering

Segments are numbered `0 … N−1`. Endpoints are numbered by the collection, which must provide

```cpp
static bool  is_last(uint4 pt);   // is this the right-hand endpoint?
static uint4 get_segm(uint4 pt);  // which segment does it belong to?
```

The encoding is the collection's own business, and the four collections use different ones:

| Collection | begin | end | `is_last` | `get_segm` |
|---|---|---|---|---|
| `CLine1SegmentCollection` | `2i` | `2i+1` | `pt & 1` | `pt >> 1` |
| `CLine2SegmentCollection` | `4i` | `4i+2` | `pt & 2` | `pt >> 2` |
| `CArcSegmentCollection` | `6i` | `6i+3` | `pt & 1` | `pt / 6` |
| `CGraphSegmentCollection` | `2i` | `2i+1` | `pt & 1` | `pt >> 1` |

The odd-looking strides exist so that `GetX(pt)` is a single array read: the endpoint number is
also an offset into the packed segment array.

**[degenerate_cases]** `CIntegerSegmentCollection` uses `2i` / `2i+1` and adds
`first_point(s)`, `last_point(s)`, `other_point(pt)`.

### Methods

| # | Method | Purpose |
|---|---|---|
| 1 | `SetCurStripe(left, right)` | set both bounds of the current vertical stripe |
| 2 | `SetCurStripeLeft(left)` | set the left bound only |
| 3 | `SetCurStripeRight(right)` | set the right bound only |
| 4 | `LBelow(s1, s2)` | is `s1` below `s2` on the **left** stripe boundary? |
| 5 | `RBelow(s1, s2)` | is `s1` below `s2` on the **right** stripe boundary? |
| 6 | `SetCurPoint(s)` | make the **begin point of segment `s`** the current point. **[degenerate_cases]** named `SetCurPointAtBeg` |
| 7 | `UnderCurPoint(s)` | is segment `s` under the current point? |
| 8 | `PrepareEndpointsSortedList(epoints)` | fill a caller-allocated array with all endpoint numbers sorted by `X` |
| 9 | `SetCurSeg(s)` | make `s` the current segment, unclipped |
| 10 | `SetCurSegCutBE(s)` | make `s` current, clipped to **both** stripe bounds |
| 11 | `SetCurSegCutBeg(s)` | make `s` current, clipped to the left bound |
| 12 | `SetCurSegCutEnd(s)` | make `s` current, clipped to the right bound |
| 13 | `SetCurSegAndPoint(s)` | make `s` current and its begin point the current point |
| 14 | `TrivCurSegIntWith(s)` | full intersection test against `s`, register — used by the trivial algorithm |
| 15 | `SSCurSegIntWith(s)` | full intersection test against `s`, register — used by the simple sweep |
| 16 | `FindCurSegIntUpWith(s)` | test against the stair `s` above, register; returns whether they intersect |
| 17 | `FindCurSegIntDownWith(s)` | the same, downwards |
| 18 | `FindCurSegIntUpWith(first, last)` | walk stairs upwards from `first`, registering, and return the first stair that does **not** intersect |
| 19 | `FindCurSegIntDownWith(first, last)` | the same, downwards |
| 20 | `IsIntersectsCurSegUp(s)` | test against `s` above **without** registering — optimal algorithm only |
| 21 | `IsIntersectsCurSegDown(s)` | the same, downwards |
| 22 | `SortAt(pt, n, L)` | sort `n` entries of `L` by their `Y` on the vertical line through endpoint `pt` |
| 23 | `GetSegmNumb()` | number of segments |
| 24 | `GetRegistrator()` / `SetRegistrator(r)` | access the [registrar](Intersection-registrars) |
| 25 | `get_sentinel(is_top)` | index of the bottom or top [sentinel](Sentinels-and-guards) — **optional** |
| 26 | `get_coll_flag(flag)` | compile-time collection properties, see below |

The range overloads 18 and 19 exist so that the collection, not the algorithm, owns the loop over
stairs. A collection that knows its own representation can do that loop far better than generic
code — this is where the `chopped_Y` trick of
[Intersecting pairs only](Intersecting-pairs-only-algorithm) lives.

`get_sentinel` is genuinely optional: its presence is detected at compile time
(`has_sentinels<SegmentsColl>`), and the algorithms generate different code depending on the
answer. **[master]** only `CLine2SegmentCollection` actually provides it — in
`CLine1SegmentCollection` it is commented out, and the arc and graph collections never had it.

### Compile-time flags

```cpp
static constexpr _Coll_flag_state get_coll_flag(_Coll_flags flag);
```

`_Coll_flag_state` is `state_true`, `state_false` or `state_unimplemented`; `_Coll_flags` is
`line_segments` or `needs_SetCurSegCutBE_at_start`.

- `line_segments` — may the algorithms assume a segment crosses a [staircase](Staircase) in one direction
  only? `true` lets several loops stop after the first miss.
- `needs_SetCurSegCutBE_at_start` — does the collection cache values in `SetCurSegCutBE` that the
  algorithm must prime with an extra call? Collections that cache `Y` values must answer `true`.

> An older interface exposed a plain `static constexpr bool is_line_segments`. It is gone from
> both branches — the declarations are still in the sources, commented out, directly above each
> `get_coll_flag`.

## The collections

### `CLine1SegmentCollection` — `lines1_collection.h`

Line segments as `origin + t·shift`, `0 ≤ t ≤ 1`. Selected with `-sL`.
Caches `Y` at the right stripe bound in `chopped_Y` when the registrar does not ask for
intersection points, and answers intersection queries by comparing those cached values.
`needs_SetCurSegCutBE_at_start` is `true` because of that cache.

### `CLine2SegmentCollection` — `lines2_collection.h`

Line segments as `y = a·x + b`, `x1 ≤ x ≤ x2`. Selected with `-sl`.
`Y` at `X` is one multiply-add, and `GetX(pt)` is a plain array read. **[master]** this is the
only collection with working sentinels.

### `CArcSegmentCollection` — `arcs_collection.h`

Circular arcs: the upper or lower part of a circle cut by a vertical strip. Selected with `-sa`.
Reports `line_segments = state_false`, which turns off every early-exit that assumes
monotonicity — a pair of arcs can intersect twice.

### `CGraphSegmentCollection` — `graph_collection.h`

Edges of a cycle through `N` vertices. Selected with `-sg`, and only together with `-dr`.
Consecutive edges share a vertex, so this collection is a small, contained example of a
degenerate configuration being handled inside the collection.

### `CIntegerSegmentCollection` — `int_lines_coll.h` **[degenerate_cases]**

Integer coordinates and exact predicates. Selected with `-si`. Always provides sentinels.

It reports `line_segments = state_true`, keeping the monotonicity optimizations on even on
degenerate input. What makes that possible is the design rule the whole branch is built around —
[*what happens at the boundary stays at the boundary*](Degenerate-cases#core-design-principle-what-happens-at-the-boundary-stays-at-the-boundary):
every degeneracy is dealt with inside the [`InsDel`](InsDel-and-bubbling-up) call for its vertical
line, so `Split` and [`Merge`](Merge) see only the non-degenerate interior of a stripe and can run
at full speed. `InsDel`, `GetEndsListFirst` and `GetEndsListNext` are the one part of this
interface whose requirements are not obvious from a signature — they are specified under
[the contract](InsDel-and-bubbling-up#the-contract-for-a-collection-of-your-own).

## Which algorithm needs what

| Algorithm | Class | Needs | Branch |
|---|---|---|---|
| [Trivial](Trivial-algorithm) | `CTrivialIntFinder` | 9, 14, 23 | both |
| [Simple sweep](Simple-plane-sweep) | `CSimpleSweepIntFinder` | 8, 9, 15, 23 | both |
| [Fast](Suboptimal-algorithm) | `CFastIntFinder` | 1–19, 22–26 | both |
| [Optimal](Optimal-algorithm) | `COptimalIntFinder` | 1–26 — everything Fast needs plus 20 and 21 | both |
| [Memory-saving](Suboptimal-with-smaller-memory-usage) | `CMemSaveIntFinder` | 1–19, 22–26 | `master` |
| [Parallel](Suboptimal-parallel) | `CFastIntFinder`, threaded overload | as Fast, plus a clone constructor and `combine_reg_data` | both |

The optimal algorithm is the one that needs 20 and 21: an *inherited* stair must be tested
without registering, because the intersection it would report was already reported by the
ancestor staircase that owns that stair.

## Class hierarchy

**[master]**

```
CommonImpl                      new_int_finder.h
 │   prepare_ends, FindR, FindRNoChecks, MultipleCutting, SISFindR,
 │   FindInt, FindIntI, GetDivPow, SearchInStripLineSeg/NonLineSeg, CSentinel
 ├── CFastIntFinder             fast_finder.h
 │     Split / Split4LineSeg / Split4NonLineSeg, Merge, InsDel, SearchInStrip
 │    └── COptimalIntFinder     optimal_finder.h
 │          its own FindR, Split, Merge, InsDel, FindInt, FindIntI
 └── CMemSaveIntFinder          mem_save_finder.h
       Split, Merge, InsDel, SearchInStrip over a single alternating-fill L
```

Note that `Split`, `Merge` and `InsDel` are **not** in `CommonImpl`: they differ per variant, and
that is exactly what the variants are. `CommonImpl` owns the stripe-cutting control flow and the
pieces that all variants share.

`CTrivialIntFinder` and `CSimpleSweepIntFinder` are standalone — they inherit nothing.

**[degenerate_cases]**

```
CFastIntFinder                  fast_finder.h    (no base class; CommonImpl is gone)
 └── COptimalIntFinder          optimal_finder.h
```

`prepare_ends`, `FindR`, `FindRNoChecks`, `MultipleCutting`, `SISFindR`, `FindInt` and `FindIntI`
all moved into `CFastIntFinder`, and they are ordinary member functions rather than the static
templates taking an `IntersectionFinder&` that `master` uses.

## Who owns the endpoint arrays

This is the change most likely to trip you up when moving between branches.

**[master]** the finder owns them. `CommonImpl::prepare_ends(segments)` builds `ENDS`, `SegL`,
`SegR`, computes the maximum and average number of segments on a vertical line, and sets
`LR_len = max_segm_on_vline + 3` (the `+3` leaves room for sentinels and guards).

**[degenerate_cases]** the **collection** owns them. `CollectionBase::Prepare()` builds `ENDS`,
`seg_L_rank`, `seg_R_rank` and returns

```cpp
struct PrepareResult { uint4 nEvents; uint4 max_segm_on_vline; double avr_segm_on_vline; };
```

and stripe bounds are passed as **ranks** into that array rather than as endpoint numbers. For
`CIntegerSegmentCollection` the two differ: several endpoints may share one rank, which is what
[multi-events](Degenerate-cases) are.

## Using it

```cpp
// pick a registrar and a collection
SimpleCounter reg;
CLine1SegmentCollection<SimpleCounter> coll(n, segment_array, &reg);

// the trivial and simple-sweep finders need no preparation
CSimpleSweepIntFinder simple;
simple.find_intersections(coll);

// everything Balaban-based does
CFastIntFinder fast;
fast.prepare_ends(coll);
fast.find_intersections(coll);

auto n_int = reg.get_stat();
```

`prepare_ends` is a separate call on purpose — see [Usage](Usage).

## See also

- [Usage](Usage)
- [Old implementation](Old-implementation) — what this replaced, `master` only
- [Degenerate cases](Degenerate-cases) — what this design made possible
- [Intersection registrars](Intersection-registrars)
- [Suboptimal algorithm](Suboptimal-algorithm) · [Optimal algorithm](Optimal-algorithm)
