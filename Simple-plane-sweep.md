# Simple Plane Sweep Algorithm

## Overview

The simple plane sweep algorithm is a classical event-driven approach for finding segment intersections. It maintains a set of segments intersecting a vertical sweep line as the line moves from left to right across the plane, processing events at each endpoint.

## Algorithm Description

### Data Structures

The algorithm uses:
- **Sorted endpoints list**: All segment endpoints sorted by X-coordinate
- **Active segment set (VLineSegmentSet)**: Segments currently intersecting the sweep line, maintained in Y-order

### Execution Flow

1. **Initialize**: Create a sorted list of all segment endpoints (left and right endpoints combined) in ascending X order. Initially, the vertical sweep line is at X = -∞ and the active set is empty.

2. **Process endpoints from left to right**:
   - When encountering a **left (begin) endpoint** of segment s:
     - Add segment s to the active set
     - Set current segment to s (`SetCurSegment(s)`)
     - Find and register all intersections between s and **all currently active segments** in the set
     - Increment the active set size
   
   - When encountering a **right (end) endpoint** of segment s:
     - Remove segment s from the active set
     - Decrement the active set size

### Pseudocode

```
VLineSegmentSet = empty set 
Endpoints = GetEndpointsSortedByX()  // 2N endpoints total
for i = 0 to 2N-1: 
    s = SegmentNumber(Endpoints[i])
    if Endpoints[i] is a left endpoint:
        SetCurSegment(s)
        for each segment t in VLineSegmentSet:
            FindIntersectionsWithCurSegment(t)
        Add s to VLineSegmentSet

    else:  // Endpoints[i] is a right endpoint
        Remove s from VLineSegmentSet

```

### Segment Removal Implementation

The implementation uses **bubble-sort-style removal**:
- To remove segment s from the active set, the algorithm:
  1. Locates s in the set (scanning from the end backwards if optimized)
  2. Shifts elements backward to fill the gap
  3. Decrements the set size

This avoids the need for balanced tree structures but maintains simplicity at the cost of O(N) worst-case removal time.

## Complexity Analysis

Time Complexity: O(N (log N+VC(S))
Space Complexity O(N)

where:
- **N** = number of segments
- **VC(S)** = vertical cardinality — the maximal number of
segments crossing any vertical line for the set `S`.

VC(S) is computed by `prepare_ends` (see `CommonImpl::prepare_ends`)

For low values of VC(S), the algorithm is very efficient and 
can be chosen atomatically (not in this implementation).

**Advantages**:
- Simple, straightforward implementation
- Low memory overhead
- Good performance for segments with few intersections
- No complex data structure maintenance (unlike balanced trees)
- It is not difficult to add degenerate cases processing

**When to Use**:
- Small datasets (N < 1000)
- Segments' set with small VC(S)
- Teaching and educational purposes
- Baseline reference for performance comparison

## Practical Observations

According to the [Short Distribution](Short-distribution) documentation:
- For small K (few intersections), simple plane sweep is competitive with more complex algorithms
- It can win up to **40% faster** than Balaban suboptimal on very sparse segment configurations
- Performance degrades significantly as intersection density increases

## Code Pointers

### New Implementation (Template-based)
- **Class**: `CSimpleSweepIntFinder` in `new_int_finder.h`
- **Method**: `find_intersections(SegmentsColl& segments)`
- **Key operations**:
  - `PrepareEndpointsSortedList(Ends)` — sorts endpoints
  - `SetCurSeg(s)` — sets current segment
  - `SSCurSegIntWith(j)` — finds intersection (SS = Simple Sweep)

### Old Implementation (Function-pointer based)
- **Method**: `CIntersectionFinder<is_line_seg>::simple_sweep()` in `intersection_finder.cpp`
- **Similar structure**: segment set management with pairwise intersection testing
- **Segment functions**: Uses `_FindAndRegIPoints` for intersection detection

### Helper Methods
- **Endpoint sorting**: Uses standard library `std::sort()` on segment endpoints
- **Intersection testing**: Delegates to geometry functions (`FindIntWith`, `IntPoint`)
- **Registration**: Calls registrator with found intersection pairs
