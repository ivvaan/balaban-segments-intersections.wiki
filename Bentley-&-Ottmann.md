# Bentley & Ottmann

The Bentley & Ottmann sweep‑line algorithm is implemented here as a classical event‑driven sweep: events are segment endpoints and discovered intersection points; the algorithm maintains an ordered sweep‑line structure that stores segments intersecting the current sweep‑line and updates it when events are processed.
Sweep line ordered set of the segments is implemented as a random binary tree. The memory for the tree is preallocated before running the algorithm and released afterward.

Notes about this implementation
- This algorithm is available only in the *old* (function‑pointer) implementation. It relies on SHF that provide intersection points to the right of the sweep line (see `intersection_finder.cpp`), so it is not supported by the New (template) implementation used elsewhere in the project.
- Complexity: the algorithm runs in O((N + K) log N) in the usual model (N = segments, K = intersections), but in practice its performance depends strongly on K and on the cost of geometric predicates used by the segment‑handling functions.

Why Bentley & Ottmann is not ported to the New implementation
- Architectural separation: the New implementation intentionally pushes all floating‑point geometry and intersection registration into the `SegmentsColl`/registrator layer. The Balaban algorithms in `CommonImpl` and its derivatives operate on integer indices (endpoints and segment ids) and only call comparison/registration primitives provided by the collection. They never inspect or manipulate raw floating‑point coordinates.
- B&O requirement: Bentley & Ottmann must (a) produce intersection event coordinates, (b) schedule and compare future events by their X positions, and (c) maintain a sweep‑ordered structure that depends on precise intersection locations. The old helper `FFindAndRegIPointOnRightOfSWL` directly provided intersections to the algorithm and the event queue.
- Why adding an old primitive would break the design: exposing a function like `FFindAndRegIPointOnRightOfSWL` (or similar) through `SegmentsColl` would force the template‑based algorithms to work with floating‑point events and event comparison logic. That violates the New implementation’s core invariant (algorithms work on indices only) and would significantly bloat the `SegmentsColl` contract with sweep‑specific machinery that only B&O requires.

Recommended approach
- Do not pollute the main `SegmentsColl` interface with sweep‑only primitives. Instead:
  - Provide a small, dedicated sweep adapter interface (for example `ISweepLineSegments`) that sits between `SegmentsColl` and the Bentley & Ottmann implementation. The adapter can be implemented on top of existing collections and expose:
    - a small token/handle for intersections (or cached intersection coordinates),
    - a function to compute intersections of two segments to the right of a given X,
    - comparison routines for tokens or segments at a sweep X.
  - Implement adapters only for collections you need (e.g., `CLine1SegmentCollection`, `CLine2SegmentCollection`) so the main `SegmentsColl` stay lean and focused.
- This keeps the New implementation clean (algorithms remain index‑only) while allowing a full B&O port that needs event coordinates and event ordering.

Code pointers and references
- Old B&O implementation and helpers: `intersection_finder.cpp` (`IntOnRightOfSWL`, `PrepareEvents`, `EventsAddNew`, ...).
- New template design and collection contract: [New Implementation](New-implementation) and [SetCurSeg-functions](SetCurSeg-functions).
- If you want, I can prepare a small PR that adds a short `sweep_adapter.h` interface and a brief note in the wiki describing the adapter approach (no algorithm port yet).