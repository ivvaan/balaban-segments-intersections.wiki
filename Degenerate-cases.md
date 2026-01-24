# Degenerate cases (integer segments)

This page describes how the *integer segment* implementation handles degenerate configurations that break the original Balaban algorithms.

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

The integer-geometry pipeline is used when segments are of type `intline` (see `-si` in `seg_int.cpp`) and represented as `TIntegerSegment` (integer endpoints, integer shifts). In this mode we can exploit exact integer predicates and a dedicated pre‑processing step to solve two otherwise fatal problems:

1. Overlapping / collinear segments that share a whole subsegment.
2. Multiple segment endpoints with the same X–coordinate (vertical stacks of events, “zero‑width” stripes).

Except for truly zero‑length segments (begin == end), all degeneracies of these types are handled correctly.


## 1. Overlapping segments and the `remaper` pre‑processor

### Problem

The original Balaban algorithms (both “fast” and “optimal”) assume that:

- No two segments share a whole subsegment.
- Intersections are isolated points, not overlapping 1D intervals.

If two or more segments lie on the same line and overlap, these assumptions are violated:

- A single “intersection” becomes a whole interval.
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
5. The Balaban algorithm (fast / optimal / mem‑save) runs on this normalized collection.
6. Whenever the algorithm reports an intersecting *pair of new segments*, the remaper expands that into **all pairs of original segments** whose pieces were merged into those new segments.

### Implementation sketch

The mapping logic is encapsulated in `CRemaper` (see `remaper.h`) and integrated into `CIntegerSegmentCollection`:

- Construction / initialization:
  - `CIntegerSegmentCollection::CIntegerSegmentCollection(uint4 n, TLineSegment1* c, IntersectionRegistrator* r, int4 range)`
  - `CIntegerSegmentCollection::FromIntSegVect(std::vector<TIntegerSegment>& v, IntersectionRegistrator* r)`

  Both call into `CRemaper`:

```
  remaper.NoRemapInit(n, c, r, range, *this); // or 
  remaper.FromIntSegVect(v, r, *this);
```

After this, `nSegments = remaper.get_N();`, `collection= segments.data();`, `pts = points.data();` provide the yet **nonnormalized** segment and point arrays used by the algorithms which don't need normalisation (trivial, for exampe).

- Optional remapping of reported pairs:
- `TurnRemapOn()` toggles a mode where the collection is **normalized**, “remapped” and `register_pair` points to `reg_remapped_pair`, which forwards to `remaper.register_pair(s1, s2)`.
- In non‑remapped mode, `register_pair` just calls `registrator->register_pair(s1, s2)` directly.

- Querying original segments:
- `TIntegerSegment& get_original_segment(uint4 s)` returns the original `TIntegerSegment` for anormalized segment index, using the remaper when active.
- This is also used for debugging functions like `print_difference_vectors`.

The effectis that the **core algorithm never sees overlapping segments**: it operates on a set where collinear overlaps are split into disjoint pieces. All responsibility for mapping back to the original set is isolated in `CRemaper` and the `CIntegerSegmentCollection::register_pair`indirection.

#### TurnRemapOn, normalization and overlap registration

One more subtle point: when `TurnRemapOn()` is called (from inside the
collection’s `Prepare()` / `prepare_ends()` phase), it does **more** than just
normalize the segment set.

During remapping, `CRemaper` also **detects and processes overlapping
intersections**. In other words, part of the “intersection work” for collinear
overlaps is intentionally done *before* the main call to `find_intersections`.

From a purist’s point of view this slightly breaks the clean separation between:

- a “pure” preparation step (`Prepare` / `prepare_ends`), and
- the actual intersection search (`find_intersections`).

However, this design has an important advantage:

- By switching the registrator attached to the segment collection *before*
  calling `TurnRemapOn()` and switch it back after, the caller can **record overlapping intersections in
  a special way**, distinct from ordinary point intersections.
- This is appropriate, because overlapping intersections are indeed special:
  they represent **an entire segment**, not a single intersection point.

So `TurnRemapOn()` serves a dual role:
it both normalizes the collection (eliminating overlaps for the core algorithm)
and gives you a controlled place to detect and specially register those
overlapping intersections while the full 1D overlap information is still
available.

## 2. Multiple endpoints with identical X (“zero‑width stripes”)

### Problem

Balaban’s algorithms assume thatthe plane is partitioned into **vertical stripes** between distinct X‑coordinates of segment endpoints. If many endpoints share the same X, andwe naïvely treat each event separately, we get:

- A large number of stripes of **zero width** (same left and rightX).
- Very complicated local behavior inside these degenerate stripes.
- Unreliable behavior of split/merge logic that assumes positive width,e.g. for ordering and intersection detection inside a stripe.

For real coordinates this is “rare but catastrophic”; for integer coordinates with smallranges (e.g., the `-si` mode with constrained `range_for_int_seg`) it becomes **extremely common** and must be handled directly.

### Core idea: collapse all same‑X events into a single “multi‑event” boundary

Instead of having many independentzero‑width stripes at the same X, we:

1. Detect all endpoints that share the same X.
2. Collapse all of theminto a **single boundary with a multi‑event list**.
3. At this boundary, we:
 - Remove segments whose **right endpoint** is on the boundary.
 - Insert segments whose **left endpoint** is on the boundary.
 - Compute all intersections:
   - Between *vertical* segments “inside” the boundary.
   - Between vertical segments and:
     - segments *passing through* the boundary,
     - segments whose endpoints lie on the boundary.

This collective handling is implemented inside `CIntegerSegmentCollection` and is centered around acustom `InsDel` routine, *not* in the generic algorithm implementation.

### Representing multiple endpoints: `ENDS` layout

The integer collection overrides `PrepareEndpointsSortedList` and the way endpoint ranks are interpreted.

Key data structures in `CIntegerSegmentCollection`:

- `TIntegerVect* pts` – array of integer points (`(x,y)`).
- `uint4* ENDS` – endpoint “ranks” with additional encoding:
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

1. Start from a sorted list `tmpENDS` of all endpoints (sorted by `pts[pt].x`, `pts[pt].y`, plus tie‑breaks).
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

In the “real” (floating‑point) collections, the generic algorithm owns the endpoint insertion/removal logic (`InsDel`) and relies on a very simple endpoint model.

For integer segments with multi‑events, this is no longer viable:

- At a multi‑event boundary we must:
  - Update the active list `L`;
  - Preserve/adjust ordering of non‑vertical segments (including “passing” segments);
  - Handle vertical segments and their special intersection patterns;
  - Register multiple intersections among segments sharing the same X line.

This kind of heavy geometric logic would completely break the separation of concerns in the new template‑based design if it lived in the algorithm class.

Therefore, **`InsDel` is implemented in the segment collection itself**, specifically in `CIntegerSegmentCollection`, which has direct access to integer geometry helpers and the merged endpoint data.

### `InsDel` logic in `CIntegerSegmentCollection`

The main entry point (called from the algorithms, e.g. `CFastIntFinder::InsDel`) is:

```
template<class IntersectionFinder, class ProgramStackRec> 
void InsDel(IntersectionFinder& i_f, uint4& L_size, int4* L, uint4 end_rank, ProgramStackRec* stack_pos);
```

- If `PointAtRank(end_rank)` is an **ordinary endpoint**, we delegate to `InsDelOrdinary`, which behaves similarly to the floating‑point collections but with an extra `ReorderStep`:
```
void InsDelOrdinary(..., uint4 pt, ...) { 
    auto sn = get_segm(pt); 
    if (is_last(pt)) { // remove segment sn from L ... 
        ReorderStep(E, L_size, L); 
    } else {
        ReorderStep(E, L_size, L); 
        // handle internal intersections via i_f.FindIntI(...) 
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

1. `DelStep(end_rank, L_size, L)`:
   - Removes from `L` all segments whose **right endpoint** is at this boundary (rank == `end_rank`), i.e., segments that end on this vertical line and are no longer active to the right.

2. `ReorderStep(E, L_size, L)`:
   - Optionally adjusts local ordering for segments that are still active at this X.

   #### Note on `ReorderStep`

>The `ReorderStep` helper was originally intended for the following situation:
>
>- A node consisting of two or more **mutually intersecting segments** lies *exactly* on a stripe boundary (left or right).
>- In that case, the vertical order of these segments **immediately to the left** of the boundary is the exact **reverse** of the order immediately to the right.
>- In principle, when passing such a node, the active list `L` should flip the order of those segments.
>
>`ReorderStep` was introduced to explicitly handle this: for groups of segments that have the same value of `YAtX_frac` at the boundary, it can reverse their sub‑order so that the order “to the right” matches what you would expect from a clean sweep over a node.
>
>However, in practice the algorithm turned out to be **very robust** with respect to this issue:
>
>- It does not keep the whole node as a single “block”.
>- As the recursion progresses, intersecting segments are naturally separated into different staircases (because they intersect), and then merged back in the correct order by the usual split/merge machinery.
>
>In other words, the algorithm *already* fixes the ordering in the course of its normal operation. The explicit `ReorderStep` does not harm correctness, but it **consumes CPU cycles without providing a measurable benefit**.
>
>For that reason the code was left in place but **disabled by default** (guarded by `TURN_ON_ADDITIONAL_ORDER`), so that it can be re‑enabled for experimentation or debugging, but is not active in normal builds.

3. `AllIntCurLine(f, L_size, L)`:
   - Registers **all intersections at this X line** involving vertical segments:
     -Vertical–vertical intersections (stacked verticals at the same X).
     - Vertical–passing intersections (vertical vs already active non‑vertical segments in `L`).
     - Vertical–endpoint intersections (vertical vs non‑vertical endpoints that lie exactly on this boundary).
     - Finally calls `LastFirstInt` to detect first/last endpoint combinations at the same Y on this boundary.

4. `InsStep(f, L_size, L)`:
   - Gathers non‑vertical segments whose **left endpoints** lie on this boundary.
   - Merges them into `L` while preserving vertical ordering at this X using an integer comparison:

     ```cpp
     auto is_below = [coll = this->collection, pts = this->pts](int4 sL, int4 sI) {
       auto&s = coll[sL];
       auto cmp = s.under(pts[first_point(sI)]);
       if (cmp != std::strong_ordering::equal)
         return cmp == std::strong_ordering::less;
       return 0 < s.shift % coll[sI].shift;
     };
     ```

     This ensures segments are correctly ordered by their value at the boundary and by turn order when they sharethe same point.

5. If we have ancestor staircases (`stack_pos->isnot_top()`), we:
   - For each segment that **starts** at this boundary (non‑vertical), call `SetCurSegAndPoint` and then `i_f.FindIntI`.
   - This detects intersections of these newly active segments with the hierarchical staircases maintained by the Balaban algorithm.

This design keepsthe **generic algorithm** free of integer‑geometry details and puts all multi‑event handling inside `CIntegerSegmentCollection` where it has access to exact predicates (`YAtX_frac`, `point_pos`, `under`, etc.).

```
template<bool is_right> bool XBelow(int4 s1, int4 s2, int4 X) const; 
bool LBelow(int4 s1, int4 s2) const; // at B 
bool RBelow(int4 s1, int4 s2) const; // at E
```

These functions define the vertical order of segments ata given boundary, including a consistent tie‑break when segments intersect exactly at that X.

- In‑stripe intersection checks:

- `TrivCurSegIntWith(int4 s)`: trivial pairwise test for integer segments.
- `SSCurSegIntWith(int4s)`: strict shared‑X intersection test for 1D‑overlapping projections and line intersection, used in trivial/simple‑sweepstyle algorithms.

- Incremental “current segment vs staircase / vs L” checks are expressed via:

- `IsIntersectsCurSegDown(int4 s)`, `IsIntersectsCurSegUp(int4 s)`
- `FindCurSegIntDownWith(...)`,`FindCurSegIntUpWith(...)`

These take into account the current **stage** of the algorithm (`stage_split`, `stage_bubble`, `stage_merge`), active bounds (`B`, `E`), and special cases such as right stumps (`is_rstump`).

This allows the Balaban algorithms to operate withthe same control structure as in the real‑coordinate case, but with exact integer decisions even in heavily degenerate configurations.

### Line vs non‑line handling in the presence of degeneracies

An important detail is that, in the presence of degeneracies, **collections must be treated as if segments were non‑linear** with respect to the algorithm’s optimization flags.

Many of the properties that make non‑degenerate straight line segments cheap to process no longer hold once degeneracies are allowed. For example:

- When an endpoint of a segment lies **exactly on a staircase step**, it becomes very hard to control whether this segment will be placed immediately **before** or **after** that stair in the staircase ordering.
- As a consequence, it is possible for a segment to intersect both:
  - stairs **above** its current position, and
  - stairs **below** its current position.

In this situation we must check intersections **in both directions**, exactly as we do for non‑linear segments. For truly non‑degenerate straight segments the algorithm can exploit stronger 
monotonicity properties and only check intersections in one direction, 
which is much more efficient.

Because of this, when degeneracies are enabled for a given segment type, 
the corresponding collection must advertise itself as “non‑line” to the 
algorithms. Concretely, `get_coll_flag(_Coll_flags::line_segments)` should 
return `_Coll_flag_state::state_false` whenever degenerate configurations 
are expected, even if the underlying primitives are geometrically straight 
line segments.

## 4. What is (not) supported

Currently, the integer pipeline handles:

- Collinear overlapping segments (via remapping & splitting).
- Arbitrary numbers of endpoints sharing the same X (multi‑events at a vertical boundary).
- Vertical segments, including:
- Vertical–vertical stacks,
- Vertical vs passing segments,
- Vertical vs endpoints at thesame X.
- Mixed configurations of the above, as long as each segment has **non‑zero length**.

The only significant remaining degenerate case **not handled** is:

- **Zero‑length segments** — segments whose begin and end coincide (a “segment” thatis effectively a point).

Supporting such objects as first‑class citizens would substantially complicate both:

- The remaper logic (segment splitting and mapping back).
- The per‑boundary multi‑event handling (segments that are points vs true segments).
- The intersection contracts (segment–segment vs point–segment vs point–point).

At the moment, such zero segments are considered practically unimportant for the intended use cases,and are notsupported. All other important degeneracies for integer segments are handled correctly.


### mem_save algorithm

The **memory‑saving variant** of the fast algorithm (`mem_save`) is **not supported** in the degenerate integer case.

This variant has its own, more complicated `InsDel` implementation tightly coupled to the original, non‑degenerate assumptions (single endpoints per X, no multi‑event boundaries, no overlap pre‑processing). Adapting it to:

- multi‑event boundaries (collapsed same‑X endpoints),
- vertical segment handling on a single X‑line,
- and the remapped, overlap‑free integer collections,

would significantly increase its complexity and defeat its original purpose as a *minimal* memory‑usage demonstration.

In practice, `mem_save` mainly serves to show that the fast algorithm can be implemented with slightly smaller per‑segment memory footprint; it is unlikely to be useful in real applications compared to the regular fast and optimal variants, which **do** support degenerate integer cases.

