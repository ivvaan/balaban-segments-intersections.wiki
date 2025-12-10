
The Bentley & Ottmann sweep‑line algorithm is implemented here as a classical event‑driven sweep: events are segment endpoints and discovered intersection points; the algorithm maintains an ordered sweep‑line structure that stores segments intersecting the current sweep‑line and updates it when events are processed.
Sweep line ordered set of the segments is implemented as a random binary tree. The memory for the tree is preallocated before running the algorithm and released aftermath.

Notes about this implementation
- This algorithm is available only in the *old* (function‑pointer) implementation. It relies on SHF that provide intersection points to the right of the sweep line (see `intersection_finder.cpp`), so it is not supported by the New (template) implementation used elsewhere in the project.
- Complexity: the algorithm runs in O((N + K) log N) in the usual model (N = segments, K = intersections), but in practice its performance depends strongly on K and on the cost of geometric predicates used by the segment‑handling functions.

Code pointers
- Old implementation (function‑pointer SHF): see `CIntersectionFinder<...>::bentley_ottmann` in `intersection_finder.cpp`.
- Relevant helpers and data structures are implemented in the same file: `PrepareEvents`, `EventsAddNew`, `EventsDelMin`, `SweepLineInsert`, `SweepLineDelete`, `SweepLineExchange`, and `IntOnRightOfSWL`.
- Registrator / SHF glue: `test_coll.cpp` and the `SegmentFunctions<T>` adapters show how segment operations are provided to the old finder.

Practical remarks
- Use Bentley & Ottmann when K is relatively small compared to N² and when you need exact intersection points produced by the sweep. For distributions with large K (many intersections) Balaban’s suboptimal/optimal methods are much faster in practice for this codebase.
- To run the old implementation, select `-i1` or include the Bentley & Ottmann flag in the `-a` mask when running `seg_int` (see `seg_int.cpp` usage help).

Reference
- Bentley, J. L. & Ottmann, T. A. (1979). Algorithms for reporting and counting geometric intersections.