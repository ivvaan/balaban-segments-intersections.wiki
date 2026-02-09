# Degenerate cases (integer segments)

This page describes how the *integer segment* implementation handles degenerate configurations that 
break the original Balaban algorithms.

> **Note on branch and project split**
>
> All functionality described on this page exists **only in the `degenerate_cases` branch**, not in `master`.
> The plan is to extract this branch into a separate project dedicated specifically to handling degenerate
> configurations for segment–intersection algorithms.
>
> In that new project:
>
> - The old implementation (function‑pointer–based SHF, `CIntersectionFinder`, etc.) will be **completely removed**.
> - Only a smaller subset of algorithms will be kept and maintained with full support for degeneracies.
>
> The `master` branch will continue to focus on a wider variety of algorithms and on the original
> non‑degenerate model. Because supporting all degenerate cases across *all* algorithms (and both
> implementations) would be too complex, the `master` and `degenerate_cases` branches are **not**
> intended to be merged.

The integer-geometry pipeline is used when segments are of type `intline` (see `-si` in `seg_int.cpp`) 
and represented as `TIntegerSegment` (integer endpoints, integer shifts). In this mode we can exploit 
exact integer predicates and a dedicated pre‑processing step to solve two otherwise fatal problems:

1. Overlapping / collinear segments that share a whole subsegment.
2. Multiple segment endpoints with the same X–coordinate (vertical stacks of events, "zero‑width" stripes).

## Core design principle: "What happens at the boundary stays at the boundary"

The key idea behind the degenerate-case handling is straightforward:

> **All intersections that occur exactly on a stripe boundary must be found and registered
> entirely inside the `InsDel` call for that boundary.**

When this rule is followed, the *main algorithm* (Split, Merge, FindR, etc.) never encounters
boundary-degenerate situations. From its point of view, the active list `L` is always correctly
ordered after `InsDel` returns, and the only intersections it needs to find are those that occur
strictly *inside* stripes — a much simpler problem.

In the earlier versions of the code, some boundary intersections were detected inside `InsDel`,
but others leaked into various other functions (e.g. `FindIntI`, `Split`, `Merge`), which greatly
complicated the logic. The current design centralizes **all** boundary intersection work in `InsDel`
(and its helpers `ReorderStep`, `EndInresect`, `AllIntCurLine`), keeping the generic algorithm
clean.

As a complementary measure, the `ActiveEndIntersect` helper (used by the main algorithm for
staircase intersection checks) skips intersections that lie exactly on the right stripe boundary
when the flag `cur_seg_pt_on_right_bound` is set. This avoids double-counting: the boundary
intersection was already found by `InsDel`.

Additionally, the `line_segments` collection flag is set to `state_true` for the integer collection.
This tells the algorithm to check intersections in only one directions (up or down from a staircase
step).


## 1. Overlapping segments and the `remaper` pre‑processor

### Problem

The original Balaban algorithms (both "fast" and "optimal") assume that:

- No two segments share a whole subsegment.
- Intersections are isolated points, not overlapping 1D intervals.

If two or more segments lie on the same line and overlap, these assumptions are violated:

- A single "intersection" becomes a whole interval.
- Ordering and splitting logic based on point intersections starts to misbehave.
- It becomes unclear how to attribute overlapping regions to original segments.

### Approach: segment splitting and remapping

To fix this, the integer implementation introduces a **pre‑processing and remapping layer**, implemented in `remaper.h` and used from `CIntegerSegmentCollection<IntersectionRegistrator>` (`int_lines_coll.h`).

Conceptually:

1. The original set of integer segments is analyzed for **collinearity and overlap**.
2. Whenever two (or more) segments share a non‑empty overlapping subsegment, that subsegment is **split out** as a separate segment in a *new* collection.
3. Each new segment in this normalized collection keeps a **back‑reference**: it knows *all* original segments of which it is a piece.
4. After this step:
   - There are no pairs of distinct segments that overlap along a 1D interval.
   - Any remaining degeneracy is only at endpoints (common endpoints or intersection points).
5. The Balaban algorithm (fast / optimal) runs on this normalized collection.
6. Whenever the algorithm reports an intersecting *pair of new segments*, the remaper expands that into **all pairs of original segments** whose pieces were 
merged into those new segments.

### Implementation sketch

The mapping logic is encapsulated in `CRemaper` (see `remaper.h`) and integrated into `CIntegerSegmentCollection`:

- Construction / initialization:
  - `CIntegerSegmentCollection::CIntegerSegmentCollection(const CollectionOptions& co, Segment* c, IntersectionRegistrator* r)`
  - `CIntegerSegmentCollection::FromIntSegVect(std::vector<TIntegerSegment>& v, IntersectionRegistrator* r)`

  Both call through to `NoRemapInit`, which populate the segment and point arrays.

After this, `nSegments = remaper.get_N()`, `collection = segments.data()`, `pts = points.data()` provide the **non-normalized** segment and point arrays used by algorithms that don't need normalization (trivial, simple sweep).

- Optional remapping of reported pairs:
  - `TurnRemapOn()` (called from `Prepare()`) toggles a mode where the collection is **normalized** and `register_pair` is redirected to `reg_remapped_pair`, which forwards to `remaper.register_pair(s1, s2)`.
  - In non‑remapped mode, `register_pair` just calls `registrator->register_pair(s1, s2)` directly.

- Querying original segments:
  - `TIntegerSegment& get_original_segment(uint4 s)` returns the original `TIntegerSegment` for a normalized segment index, using the remaper when active.

The effect is that the **core algorithm never sees overlapping segments**: it operates on a set where collinear overlaps are split into disjoint pieces. All responsibility for mapping back to the original set is isolated in `CRemaper` and the `CIntegerSegmentCollection::register_pair` indirection.

#### TurnRemapOn, normalization and overlap registration

When `TurnRemapOn()` is called (from inside the collection's `Prepare()` phase), it does **more** than just normalize the segment set.

During remapping, `CRemaper` also **detects and registers overlapping (collinear) intersections** directly within `prepare_remap`. When a segment becomes active on a supporting line and overlaps segments already active on that same line, those overlapping pairs are registered immediately.

From a purist's point of view this slightly breaks the clean separation between:

- a "pure" preparation step (`Prepare`), and
- the actual intersection search (`find_intersections`).

However, this design has an important advantage:

- Overlapping intersections represent **an entire shared subsegment**, not a single point. They are fundamentally different from ordinary point intersections.
- By handling them during remapping — when the full 1D overlap information is still available — the code avoids having to reconstruct this information later.
- The caller can switch the registrator attached to the segment collection *before* calling `TurnRemapOn()` and switch it back after, to **record overlapping intersections in a special way**, distinct from ordinary point intersections.

So `TurnRemapOn()` serves a dual role: it both normalizes the collection (eliminating overlaps for the core algorithm) and gives you a controlled place to detect and specially register those overlapping intersections while the full 1D overlap information is still available.

## 2. Multiple endpoints with identical X ("zero‑width stripes")

### Problem

Balaban's algorithms assume that the plane is partitioned into **vertical stripes** between distinct X‑coordinates of segment endpoints. If many endpoints share the same X, and we naïvely treat each event separately, we get:

- A large number of stripes of **zero width** (same left and right X).
- Very complicated local behavior inside these degenerate stripes.
- Unreliable behavior of split/merge logic that assumes positive width, e.g. for ordering and intersection detection inside a stripe.

For real coordinates this is "rare but catastrophic"; for integer coordinates with small ranges (e.g., the `-si` mode with constrained `range_for_int_seg`) it becomes **extremely common** and must be handled directly.

### Core idea: collapse all same‑X events into a single "multi‑event" boundary

Instead of having many independent zero‑width stripes at the same X, we:

1. Detect all endpoints that share the same X.
2. Collapse all of them into a **single boundary with a multi‑event list**.
3. At this boundary, inside a single `InsDel` call, we:
   - Remove segments whose **right endpoint** is on the boundary.
   - Reorder and find intersections among passing segments (`ReorderStep`).
   - Find all boundary intersections (`AllIntCurLine`):
     - Between *vertical* segments "inside" the boundary.
     - Between vertical segments and segments passing through the boundary.
     - Between vertical segments and non-vertical endpoints on the boundary.
     - Between non-vertical endpoints sharing the same Y on the boundary (`LastFirstInt`).
     - Between non-vertical endpoints and passing segments.
   - Insert segments whose **left endpoint** is on the boundary.
   - Search for intersections of newly inserted segments in ancestor staircases (`FindIntI`).

This collective handling is implemented inside `CIntegerSegmentCollection` and is centered around the `InsDel` method and its helpers, *not* in the generic algorithm implementation.

### Representing multiple endpoints: `ENDS` layout

The integer collection overrides `PrepareEndpointsSortedList` and the way endpoint ranks are interpreted.

Key data structures in `CIntegerSegmentCollection`:

- `TIntegerVect* pts` – array of integer points (`(x,y)`).
- `uint4* ENDS` – endpoint "ranks" with additional encoding:
  - For ordinary endpoints, `ENDS[rank]` is just a point index `pt` (`< 2*nSegments`).
  - For **multi‑event** entries, `ENDS[rank]` stores a *list head* encoded via `mark_multiple(...)`.
- Helper functions:
```
static bool  is_last(uint4 pt); 
static bool  is_first(uint4 pt); 
static uint4 get_segm(uint4 pt); 
static uint4 first_point(uint4 s); 
static uint4 last_point(uint4 s); 
bool  is_multiple(uint4 pt) const; 
auto  mark_multiple(uint4 pt) const; 
auto  unmark_multiple(uint4 pt) const; 
constexpr static uint4 list_stop = std::numeric_limits<uint4>::max();
```


Construction of `ENDS` (see `Prepare()`):

1. Start from a sorted list `tmpENDS` of all endpoints (sorted by `pts[pt].x`, `pts[pt].y`, plus tie‑breaks for vertical vs non‑vertical, first vs last, and angular ordering).
2. Group endpoints with the same X:
   - For groups of size 1, keep a simple entry in `ENDS` and remember its final rank in `tmp`.
   - For groups of size > 1:
     - Copy that group into a *secondary region* of `ENDS`, starting at index `D_last`.
     - At the main `ENDS[ne_pos]` position, store `mark_multiple(D_last)` – this is a pointer into the group.
     - Append `list_stop` after the group to mark its end.
     - Fill `tmp` so that `seg_L_rank` / `seg_R_rank` can still be constructed in the usual way.

As a result, `PointAtRank(rank)` returns either:

- A normal endpoint index (`pt < 2*nSegments`), or
- A **multi‑event marker** (`is_multiple(pt)` is true), in which case the real per‑endpoint list lives in `ENDS[unmark_multiple(pt) .. until list_stop]`.


### Moving `InsDel` into the segment collection

In the "real" (floating‑point) collections, the generic algorithm owns the endpoint insertion/removal logic (`InsDel`) and relies on a very simple endpoint model.

For integer segments with multi‑events, this is no longer viable:

- At a multi‑event boundary we must:
  - Update the active list `L`;
  - Preserve/adjust ordering of non‑vertical segments (including "passing" segments);
  - Handle vertical segments and their special intersection patterns;
  - Register **all** intersections among segments sharing the same X line.

This kind of heavy geometric logic would completely break the separation of concerns in the new template‑based design if it lived in the algorithm class.

Therefore, **`InsDel` is implemented in the segment collection itself**, specifically in `CIntegerSegmentCollection`, which has direct access to integer geometry helpers and the merged endpoint data.

### `InsDel` logic in `CIntegerSegmentCollection`

The main entry point (called from the algorithms, e.g. `CFastIntFinder::InsDel`) is:

```
template<class IntersectionFinder, class ProgramStackRec> 
void InsDel(IntersectionFinder& i_f, uint4& L_size, int4* L, uint4 end_rank, ProgramStackRec* stack_pos);
```


- If `PointAtRank(end_rank)` is an **ordinary endpoint**, we delegate to `InsDelOrdinary`:
```
void InsDelOrdinary(..., uint4 pt, ...) 
{ 
    auto sn = get_segm(pt); 
    if (is_last(pt)) { // remove segment sn from L 
        // ... remove ... 
        ReorderStep(E, L_size, L); 
        EndInresect(pt, L_size, L); 
    } else { // insert 
        ReorderStep(E, L_size, L); 
        EndInresect(pt, L_size, L); 
        // optionally call i_f.FindIntI(...) 
        // insert sn into L by vertical order at this X 
    } 
}
```

`ReorderStep` (optional, guarded by `TURN_ON_ADDITIONAL_ORDER`) can reverse sublists of segments with identical `YAtX_frac` to guarantee a consistent “passing order” when segments share the same Y at the boundary.

- If `PointAtRank(end_rank)` is a **multi‑event marker**:

```
auto pt = PointAtRank(end_rank); 
if (is_multiple(pt)) { 
    DelStep(end_rank, L_size, L);
    auto f = unmark_multiple(pt);
    ReorderStep(E, L_size, L);
    AllIntCurLine(f, L_size, L);
    InsStep(f, L_size, L);

    if (stack_pos->isnot_top()) {
      // find intersections for all inserted and vertical segments in ancestor staircases
      for (uint4 i = f, cur_pt = ENDS[f]; cur_pt != list_stop; cur_pt = ENDS[++i]) {
        if (is_first(cur_pt)) {
          auto sn = get_segm(cur_pt);
          SetCurSegAndPoint(sn);
          i_f.FindIntI(*this, sn, stack_pos);
        }
      }
    }
} else { InsDelOrdinary(...); }
```

Steps in more detail:


### Steps in detail

#### 1. `DelStep(end_rank, L_size, L)`

Removes from `L` all segments whose **right endpoint** is at this boundary (i.e., `seg_R_rank[s] == end_rank`), since they end on this vertical line and are no longer active to the right.

#### 2. `ReorderStep(E, L_size, L)`

For groups of segments that have the same value of `YAtX_frac` at the boundary X‑coordinate, `ReorderStep` **reverses their sub‑order** and **registers all pairwise intersections** within each such group.

This handles the following situation: when two or more mutually intersecting segments share the same Y at a boundary, their vertical order immediately to the left of the boundary is the exact reverse of the order to the right. `ReorderStep` flips the order and simultaneously records these intersections.

`ReorderStep` is **always enabled** in the current code (there is no conditional guard). It serves a dual purpose:

- **Reordering**: ensures that the active list `L` reflects the correct vertical order to the right of the boundary.
- **Intersection detection**: registers all pairwise intersections among segments that share the same Y at the boundary, because these are exactly the segments that intersect at this X.

The implementation:
```
void ReorderStep(int4 x, uint4 L_size, int4* L) 
{ 
    for (uint4 i = 0, j; i < L_size; i = j) {
        j = i + 1; 
        while (j < L_size && 0 == (collection[L[i]].YAtX_frac(x) <=> collection[L[j]].YAtX_frac(x))) 
            ++j; 
        if (j > i + 1) { 
            std::reverse(L + i, L + j); 
            for (uint4 k = i; k + 1 < j; ++k) 
                for (uint4 m = k + 1; m < j; ++m) 
                    register_pair(this, L[k], L[m]); 
        } 
    } 
}
```


#### 3. `EndInresect(pt, L_size, L)` (ordinary endpoints only)

For a single (non-multi-event) endpoint, finds all segments in `L` that pass exactly through that endpoint's coordinates and registers the intersections. This ensures that an intersection of a passing segment with an endpoint that lies exactly on it is detected at the boundary, inside `InsDel`.
```
void EndInresect(uint4 pt, uint4 L_size, int4* L) 
{ 
    auto& p = pts[pt]; 
    for (uint4 i = 0; i < L_size; ++i) { 
        auto& s = collection[L[i]]; 
        if (s.point_pos(p) == 0) 
            register_pair(this, L[i], get_segm(pt)); 
    } 
}
```


#### 4. `AllIntCurLine(f, L_size, L)` (multi-event boundaries)

Registers **all intersections at this X line**:

- **Non-vertical endpoint vs non-vertical endpoint**: `LastFirstInt` detects groups of non‑vertical endpoints that share the same Y on this boundary and registers all pairs within each group.
- **Non-vertical endpoint vs passing**: for each non-vertical endpoint, finds segments in `L` that pass exactly through that point and registers the pairs.
- **Vertical–vertical**: registers intersections between overlapping vertical segments stacked at the same X.
- **Vertical vs passing**: for each vertical segment, finds segments in `L` whose Y‑range overlaps the vertical segment and registers the pairs.
- **Vertical vs non-vertical endpoint**: for each vertical segment, finds non-vertical endpoints whose Y falls within the vertical segment's range and registers the pairs.

#### 5. `InsStep(f, L_size, L)`

Gathers non‑vertical segments whose **left endpoints** lie on this boundary and merges them into `L` while preserving vertical ordering at this X using an exact integer comparison:

```
    auto is_below = [coll = this->collection, pts = this->pts](int4 sL, int4 sI) {
        auto&s = coll[sL];
        auto cmp = s.under(pts[first_point(sI)]);
        if (cmp != std::strong_ordering::equal)
            return cmp == std::strong_ordering::less;
        return 0 < s.shift % coll[sI].shift;
    };
```



This ensures segments are correctly ordered by their value at the boundary and by angular (turn) order when they share the same point.

#### 6. Ancestor staircase intersections

If there are ancestor staircases (`stack_pos->isnot_top()`), for each non-vertical segment that **starts** at this boundary, `SetCurSegAndPoint` is called followed by `i_f.FindIntI`. This detects intersections of newly active segments with the hierarchical staircases maintained by the Balaban algorithm.

### How boundary handling simplifies the main algorithm

Because `InsDel` handles all boundary intersections, the main algorithm's intersection checks (`ActiveEndIntersect`, `IsCurSegIntWith`, etc.) can skip intersections that fall exactly on the right stripe boundary. This is controlled by the `cur_seg_pt_on_right_bound` flag:
```
template<bool is_way_up> 
bool ActiveEndIntersect(int4 s_) const 
{ 
    auto pp = collection[s_].point_pos(active_end); 
    if (pp == 0) 
        return !cur_seg_pt_on_right_bound; // already found by InsDel 
    if constexpr (is_way_up) 
        return (pp < 0); 
    else 
        return (pp > 0); 
};
```


This design keeps the **generic algorithm** free of integer‑geometry details and puts all 
boundary intersection handling inside `CIntegerSegmentCollection` where it has access to 
exact predicates (`YAtX_frac`, `point_pos`, `under`, `exact_on`, etc.).

### Vertical ordering at boundaries

```
template<bool is_right> bool XBelow(int4 s1, int4 s2, int4 X) const; 
bool LBelow(int4 s1, int4 s2) const; // at B 
bool RBelow(int4 s1, int4 s2) const; // at E
```


These functions define the vertical order of segments at a given boundary, including a consistent tie‑break when segments intersect exactly at that X.

### Intersection checks used by the algorithm

- `TrivCurSegIntWith(int4 s)`: trivial pairwise test for integer segments.
- `SSCurSegIntWith(int4 s)`: strict shared‑X intersection test for 1D‑overlapping projections and line intersection, used in trivial/simple‑sweep style algorithms.

- Incremental "current segment vs staircase / vs L" checks are expressed via:
  - `IsIntersectsCurSegDown(int4 s)`, `IsIntersectsCurSegUp(int4 s)`
  - `FindCurSegIntDownWith(...)`, `FindCurSegIntUpWith(...)`

These take into account the current **stage** of the algorithm (`stage_split`, `stage_bubble`, `stage_merge`), active bounds (`B`, `E`), and special cases such as right stumps (`is_rstump`).

This allows the Balaban algorithms to operate with the same control structure as in the real‑coordinate case, but with exact integer decisions even in heavily degenerate configurations.


## 3. What is supported

Currently, the integer pipeline handles **ALL the possible degenerate cases**:

- Collinear overlapping segments (via remapping & splitting).
- Arbitrary numbers of endpoints sharing the same X (multi‑events at a vertical boundary).
- Vertical segments, including:
  - Vertical–vertical stacks,
  - Vertical vs passing segments,
  - Vertical vs endpoints at the same X.
- Mixed configurations of the above.
- Zero‑length segments — segments whose begin and end are the same (point-segments).


### mem_save algorithm

The **memory‑saving variant** of the fast algorithm (`mem_save`) is **not supported** in the degenerate integer case.

This variant has its own, more complicated `InsDel` implementation tightly coupled to the original, non‑degenerate assumptions (single endpoints per X, no multi‑event boundaries, no overlap pre‑processing). Adapting it to:

- multi‑event boundaries (collapsed same‑X endpoints),
- vertical segment handling on a single X‑line,
- and the remapped, overlap‑free integer collections,

would significantly increase its complexity and defeat its original purpose as a *minimal* memory‑usage demonstration.

In practice, `mem_save` mainly serves to show that the fast algorithm can be implemented with  smaller per‑segment memory footprint; 
it is unlikely to be useful in real applications compared to the regular fast and optimal variants, which **do** support degenerate integer cases.