# Degenerate cases (integer segments)

> **Branch:** `degenerate_cases` only  
> **Level:** overview · [branch differences](Branches)

Balaban's algorithms, and every implementation of them in `master`, assume segments in **general
position**. Two assumptions carry the whole construction: no two segments share a subsegment, and
every endpoint has its own `X`, so that a stripe between consecutive endpoints has positive width.
Real input breaks both.

This page describes the **integer segment** pipeline, which handles the configurations that break
them. It is selected with `-si` (see [Command line](Command-line)), stores segments as
`TIntegerSegment` with integer endpoints and integer shifts, and exploits
[exact integer predicates](Exact-integer-arithmetic) plus one pre-processing pass to solve two otherwise fatal problems:

1. overlapping collinear segments that share a whole subsegment;
2. several endpoints with the same `X` — vertical stacks of events, "zero-width" stripes.

> **Note on the branch and a planned project split**
>
> Everything on this page exists **only in the `degenerate_cases` branch**. The plan is to extract
> that branch into a separate project dedicated to degenerate configurations. In that project the
> [Old implementation](Old-implementation) (function-pointer SHF, `CIntersectionFinder`) will be
> removed entirely, and a smaller set of algorithms will be kept and maintained with full support
> for degeneracies.
>
> `master` keeps the wider variety of algorithms and the original non-degenerate model. Supporting
> every degenerate case across *all* algorithms and both implementations would be too complex, so
> the two branches are **not** intended to be merged.

## Core design principle: what happens at the boundary stays at the boundary

The idea behind the whole design is one rule:

> **Every intersection that occurs exactly on a stripe boundary must be found and registered
> entirely inside the `InsDel` call for that boundary.**

When this holds, the main algorithm — `Split`, `Merge`, `FindR` — never meets a boundary
degeneracy. From its point of view the active list `L` is correctly ordered as soon as `InsDel`
returns, and the only intersections left to find are those strictly *inside* stripes, which is a
far simpler problem.

Earlier versions detected some boundary intersections in `InsDel` and let others leak into
`FindIntI`, `Split` and `Merge`, which complicated all of them. The current design centralises
**all** boundary work in `InsDel` and its helpers `ReorderStep`, `EndInresect` and
`AllIntCurLine`, leaving the generic algorithm clean.

As a complementary measure, `ActiveEndIntersect` — the staircase check used by the main algorithm —
skips an intersection lying exactly on the right stripe boundary when `active_end_on_right_bound`
is set, because `InsDel` has already reported it:

```cpp
template<bool is_way_up>
bool ActiveEndIntersect(uint4 s_) const
{
  auto pp = collection[s_].point_pos(active_end);
  if (pp == 0)
    return !active_end_on_right_bound;   // already found by InsDel
  if constexpr (is_way_up)
    return pp < 0;
  else
    return pp > 0;
}
```

This is also what pays for the line-segment optimization. Because every boundary degeneracy is
settled inside `InsDel`, the integer collection can report
`get_coll_flag(_Coll_flags::line_segments) == state_true`: the algorithm scans a staircase in one
direction only, stopping at the first stair the current segment does not meet.

Earlier versions could not afford that. With part of the boundary handling still living inside
`Split` and `Merge` — the very procedures that also process the non-degenerate interior of a
stripe — those procedures needed extra checks throughout, and the monotonicity optimization had to
stay off. Carrying the rule through completely is what freed them: `Split` and `Merge` now run
essentially as they do in the non-degenerate case, with all the optimizations available. The one
residue is the `active_end_on_right_bound` flag above.

## 1. Overlapping segments and the remaper

### The problem

Both Balaban variants assume that no two segments share a whole subsegment and that an
intersection is an isolated point. Collinear overlap violates both: a single "intersection"
becomes an interval, the ordering and splitting logic built on point intersections misbehaves,
and it is not even clear how to attribute the overlapping region to the original segments.

### Splitting and remapping

The fix is a pre-processing and remapping layer: `CRemaper` in `remaper.h`, used from
`CIntegerSegmentCollection` in `int_lines_coll.h`.

1. The original integer segments are analysed for collinearity and overlap.
2. Wherever two or more segments share a non-empty subsegment, that piece is **split out** as a
   separate segment of a new, normalized collection.
3. Each normalized segment keeps a **back-reference** to *all* original segments it is a piece of
   (`rrec[piece]` gives a `[beg, end)` slice of `remap_v`).
4. After this step no two distinct segments overlap along an interval; whatever degeneracy
   remains is at endpoints only.
5. The fast or optimal algorithm runs on the normalized collection.
6. Whenever the algorithm reports a pair of *normalized* segments, the remaper expands it into
   **all pairs of original segments** whose pieces were merged into them.

The core algorithm therefore never sees an overlap. All the mapping back lives in `CRemaper` and
in the `CIntegerSegmentCollection::register_pair` indirection, which is a function pointer
switched between `reg_pair` and `reg_remapped_pair`.

Initialization goes through `NoRemapInit`, reached either from the constructor
`CIntegerSegmentCollection(const CollectionOptions&, Segment*, IntersectionRegistrator*)` or from
`FromIntSegVect`. It fills the segment and point arrays, after which `nSegments`, `collection` and
`pts` describe the **non-normalized** set — which is what the algorithms that need no
normalization, trivial and simple sweep, run on. `get_original_segment(s)` maps a normalized index
back when the remap is active, and `is_remapped()` says whether it is.

### `TurnRemapOn`: normalizing and registering overlaps at once

`TurnRemapOn()`, called from `Prepare()`, does more than normalize the set. While sweeping the
supporting lines, `CRemaper::prepare_remap` also **detects and registers the overlapping pairs**
directly: when a segment becomes active on a line and overlaps segments already active there,
those pairs are registered on the spot.

Strictly speaking this blurs the line between a pure preparation step and the intersection search.
It buys something worth the blur:

- an overlap is an entire shared subsegment, not a point — a different kind of answer from an
  ordinary intersection;
- handling it during remapping, while the full 1D overlap information is still in hand, avoids
  having to reconstruct that information afterwards;
- the caller can swap the registrator attached to the collection *before* `TurnRemapOn()` and
  swap it back after, and so **record overlaps separately** from point intersections.

If nothing overlapped, no remap is installed at all and the collection runs on the original
segments.

## 2. Several endpoints with the same X

### The problem

The algorithms partition the plane into vertical stripes between distinct endpoint
`X`-coordinates. If many endpoints share an `X` and each event is treated separately, the result
is a crowd of **zero-width** stripes, complicated local behaviour inside them, and split/merge
logic asked to work where it assumes positive width.

With real coordinates this is rare but catastrophic. With integer coordinates over a small range
— `-si` with a constrained `range_for_int_seg` — it is **extremely common**, and has to be met
head-on.

### Collapsing same-X events into one multi-event

Instead of many independent zero-width stripes at one `X`:

1. all endpoints sharing that `X` are detected;
2. they are collapsed into a **single boundary carrying a multi-event list**;
3. one `InsDel` call handles the whole boundary — remove, reorder, report, insert.

### How `ENDS` encodes it

The integer collection overrides `PrepareEndpointsSortedList` and reinterprets endpoint ranks.
`pts` holds the integer points; `ENDS` holds ranks with an extra encoding:

- for an ordinary endpoint, `ENDS[rank]` is a point index (`< 2·nSegments`);
- for a **multi-event**, `ENDS[rank]` is a list head encoded by `mark_multiple(...)`, recognised
  by `is_multiple(...)` and decoded by `unmark_multiple(...)`.

`Prepare()` builds it from `tmpENDS`, the endpoints sorted by `x`, then `y`, with tie-breaks for
vertical versus non-vertical, first versus last, and an angular order. Groups of size 1 keep a
simple entry. Groups larger than 1 are copied into a secondary region of `ENDS` starting at
`D_last`, terminated by `list_stop`, and the main entry at that rank becomes
`mark_multiple(D_last)`. A `tmp` array carries the mapping so `seg_L_rank` and `seg_R_rank` are
still built in the usual way.

`PointAtRank(rank)` therefore returns either a normal endpoint index or a multi-event marker, and
`PrepareResult` reports the number of **distinct** `X` values rather than `2N`.

### Why `InsDel` lives in the collection

In the floating-point collections the generic algorithm owns endpoint insertion and removal and
relies on a very simple endpoint model. With multi-events that is no longer viable: a single
boundary has to update `L`, preserve the ordering of passing segments, deal with vertical
segments and their own intersection patterns, and register every intersection among segments
sharing that `X`. Putting that geometry in the algorithm class would destroy the separation the
[New implementation](New-implementation) is built on.

So the collection implements

```cpp
void InsDel(uint4& L_size, uint4* L, uint4 end_rank);
```

and the algorithm calls it through `CFastIntFinder::InsDel`, which afterwards walks the new
first-endpoints of that boundary with `GetEndsListFirst` / `GetEndsListNext` and runs
`SetCurSeg4Bubble` + `FindIntI` on each, to catch their intersections in the ancestor staircases.
That split is deliberate: the collection knows the geometry of the boundary, the finder knows the
staircase stack, and neither needs the other's data.

The rest of this section describes how these three methods are implemented here. What the algorithm
actually *requires* of them — the preconditions it guarantees and the postconditions it relies on —
is written out separately, for anyone building a collection of their own, under
[the contract](InsDel-and-bubbling-up#the-contract-for-a-collection-of-your-own).

An ordinary, single endpoint is delegated to `InsDelOrdinary`, which runs `ReorderStep` and
`EndInresect` in both the remove and the insert case, and inserts by walking `L` down from the top
with `SetCurPointAtBeg` and `UpperCurPoint`.

A multi-event boundary runs, in order: `DelStep`, `ReorderStep`, `AllIntCurLine`, `InsStep`.

### The steps

#### 1. `DelStep`

Removes from `L` every segment whose **right endpoint** is on this boundary — they end on this
vertical line and are not active to its right.

#### 2. `ReorderStep`

For each run of segments with the same `YAtX_frac` at the boundary `X`, it **reverses the run**
and **registers every pair within it**.

[[/img/reorder-step.png|alt=Segments of L meeting at one point on the boundary, and the reversal of their order]]

*The group meets at a single point lying exactly on the boundary, so every pair inside it is an
intersection — and to the right of the boundary the group's vertical order is reversed.*

Both halves matter. Two or more mutually intersecting segments that share a `Y` at the boundary
have, immediately to the right of it, exactly the reverse of their order to the left; the reversal
is what leaves `L` correct for the next stripe. And the pairs are registered here because this is
where they are visible: they all meet at this one point.

`ReorderStep` is **always enabled** — there is no conditional guard in the current code. It is one
of the helpers through which the boundary rule is kept: these pairs meet exactly on the vertical
line, so under that rule they must be found and registered here, and nowhere else.

#### 3. `EndInresect` — ordinary endpoints only

Finds the segments of `L` that pass exactly through the endpoint's coordinates and registers those
pairs. Since `L` is ordered, it does not scan the whole list: it skips forward while segments are
strictly below the point (`exact_under`), then registers the run that passes exactly through it
(`exact_on`), and stops.

#### 4. `AllIntCurLine` — multi-event boundaries

Registers **every intersection on this `X` line**:

- non-vertical endpoint against non-vertical endpoint — `LastFirstInt` groups the endpoints that
  share a `Y` on this boundary and registers all pairs within each group;
- non-vertical endpoint against a passing segment;
- vertical against vertical, for overlapping verticals stacked at the same `X`;
- vertical against a passing segment whose `Y` range it meets;
- vertical against a non-vertical endpoint falling inside its `Y` range.

#### 5. `InsStep`

Collects the non-vertical segments whose **left endpoint** is on this boundary and merges them
into `L`, keeping the vertical order at this `X` by an exact comparison:

```cpp
auto is_below = [coll = this->collection, pts = this->pts](uint4 sL, uint4 sI) {
  auto& s = coll[sL];
  auto cmp = s.under(pts[first_point(sI)]);
  if (cmp != std::strong_ordering::equal)
    return cmp == std::strong_ordering::less;
  return 0 < s.shift % coll[sI].shift;
};
```

Segments that share the point are ordered by turn direction — the cross product — which is the
tie-break that keeps the order total.

### Ordering and intersection checks

`XBelow<is_right>(s1, s2, X)`, and `LBelow` / `RBelow` built on it, define the vertical order at a
boundary including a consistent tie-break when two segments meet exactly at that `X`.

`TrivCurSegIntWith` and `SSCurSegIntWith` are the pairwise tests used by the trivial and
simple-sweep algorithms. The incremental checks the Balaban algorithms use —
`IsIntersectsCurSegDown` / `Up`, `FindCurSegIntDownWith` / `UpWith` — take into account the current
stage (`stage_split`, `stage_bubble`, `stage_merge`), the active bounds `B` and `E`, and special
cases such as a right stump (`is_rstump`). The control structure is the same as in the
real-coordinate case; only the decisions are exact — see
[Exact integer arithmetic](Exact-integer-arithmetic) for how, and for the one comparison that
does not fit in 64 bits.

## Reporting each pair once

Splitting and collapsing both create the same hazard: one geometric fact can now be visible from
several places at once. A touch at a shared endpoint can be seen by `EndInresect`, by
`AllIntCurLine` and again by the staircase search; an overlap expanded through the remap can
produce the same original pair from two different normalized pieces.

`CRemaper::register_pair` is where that is resolved. It takes the fast path first: if both
normalized segments map one-to-one onto an original, the original pair goes straight to the
registrar. Otherwise it classifies the intersection with `_IntType` — `common_int`,
`s1_beg_int`, `s2_beg_int`, `s1_end_int`, `s2_end_int`, telling it whether the meeting is interior
or at an endpoint of either segment — and uses that to decide which of the expanded pairs would
otherwise be reported twice.

**This is where the time goes.** On lightly degenerate input the fast paths carry almost
everything. On heavily degenerate input — many overlaps, many endpoints per vertical line, the
`-si` mode with a small coordinate range — the duplicate filtering becomes the dominant cost of
the whole run, more than the sweep it protects. It is the first place to look when the integer
pipeline is slower than expected.

## What is supported

The integer pipeline handles **all** the degenerate cases:

- collinear overlapping segments, through remapping and splitting;
- any number of endpoints sharing an `X`, through multi-events;
- vertical segments — vertical against vertical, vertical against passing segments, vertical
  against endpoints at the same `X`;
- mixtures of the above;
- zero-length segments, whose begin and end coincide. The one thing not accepted is two distinct
  zero-length segments at the same point, asserted against in debug builds.

### Not supported: mem_save

The [memory-saving variant](Suboptimal-with-smaller-memory-usage) of the fast algorithm is **not**
supported here, and does not exist in this branch.

Its `InsDel` is a separate, more complicated implementation tightly coupled to the non-degenerate
assumptions: one endpoint per `X`, no multi-event boundaries, no overlap pre-processing. Adapting
it would increase its complexity considerably and defeat its purpose, which is to demonstrate a
*minimal* memory footprint. It exists to show that the fast algorithm can be written with less
memory per segment; the regular fast and optimal variants, which do support degenerate integer
input, are the ones worth using.

## See also

- [Branches](Branches) — what else differs between the two branches
- [New implementation](New-implementation) — the collection interface this fills in
- [Intersection registrars](Intersection-registrars) — why this collection registers pairs only
- [Suboptimal algorithm](Suboptimal-algorithm) — the algorithm running on top of all this
- [InsDel and bubbling up](InsDel-and-bubbling-up) — the procedure this branch moves into the collection
- [Split](Split) · [Merge](Merge) · [Staircase](Staircase) · [Sentinels and guards](Sentinels-and-guards)
- [Exact integer arithmetic](Exact-integer-arithmetic) — the comparison the predicates rest on
- [Rectangles algorithm](Rectangles-algorithm) — the other algorithm unique to this branch
