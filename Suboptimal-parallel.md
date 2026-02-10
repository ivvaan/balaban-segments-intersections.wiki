Suboptimal parallel algorithm cuts the initial vertical stripe into `n_threads` sub‑stripes and creates one worker thread per sub‑stripe to find intersections independently.

Execution outline
1. Each worker thread clones the data structures it needs for write access. Cloning ensures that threads write into their private buffers (registrators, local arrays, etc.), so no synchronization is required during the main work phase.
2. After all threads finish, private results are combined into the global registrator/state.
3. Before running the suboptimal algorithm in each sub‑stripe, every thread calculates the set of segments crossing the left boundary of its sub‑stripe and sorts that set by the Y coordinate of the crossing. That sorted set is used as the initial `L` (local active list) for the suboptimal procedure applied to the sub‑stripe.

Implementation pointers
- New implementation (template SHF): see `CFastIntFinder::find_intersections` overload that accepts `n_threads` and `regs[]` in `fast_finder.h`. The thread worker clones the `SegmentsColl` object via the collection's copy constructor that accepts an additional registrator.
- Old (function‑pointer) implementation: see `CIntersectionFinder<...>::fast_parallel` in `intersection_finder.cpp` / `intersection_finder.h`. It clones the intersection finder, runs `FindR` on sub‑ranges and then unites per‑thread registrators.
- [Registrator](Intersection-registrars) combining:
  - New implementation: `Coll.GetRegistrator()->combine_reg_data(n_threads, additional_reg_obj)` is called after threads finish to aggregate per‑thread results (see `test_coll.cpp`).
  - Old implementation: the per‑thread `reg_objects` buffer is summed into the main counter in `find_intersections` (see `test_coll.cpp`).

Notes and tradeoffs
- Cloning reduces synchronization overhead at the cost of extra memory use (one writeable registrator and some local buffers per thread).
- The parallel strategy partitions the event (endpoint) sequence into contiguous X ranges. Threads work on disjoint X ranges, so intersections that cross sub‑stripe boundaries still get discovered because each thread initializes its `L` with segments that cross the sub‑stripe left boundary.
- For best performance choose `n_threads` according to hardware topology and cache affinity; the implementation uses a simple static partitioning of the event sequence (no dynamic load balancing).

Relation to Balaban's algorithm
- The parallelization preserves Balaban's suboptimal procedure (`FindR` / `Split` / `Merge`) inside each sub‑stripe; it only parallelizes across independent X ranges. See Ivan J. Balaban, "An optimal algorithm for finding segments intersections" (Proc. 11th ACM Symposium on Computational Geometry, 1995) for the underlying sequential algorithm.
