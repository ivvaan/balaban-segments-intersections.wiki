# Intersection Registrars and Segment Collections

Balaban's algorithm in this project is intentionally split into three layers:

1. **Intersection algorithm** – purely topological, does not know anything about geometry internals or how intersections are stored.
2. **Segment collection** – an adapter that exposes the geometric operations needed by the algorithm on the underlying array of segments.
3. **Intersection registrator** – an adapter from "found intersection" events to an external subsystem that *needs* those intersections (counters, data structures, etc.).

This page describes the registration system (registrators) and how it interacts with the algorithms and collections in the current implementation.

> Note: the class name in the code is `IntersectionRegistrator`. In this text we call such objects *intersection registrars* for clarity.

---

## High‑level architecture

At a high level, the new implementation is structured as:

- **Algorithms** (in `new_int_finder.h`, `fast_finder.h`, `optimal_finder.h`, etc.) work with a *segment collection* template parameter and call methods like:
  - `segments.SetCurSeg(sn)`, `segments.SetCurSegCutBE(sn)`, `segments.TrivCurSegIntWith(j)`,
  - `segments.FindCurSegIntDownWith(...)`, `segments.FindCurSegIntUpWith(...)`, etc.

- **Segment collections** (e.g. `CLine1SegmentCollection`, `CLine2SegmentCollection`, `CArcSegmentCollection`, `CGraphSegmentCollection`, `CIntLineSegmentCollection`) are responsible for:
  - Providing geometric operations (ordering, intersection checks, clipping to the current stripe);
  - Knowing *which registrar* to call when an intersection is discovered:
    - They hold a pointer to an `IntersectionRegistrator`:
      ```cpp
      IntersectionRegistrator* registrator = nullptr;
      ```

- **Intersection registrars** encapsulate:
  - *What to do* with an intersection when it is found;
  - *What statistics* are returned to the caller after the algorithm finishes.

The intersection algorithms never directly touch the registrar. They only call collection methods, and those collection methods call the registrar internally.

---

## Intersection registrar interface and `reg_type`

A registrar class provides at least the following interface (simplified):

```
struct IntersectionRegistrator { // Bit flags describing what this registrar does / requires. // Defined in registrator.h, used throughout the codebase. static constexpr uint32_t reg_type = ...;
// Register an intersecting pair, without an explicit intersection point.
bool register_pair(uint4 s1, uint4 s2);

// Register an intersecting pair along with the intersection point.
bool register_pair_and_point(uint4 s1, uint4 s2, TPlaneVect p);

// Other methods to access statistics or stored results...
};
```

The key element is the static `reg_type` bitmask. It encodes both:

1. **What the registrar is able to handle** (pairs only / pairs + points).
2. **What the algorithm must provide** (does it need exact intersection points or only information about whether segments intersect).

For example:

- A "just counting" registrar can implement:
  - `register_pair` – increment a global counter;
  - `register_pair_and_point` – either ignore the point or forward to `register_pair`;
  - and set `reg_type` to indicate that it *does not require* intersection points to be computed for correctness.

- A "store all intersection points" registrar will:
  - Actually allocate and store `(s1, s2, p)` tuples;
  - Set `reg_type` so that collections know they must compute `p` and call `register_pair_and_point`.

This is heavily used in collections via `if constexpr` and static checks.

---

## Registrars in the new implementation

The new implementation supports several registrar types, selected at runtime via the `-r` command line switch (see `seg_int.cpp`, `utils.h`):

```
enum _Registrator 
{ 
per_segm_reg_just_count_stat            = 0, 
per_segm_reg_max_per_segm_stat         = 1, 
just_count                             = 2, 
store_pairs_and_ints_just_count_stat   = 3, 
just_count_require_intersections       = 4 
};
```

Very briefly:

- `per_segm_reg_just_count_stat`  
  Count intersections, also keep per‑segment counters; report *total number of intersections*.

- `per_segm_reg_max_per_segm_stat`  
  Same as above but the primary statistic is *maximum number of intersections per segment*.

- `just_count`  
  Only count total intersections, do not store per‑segment statistics.

- `store_pairs_and_ints_just_count_stat`  
  Actually store all intersection pairs and points (very memory hungry, usable only for small N). Statistic is still the total count.

- `just_count_require_intersections`  
  Registrar behaves as if it really stores intersection points: it *requires* the collections to compute intersection coordinates, but may discard them internally while still counting.

In all of these, `reg_type` drives how collections and finders behave.

---

## How collections use `reg_type`

Consider `CLine1SegmentCollection` (`lines1_collection.h`). It implements methods like:

```
template<class IntersectionRegistrator> class CLine1SegmentCollection { 
public: // ...
template <bool do_register = true> bool FindIntWith(REAL x1, REAL x2, uint4 s_);
bool FindCurSegIntDownWith(int4 s_); 
auto FindCurSegIntDownWith(int4* s_, int4* last); 
bool FindCurSegIntUpWith(int4 s_);
auto FindCurSegIntUpWith(int4* s_, int4* last); 

// ... 
};
```

Inside these functions, the registrar is only used through its type and `reg_type`:
```
void SetCurSegAndPoint(uint4 s) {
    cur_point = collection[s].BegPoint(); 
    SetCurSeg(s); 
    if constexpr ((IntersectionRegistratorreg_type & _RegistrationTypepoint) == 0) 
        active_end = cur_seg.EndPoint(); 
}

template <bool do_register = true> 
bool FindIntWith(REAL x1, REAL x2, uint4 s_) { 
    // ... geometric computation of intersection ... 
    if (!do_register) 
        return true;
    if constexpr ((RegistrationTypepoint & IntersectionRegistratorreg_type) != 0) 
        registrator->register_pair_and_point(cur_seg_idx, s, intersection_point); 
    else 
        registrator->register_pair(cur_seg_idx, s_);
    return true; 
}
```


Key points:

- If `IntersectionRegistrator::reg_type` has the `point` bit *set*, the collection computes the intersection point and calls `register_pair_and_point`.
- If not, it can avoid computing the actual point and only call `register_pair`.

The same pattern appears in `CLine2SegmentCollection`, `CArcSegmentCollection`, `CIntLineSegmentCollection`, etc.

This allows:

- Using the same algorithms and collections for “points + pairs” and “pairs only”:
  - no branching on a runtime flag;
  - no virtual calls in the hot path (everything is resolved at compile time through templates).

---

## How algorithms interact with collections and registrars

The intersection algorithms (`CTrivialIntFinder`, `CSimpleSweepIntFinder`, fast/optimal finders) are templated on a *segment collection* type, not on a registrar type directly:
```
class CTrivialIntFinder { 
public: 
    template<class SegmentsColl> 
    void find_intersections(SegmentsColl &segments) { 
        uint4 N = segments.GetSegmNumb(); 
        for (uint4 i = 0; i < N-1; ++i) { 
            segments.SetCurSeg(i); 
            for (uint4 j = i + 1; j < N; ++j) 
                segments.TrivCurSegIntWith(j); 
            }; 
        }; 
    };
```

- The algorithm invokes purely *topological* operations from the collection:
  - `SetCurSeg(i)`, `TrivCurSegIntWith(j)`.

- The collection:
  - knows the actual concrete segment type (`TLineSegment1`, `TLineSegment2`, `TArcSegment`, `TIntegerSegment`, etc.);
  - knows the current `IntersectionRegistrator*` and calls its methods when appropriate.

This separation ensures:

- Algorithms do not depend on particular geometric representation.
- Algorithms do not depend on how or where intersections are stored.

The registrar is effectively an implementation detail of the collection from the algorithm’s point of view.

---

## Where registrars are created and wired

The wiring happens in the “front end” code (`seg_int.cpp`, `intersection_finder.cpp`, `intersection_finder.h`):

- Command line options (`-r`, `-a`, `-s`, `-d`, etc.) determine:
  - which registrar implementation to instantiate;
  - which segment type / collection type to use;
  - which algorithm (trivial, simple sweep, fast, optimal, Bentley–Ottmann, etc.) to run.

- The registrar is passed into the segment collection constructor or via `SetRegistrator`:
```
MyRegistrar reg(...); 
CLine1SegmentCollection<MyRegistrar> coll(..., &reg);
```

-The algorithm then receives only the collection:
```
CFastIntFinder finder; finder.find_intersections(coll);
```

From the registrar’s perspective:

- It gets called during the run;
- After the run finishes, the outer code queries it for:
- total intersection count;
- maximum intersections per segment;
- stored pairs/points, etc.

---

## Limitations and current parallel handling

In the current code, parallel versions of the suboptimal algorithm need *multiple* registrars (one per worker / stripe / thread). This leads to a somewhat leaky dependency:

- The parallel driver currently knows about an array of registrars and has to pass themdown or wire them into collections appropriately.
- This slightly violates the original idea “algorithm is unaware of registration details”.

This is an areaexplicitly considered for redesign (e.g. via factories or composite registrars) but **the current implementation** as of this branch still:

- Exposes one registrar pointer in each collection;
- Uses different registrar instances for different collections in parallel runs;
- Merges results at the higherlevel.

From the wiki perspective, it is important to understand:

- Algorithms never call registrars directly.
- Collections always call one registrar instance they were constructed with.
- Parallel modes are implemented by creating *separate (collection, registrar)* pairs and running the same algorithm on disjoint subsets of input segments.

---

## Summary

- **Intersection registrars** are the interface between the intersection-finding engine and anyexternal subsystem that needs the intersections.
- **Algorithms** are pure in the sense that they operate only on the abstract segment collection interface and never touch registrars directly.
- **Segment collections** adapt raw arrays of segments to the algorithm, and route discovered intersections to the registrar, using `reg_type` to decide whether to compute and pass explicit intersection points.
- Different registrar implementations provide:
- simple counting,
-per‑segment statistics,
- full storage of pairs and intersection points,
- or combinations of these.
- Parallel implementations create multiple independent(collection, registrar) pairs and later combine registrar results at the outer level.

This design allows adding new ways to *consume* intersections (new registrars) and new geometric segment representations (new collections) without changing the core algorithms.
