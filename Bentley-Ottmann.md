# Bentley & Ottmann sweep line

> **Branch:** `master` only · in `degenerate_cases` the flag `-a32` selects a [different algorithm](Rectangles-algorithm)  
> **Level:** overview · [branch differences](Branches)

The Bentley & Ottmann sweep-line algorithm is implemented here as a classical event-driven sweep:
events are segment endpoints and discovered intersection points, and the algorithm maintains an
ordered sweep-line structure holding the segments that cross the current sweep line, updating it
as events are processed. That ordered set is a randomized binary tree; its memory is preallocated
before the run and released afterwards.

## Notes about this implementation

- It exists **only** in the [Old implementation](Old-implementation), and therefore only in the
  `master` branch. It relies on segment-handling functions that produce intersection points to the
  right of the sweep line (see `intersection_finder.cpp`), which the New (template) implementation
  used everywhere else in the project does not provide — see the next section for why.
- Complexity is O((N + K) log N) in the usual model (`N` segments, `K` intersections). In practice
  the running time depends strongly on `K` and on the cost of the geometric predicates the
  segment-handling functions use.
- To run it you need **both** flags: `-a32` to select the algorithm **and** `-i1` to select the
  Old implementation. With `-i2` the driver reports that the New implementation lacks the
  functions Bentley & Ottmann needs, and skips it. See [Command line](Command-line).

## Why it is not ported to the New implementation

**Architectural separation.** The [New implementation](New-implementation) deliberately pushes all
floating-point geometry and all intersection registration into the `SegmentsColl` and registrator
layer. The Balaban algorithms operate on integer indices — endpoint and segment numbers — and only
call the comparison and registration primitives the collection provides. They never inspect or
manipulate raw coordinates.

**What Bentley & Ottmann needs.** The sweep must produce intersection event *coordinates*, schedule
and compare future events by their `X` positions, and maintain a sweep-ordered structure that
depends on precise intersection locations. In the Old implementation the helper
`FFindAndRegIPointOnRightOfSWL` handed intersections straight to the algorithm and its event queue.

**Why the obvious fix is the wrong one.** Exposing a primitive like
`FFindAndRegIPointOnRightOfSWL` through `SegmentsColl` would force the template-based algorithms to
handle floating-point events and event-comparison logic themselves. That breaks the New
implementation's central invariant — algorithms work on indices only — and would bloat the
`SegmentsColl` contract with sweep-specific machinery that nothing except Bentley & Ottmann wants.

**The shape a port would take.** *(A sketch, not a plan — nothing below is implemented.)* The way
to do it without damaging the contract is a small dedicated sweep adapter, say
`ISweepLineSegments`, sitting between `SegmentsColl` and the sweep: a handle or cached coordinates
for an intersection, a call computing the intersections of two segments to the right of a given
`X`, and comparison routines at a sweep `X`. Adapters would be written only for the collections
that need them — `CLine1SegmentCollection` and `CLine2SegmentCollection` — leaving the main
interface lean. The algorithms stay index-only, and the sweep gets the event coordinates and
ordering it needs.

## Practical remarks

Use Bentley & Ottmann when `K` is small relative to `N²`. For distributions with many
intersections, Balaban's suboptimal and optimal methods are much faster in practice in this
codebase — see [Long distribution](Long-distribution), where B&O is competitive while the average
number of intersections per segment tends to zero, and loses as soon as it grows.

## Code pointers

- Old B&O implementation: `CIntersectionFinder<...>::bentley_ottmann` in `intersection_finder.cpp`.
- Helpers and data structures, in the same file: `PrepareEvents`, `EventsAddNew`, `EventsDelMin`,
  `SweepLineInsert`, `SweepLineDelete`, `SweepLineExchange`, `IntOnRightOfSWL`.
- Registrator and SHF glue: `test_coll.cpp`, and the `SegmentFunctions<T>` adapters, which show how
  segment operations are supplied to the old finder.

## See also

- [Old implementation](Old-implementation) — the only place this is implemented
- [New implementation](New-implementation) · [SetCurSeg functions](SetCurSeg-functions) — the contract discussed above
- [Simple plane sweep](Simple-plane-sweep) — the same sweep without intersection events
- [Long distribution](Long-distribution) — where Bentley & Ottmann wins
- [Branches](Branches)

## Reference

Bentley, J. L. & Ottmann, T. A. (1979). *Algorithms for reporting and counting geometric
intersections.* IEEE Transactions on Computers, C-28(9), 643–647.
