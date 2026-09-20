# Suboptimal algorithm, parallel version

> **Branch:** both branches · differences flagged inline  
> **Level:** overview · [branch differences](Branches)

Selected with `-a16`. The initial vertical stripe is cut into `n_threads` sub-stripes along the
sorted endpoint sequence, and one worker thread runs the ordinary
[suboptimal algorithm](Suboptimal-algorithm) in each of them.

There is **no parallel version of the [optimal algorithm](Optimal-algorithm)** —
`COptimalIntFinder` has no threaded overload.

## How it works

1. The endpoint sequence `0 … 2N−1` is cut into `n_threads` contiguous ranges. Threads therefore
   work on disjoint `X` ranges.
2. Each thread gets its own copy of everything it writes to: its own registrar and its own `L`,
   `Q` and `R` arrays. The read-only data — the segment array, `ENDS`, `SegL`, `SegR` — is
   shared. No locking is needed anywhere in the main phase.
3. Before it starts, each thread builds the initial `L` for its own sub-stripe: `CalcLAt` collects
   every segment with `SegL[i] ≤ from < SegR[i]`, and `SortAt` sorts them by `Y` on that vertical
   line. This is why intersections that straddle a sub-stripe boundary are not lost — a segment
   that crosses into the range is in that range's `L` from the first step.
4. When all threads have joined, the private registrars are merged into the main one.

Step 3 is also the cost: every thread scans all `N` segments and sorts up to VC(S) of them, so
the setup is `O(n_threads · (N + VC log VC))`.

## Thread count

**[master]** fixed at **6** — `constexpr int4 n_threads = 6` in `test_coll.cpp`. Changing it means
recompiling.

**[degenerate_cases]** **8** by default (`n_threads_default`), settable with `-T`.

Partitioning is static, by equal counts of endpoints. There is no load balancing, so a
distribution whose intersections are concentrated in one part of the plane will leave threads
idle.

## Signatures

**[master]**

```cpp
template<template<class> class SegmentsColl, class CIntRegistrator>
void CFastIntFinder::find_intersections(SegmentsColl<CIntRegistrator>& segments,
                                        uint4 n_threads,
                                        CIntRegistrator* regs[]);
```

The caller allocates `n_threads - 1` extra registrars, spaced apart so that two threads do not
share a cache line, and calls `combine_reg_data` afterwards. Each worker clones the collection
through its `(collection&, registrator*)` constructor and the finder through its private
`CFastIntFinder(this_T* master)` constructor; `unclone()` detaches the shared arrays before a
clone is destroyed, so they are not freed several times.

**[degenerate_cases]**

```cpp
template<ParallelSegColl SegmentsColl>
void CFastIntFinder::find_intersections(uint4 n_threads, SegmentsColl& segments);
```

No registrar array: `CRegistratorFactory` inside the collection creates the clones
(`InitClone`), hands each thread its own (`GetRegistrator(thread_index)`) and merges them
(`CombineRegData()`). The padding that keeps them off each other's cache lines is computed from
`std::hardware_constructive_interference_size` rather than hard-coded. The clone constructor is
`C(C&, uint4 thread_index)`, and `prepare_ends(segments, /*is_parallel=*/true)` must be told that
a parallel run is coming.

**[master] Old implementation** — `CIntersectionFinder<...>::fast_parallel(n, Scoll, n_threads, add_reg[])`
in `intersection_finder.cpp`.

## See also

- [Suboptimal algorithm](Suboptimal-algorithm) — what each thread runs
- [Intersection registrars](Intersection-registrars) — cloning and merging
- [Command line](Command-line) — `-a16`, and `-T` in `degenerate_cases`
- [Usage](Usage)

## Reference

Balaban, I. J. (1995). *An optimal algorithm for finding segments intersections.*
Proc. 11th ACM Symposium on Computational Geometry, 211–219.
