# Intersection registrars and segment collections

> **Branch:** both branches · differences flagged inline  
> **Level:** overview · [branch differences](Branches)

Balaban's algorithm in this project is deliberately split into three layers:

1. **the intersection algorithm** — purely topological; it knows nothing about geometry internals
   or about how intersections are stored;
2. **the segment collection** — an adapter exposing the geometric operations the algorithm needs,
   over the underlying array of segments;
3. **the intersection registrar** — an adapter from "an intersection was found" to whatever
   subsystem actually *needs* those intersections: a counter, a data structure, a file.

This page describes the third layer and how it interacts with the first two.

> The class name in the code is `IntersectionRegistrator`. This page calls such objects
> *registrars* for readability.

## The architecture

**Algorithms** — in `new_int_finder.h`, `fast_finder.h`, `optimal_finder.h` — are templated on a
segment collection type and call methods on it: `SetCurSeg(sn)`, `SetCurSegCutBE(sn)`,
`TrivCurSegIntWith(j)`, `FindCurSegIntDownWith(...)`, `FindCurSegIntUpWith(...)`.

**Segment collections** — `CLine1SegmentCollection`, `CLine2SegmentCollection`,
`CArcSegmentCollection`, `CGraphSegmentCollection`, and **[degenerate_cases]**
`CIntegerSegmentCollection` — provide those geometric operations, and know *which registrar to
call* when an intersection is discovered. Each holds a pointer to one:

```cpp
IntersectionRegistrator* registrator = nullptr;
```

**Registrars** encapsulate what to do with an intersection when it is found, and what statistics
are handed back once the algorithm finishes.

The algorithms never touch a registrar. They call collection methods; those methods call the
registrar internally. From the algorithm's point of view the registrar is an implementation detail
of the collection.

## The interface, and `reg_type`

A registrar provides at least:

```cpp
struct IntersectionRegistrator {
  // bit flags: what this registrar does, and what it requires
  static constexpr uint4 reg_type = ...;

  void register_pair(uint4 s1, uint4 s2);
  void register_pair_and_point(uint4 s1, uint4 s2, const ipoint& p);

  void Alloc(uint4 N);
  auto get_stat(uint4 stat_type = 0);
  void combine_reg_data(uint4 n_threads, IntersectionRegistrator* others[]);
  void write_SVG(uint4 alg, chostream* out);
};
```

The key element is the static `reg_type` bitmask, built from `_RegistrationType` — `count`,
`segments`, `point`. It encodes two things at once:

1. **what the registrar handles** — pairs only, or pairs and points;
2. **what the algorithm must therefore provide** — whether exact intersection coordinates need to
   be computed at all, or only the fact that two segments meet.

A counting registrar increments on `register_pair`, forwards `register_pair_and_point` to it, and
leaves the `point` bit clear to say it does not require coordinates. A storing registrar allocates
`(s1, s2, p)` records and sets the `point` bit, so collections know they must compute `p`.

## How collections use it

The flag is consumed with `if constexpr`, so the decision costs nothing at run time:

```cpp
template <bool do_register = true>
bool FindIntWith(REAL x1, REAL x2, uint4 s_) {
  // ... geometric computation ...
  if (!do_register) return true;
  if constexpr ((_RegistrationType::point & IntersectionRegistrator::reg_type) != 0)
    registrator->register_pair_and_point(cur_seg_idx, s_, intersection_point);
  else
    registrator->register_pair(cur_seg_idx, s_);
  return true;
}
```

If the `point` bit is set the collection computes the intersection point; if not, it can avoid
computing it. The same pattern appears in every collection.

This is not a micro-optimization. With the `point` bit clear, the line collections stop solving
for the intersection altogether and decide the question by comparing cached `Y` values at the
stripe boundary — see [Intersecting pairs only](Intersecting-pairs-only-algorithm). The whole
geometric predicate leaves the inner loop.

That is also why there are two counting registrars that behave identically but measure different
things: `SimpleCounter` leaves the bit clear and takes the cheap path (`-rc`), while
`SimpleCounter2` sets it and forces the full computation (`-rC`). Use `-rC` to compare algorithms
on equal work, `-rc` for the library's fastest honest answer.

## The registrars

Selected at run time with `-r` (see [Command line](Command-line)); the values are the
`_Registrator` enum in `utils.h`.

| `-r` | `_Registrator` | Keeps | Reported statistic |
|---|---|---|---|
| `p` | `per_segm_reg_just_count_stat` | total plus a counter per segment | total number of intersections |
| `P` | `per_segm_reg_max_per_segm_stat` | the same | **maximum** intersections on one segment |
| `c` | `just_count` | one counter | total |
| `r` | `store_pairs_and_ints_just_count_stat` | every pair and point — very memory hungry, small `N` only | total |
| `C` | `just_count_require_intersections` | one counter, but behaves as if it stored points, so collections must compute the coordinates | total |

Classes: `JustCountingRegistrator`, `PerSegmCountingRegistrator`, `PairAndPointRegistrator`, and
**[degenerate_cases]** `PairRegistrator`. Aliases: `SimpleCounter`, `SimpleCounter2`,
`PerSegmCounter`, `TrueRegistrator`.

`PairAndPointRegistrator` is also the only one implementing `write_SVG` (see
[SVG output](SVG-output)). **[master]** it draws one circle per intersection with a CSS class per
algorithm, so results from different algorithms can be overlaid. **[degenerate_cases]** it writes
the points as data for the player page, in the order they were registered, which is the order the
algorithm found them.

Because `K` can be `O(N²)`, `-rr` is refused above 20 000 segments.

## Wiring

The front-end code decides, from the command line, which registrar to instantiate, which segment
type and collection to use, and which algorithm to run. The registrar reaches the collection
through its constructor or `SetRegistrator`:

```cpp
MyRegistrar reg;
CLine1SegmentCollection<MyRegistrar> coll(n, segment_array, &reg);

CFastIntFinder finder;
finder.prepare_ends(coll);
finder.find_intersections(coll);        // the algorithm only ever sees the collection
```

Afterwards the outer code queries the registrar for the total count, the maximum per segment, or
the stored pairs and points. See [Usage](Usage).

## Parallel runs

A parallel run needs *several* registrars, one per worker, so that no synchronization is required
in the hot loop. Results are merged afterwards through `combine_reg_data`.

**[master]** this leaks. The parallel driver knows about an array of registrars and has to pass
them down and wire them into the cloned collections itself, spacing them apart by hand so that two
threads do not share a cache line. It slightly violates the "the algorithm is unaware of
registration" idea that the rest of the design holds to.

**[degenerate_cases]** this was the redesign the leak was asking for. `CRegistratorFactory<Registrar>`
in `registrator.h` owns the main registrar, creates the clones in `InitClone(n_threads)`, hands
each worker its own through `GetRegistrator(thread_index)`, and merges them in
`CombineRegData()`. The padding that keeps them off each other's cache lines is computed rather
than hard-coded:

```cpp
constexpr uint4 cache_line_size = std::hardware_constructive_interference_size;
constexpr uint4 reg_margin = (cache_line_size + sizeof(Registrar) - 1) / sizeof(Registrar);
```

The parallel entry point there takes no registrar array at all —
`find_intersections(n_threads, segments)`. Registrars in this branch also implement `Reset()`, to
start counting again on the same collection, and `Flash()`, to flush anything a clone buffered
before it is destroyed.

Either way the invariant of the layering holds: algorithms never call registrars, collections call
exactly the one they were constructed with, and a parallel run is several independent
*(collection, registrar)* pairs running the same algorithm over disjoint ranges.

## Writing your own

A registrar needs `reg_type`, `register_pair`, `register_pair_and_point`, `Alloc`, `get_stat`,
`combine_reg_data` and `write_SVG` — the last two may be empty if you never run in parallel and
never emit SVG. Set `reg_type` honestly: claiming `point` when you do not need coordinates costs
real time in the inner loop, and omitting it when you do means `register_pair_and_point` is never
called.

This is what lets new ways of *consuming* intersections, and new geometric representations, be
added without touching the algorithms.

## See also

- [Usage](Usage) — putting a collection and a registrar together
- [New implementation](New-implementation) — the collection side of the contract
- [Command line](Command-line) — the `-r` flag
- [Intersecting pairs only](Intersecting-pairs-only-algorithm) — what the `point` bit switches off
- [Suboptimal, parallel](Suboptimal-parallel)
- [Degenerate cases](Degenerate-cases) — why the integer collection registers pairs only
