# New Implementation (Template-Based)

## Overview

The new implementation uses a **template-based approach** to segment handling. Unlike the old function-pointer design, segment handling functions (SHF) have **compile-time linkage** through duck typing. This enables compile-time optimization and inlining, resulting in **significantly faster code generation** compared to runtime function pointer indirection.

### Key Design Principles

1. **Template-based segment collections**: Segments are accessed through a template interface, not opaque `void*` pointers
2. **Duck typing**: The algorithm works with any type that implements the required interface
3. **Compile-time optimization**: Inlining and specialization produce faster, tighter code
4. **Degenerate case handling at collection level**: The segment collection interface handles all edge cases, leaving algorithm code unchanged

## Segment Collection Interface (SegmentsColl)

To use the new implementation, you must implement a segment collection class that provides the following interface. The template parameter is the type of intersection registrator used for reporting results.

### Endpoint and Segment Enumeration

 **Segments** are numbered from `0` to `N-1`. The relationship between segments and endpoints depends on the implementation:

- **Example (CLine1SegmentCollection)**: Segment `i` has endpoints `2i` (begin) and `2i+1` (end)
- **Example (CArcSegmentCollection)**: Segment `i` has endpoints `6i` (begin), `6i+3` (end).

**Critical requirement**: The segment collection must provide static methods `get_segm(endpoint_num)` and `is_last(endpoint_num)` to convert between endpoints and segment numbers.

### Segment Handling Function Methods

The segment collection must implement the following methods:

| # | Method Signature | Purpose |
|---|------------------|---------|
| 1 | `void SetCurStripe(uint4 left, uint4 right)` | Set current vertical stripe bounds using left and right endpoint numbers |
| 2 | `bool LBelow(int4 s1, int4 s2)` | Check if segment **s1** is below **s2** on the **left** vertical line (at left bound of stripe) |
| 3 | `bool RBelow(int4 s1, int4 s2)` | Check if segment **s1** is below **s2** on the **right** vertical line (at right bound of stripe) |
| 4 | `void SetCurPoint(uint4 p)` | Set **p** (endpoint number) as current point |
| 5 | `bool UnderCurPoint(int4 s)` | Check if segment **s** is under the current point |
| 6 | `void PrepareEndpointsSortedList(uint4* epoints)` | Get sorted array of all endpoint numbers (by X-coordinate) |
| 7 | `void SetCurSeg(uint4 s)` | Set segment **s** as current segment |
| 8 | `bool TrivCurSegIntWith(int4 s)` | Find and register intersections of current segment with **s** (trivial check: only endpoints involved) |
| 9 | `bool SSCurSegIntWith(int4 s)` | Find and register intersections of current segment with **s** (simple sweep: full segment overlap check) |
| 10 | `bool FindCurSegIntUpWith(int4 s)` `auto FindCurSegIntUpWith(int4* s, int4* last)` | Find and register intersections with **s** **above** current position in current stripe. Second overload - same for segments from s to last, returns first non intersecting segment |
| 11 | `bool FindCurSegIntDownWith(int4 s)` `auto FindCurSegIntDownWith(int4* s, int4* last)` | Find and register intersections with **s** **below** current position in current stripe. Second overload - same for segments from s to last, returns first non intersecting segment |
| 12 | `bool IsIntersectsCurSegUp(int4 s)` | Check if current segment intersects **s** **above** (no registration) |
| 13 | `bool IsIntersectsCurSegDown(int4 s)` | Check if current segment intersects **s** **below** (no registration) |
| 14 | `void SetCurSegCutBE(uint4 s)` | Set segment **s** and clip it to current stripe bounds (both ends clipped) |
| 15 | `void SetCurSegCutBeg(uint4 s)` | Set segment **s** and clip it to stripe's left bound |
| 16 | `void SetCurSegCutEnd(uint4 s)` | Set segment **s** and clip it to stripe's right bound |
| 17 | `void SetCurSegAndPoint(uint4 s)` | Set segment **s** and its begin point as current |
| 18 | `void SortAt(uint4 pt, uint4 n, int4* L)` | Sort array **L** (of **n** segments) using **pt** (endpoint number) as comparison vertical line |
| 19 | `uint4 GetSegmNumb()` | Return total number of segments |
| 20 | `IntersectionRegistrator* GetRegistrator()` | Return pointer to registrator object |
| 21 | `void SetRegistrator(IntersectionRegistrator* r)` | Set registrator object |
| 22 | `uint4 get_sentinel(bool is_top)` | Get sentinel value for top or bottom sentinel (if supported) |

### Static and Compile-Time Information

The segment collection must also provide:
```
  static constexpr _Coll_flag_state get_coll_flag(_Coll_flags flag) {
    return _Coll_flag_state::state_unimplemented;
  }

```
`get_coll_flag` indicates support for optional features (e.g., sentinels, line segments). 
You can check for these flags in algorithm implementations to enable optimizations. 
But the core algorithm logic must not depend on them and you can return `state_unimplemented` 
for all flags if unsure.

## Provided Segment Collection Implementations

The library provides complete implementations for common segment types in the following files:

### `CLine1SegmentCollection<IntersectionRegistrator>`

**Header**: `lines1_collection.h`

Implements line segments using **vector representation**: `(origin, shift)` where the segment goes from `origin` to `origin + shift`.

**Optimizations**:
- Compile-time y-value caching when intersection points not needed
- Y-coordinate comparison without computing actual intersections
- Endpoint encoding: segment `i` has endpoints `2i` (begin) and `2i+1` (end)

### `CLine2SegmentCollection<IntersectionRegistrator>`

**Header**: `lines2_collection.h`

Implements line segments using **coefficient representation**: `y = a*x + b, x1 ≤ x ≤ x2`.

**Characteristics**:
- Faster Y-at-X computation (single multiplication)
- Fast GetX(pt) just take an element from an array
- Simpler intersection testing (linear equation solving)
- Endpoint encoding: segment `i` has endpoints `4i` (begin) and `4i+2` (end)

### `CArcSegmentCollection<IntersectionRegistrator>`

**Header**: `arcs_collection.h`

Implements **circular arc segments** (portions of circles).

**Characteristics**:
- Non-line segments, allowing multiple intersections
- Fast GetX(pt) just take an element from an array
- Used with  `_Coll_flags::line_segments` `state_false` specialization
- Endpoint encoding: segment `i` has endpoints `6i` (begin) and `6i+3` (end)

### `CGraphSegmentCollection<IntersectionRegistrator>`

**Header**: `graph_collection.h`

Implements **polygon edge sequences** (graph cycles/polylines).

**Characteristics**:
- Segments are edges connecting consecutive vertices
- Useful for testing on geometric graphs
- Example of some degenerate cases (several segments have common endpoint) processing

### `CIntegerSegmentCollection<IntersectionRegistrator>`
**Header**: `int_lines_collection.h`

Implements segments with **integer coordinates**.
**Characteristics**:
- Uses integer (i.e. exact) arithmetic  for all geometric computations
- Does not calculate intersection points as it breaks integer arithmetic model 
(only intersecing pairs are registered)
- Processes degenerate cases correctly:
	- Segments with coinciding endpoints
	- Overlapping segments
	- Vertical segments
	- Segments touching at a single point
	- endpoints with same x-coordinate
- Does not support optimizations for line segments (all `_Coll_flags::line_segments` return `state_false`)
- Does not support zero-length segments, i.e. segments with coinciding endpoints. 
They are ignored during processing.

## Algorithms and Their Method Requirements

The new implementation provides the following algorithms, each using specific segment collection methods:

### Simple Algorithms

| Algorithm | Class | Methods Used | Note |
|-----------|-------|--------------|------|
| **Trivial** | `CTrivialIntFinder` | 7, 8, 22 | Tests all O(N²) segment pairs |
| **Simple Plane Sweep** | `CSimpleSweepIntFinder` | 6, 7, 9, 22 | Maintains active segment set |

### Balaban-Based Algorithms

| Algorithm | Class | Methods Used | Complexity | Note |
|-----------|-------|------------|-----------|------|
| **Fast (Suboptimal)** | `CFastIntFinder` | 1-7, 10-18, 22, 23 | O(N log^2 N + K) | Divide-and-conquer with segment bubbling |
| **Optimal** | `COptimalIntFinder` | 1-7, 10-18, 22, 23 | O(N log N + K) | With staircase inheritance |
| **Memory-Saving** | `CMemSaveIntFinder` | 1-7, 10-18, 22, 23 | O(N log^2 N + K) | Minimized memory footprint |
| **Parallel Fast** | `CFastIntFinder::find_intersections()` | 1-7, 10-18, 22, 23 | O(N log^2 N + K) per thread | Multi-threaded stripe processing |

## Class Hierarchy
```
CommonImpl (base implementation with FindR, Split, Merge, InsDel) 
		↓ 
		CFastIntFinder (suboptimal divide-and-conquer) 
				↓ 
				COptimalIntFinder (optimal with staircase inheritance)
```

**CommonImpl** contains the core algorithm logic, which is inherited and specialized by the faster and optimal variants.

## Degenerate Case Handling

One of the **major advantages** of the new implementation is the possibility of handling of degenerate cases outside the main algorithm:

### How Degenerate Cases May Be Handled

**The key insight**: The algorithm implementation works **only with integer indices** (segment and endpoint numbers). 
All geometric details are delegated to the segment collection interface.

Click here to see more about [Degenerate Case Handling](Degenerate-cases). 

## Code Pointers

### Core Framework Files

- **Base class**: `CommonImpl` in `new_int_finder.h`
  - Contains: `FindR`, `Split`, `Merge`, `InsDel`, `SearchInStrip`
  - Algorithm-independent core logic

- **Fast variant**: `CFastIntFinder` in `fast_finder.h`
  - Extends: `CommonImpl`
  - Implements: `Split4LineSeg`, `Split4NonLineSeg`, `Merge`, `SearchInStrip`

- **Optimal variant**: `COptimalIntFinder` in `optimal_finder.h`
  - Extends: `CFastIntFinder`
  - Adds: `Split` with staircase inheritance, `FindIntI` for internal intersections
  - Implements: Optimal-specific recursion logic

### Segment Collection Implementations

- **Line segments (vector form)**: `CLine1SegmentCollection<T>` in `lines1_collection.h`
- **Line segments (coefficient form)**: `CLine2SegmentCollection<T>` in `lines2_collection.h`
- **Arc segments**: `CArcSegmentCollection<T>` in `arcs_collection.h`
- **Graph segments**: `CGraphSegmentCollection<T>` in `graph_collection.h`

### Integration Point

**File**: `test_coll.cpp` / `test_coll.h`
- Functions: `find_int<Counter>()`, `_find_int<Counter>()`
- Purpose: Template instantiation and algorithm dispatch

## Comparison with Old Implementation

| Aspect | Old (Function-Pointer) | New (Template-Based) |
|--------|------------------------|----------------------|
| **Abstraction** | `void*` pointers with function pointers | Template duck-typing |
| **Linkage** | Runtime (function pointers) | Compile-time (templates) |
| **Optimization** | Limited (can't inline across boundaries) | Full (compiler optimizes entirely) |
| **Degenerate cases** | Requires algorithm changes | Handle in segment collection only |
| **Compilation** | Fast (minimal templates) | Slower (template instantiation) |
| **Resulting code size** | Smaller (shared code) | Larger (specialized code) |
| **Runtime performance** | Slower (indirection) | Faster (inlined, optimized) |
| **Type safety** | Lost with `void*` | Full compile-time checking |

## Using the New Implementation

### Basic Usage
```
// Create segment collection 
CLine1SegmentCollection<SimpleCounter> coll(n_segments, segment_data, registrator);
// Find intersections using fast algorithm 
CFastIntFinder finder; 
finder.prepare_ends(coll); 
finder.find_intersections(coll);
// Results are available via registrator object
```

### With Different Algorithms
```
// Simple sweep 
CSimpleSweepIntFinder simple; 
simple.find_intersections(coll);
// Optimal algorithm 
COptimalIntFinder optimal; 
optimal.prepare_ends(coll); 
optimal.find_intersections(coll);
// Parallel version 
CFastIntFinder parallel; 
parallel.prepare_ends(coll); 
parallel.find_intersections(coll, n_threads, registrators);

```

## Related Documentation

- [Old Implementation](Old-implementation) — function-pointer based alternative
- [Suboptimal Algorithm](Suboptimal-algorithm) — core Balaban algorithm
- [Optimal Algorithm](Optimal-algorithm) — optimal with staircase inheritance
- [Simple Plane Sweep](Simple-plane-sweep) — classical sweep-line approach
- [Trivial Algorithm](Trivial-algorithm) — baseline O(N²) approach