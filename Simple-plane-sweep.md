# Simple Plane Sweep Algorithm

> **Branch:** both branches  
> **Level:** overview · [branch differences](Branches)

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

### Removing a segment

The active set is a plain array, and removal is a linear scan plus a shift:

**[master]** the loop scans backwards from the end, swapping as it goes, and stops at the segment
it is looking for. **[degenerate_cases]** the same thing is written as `std::remove`, with an
assertion that exactly one element was removed.

Either way removal is O(VC) in the worst case. That is the trade: no balanced tree to maintain,
no node allocation, and an array that stays contiguous in cache — which is why the algorithm
does so well whenever the active set is small.

## Complexity Analysis

Time: **O(N · (log N + VC(S)))** — sorting the endpoints, plus one pass over the active set per
begin endpoint.  
Space: **O(N)**.

where:
- **N** = number of segments
- **VC(S)** = vertical cardinality — the maximal number of
segments crossing any vertical line for the set `S`.

VC(S) is computed by `prepare_ends` (see `CommonImpl::prepare_ends`)

For small VC(S) this is very efficient — so much so that the Balaban implementation falls back to
a close relative of it, `SISFindR`, when the average vertical cardinality is below 35 (see
[Cut-dispatching functions](Cut-dispatching-functions)). Choosing between the two automatically
for the whole input is not done here.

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
- **Method**: `CIntersectionFinder<is_line_seg>::simple_sweep()` in `intersection_finder.cpp`. **[master]** only.
- **Similar structure**: segment set management with pairwise intersection testing
- **Segment functions**: uses `_FindAndRegIPoints` for intersection detection

## See also

- [Trivial algorithm](Trivial-algorithm) — the baseline this improves on
- [Suboptimal algorithm](Suboptimal-algorithm) — what beats it once intersections get dense
- [Cut-dispatching functions](Cut-dispatching-functions) — `SISFindR`, the same idea inside Balaban
- [Bounding-rectangle intersection](Rectangles-algorithm) — uses the same final intersection test

### Helper Methods
- **Endpoint sorting**: Uses standard library `std::sort()` on segment endpoints
- **Intersection testing**: Delegates to geometry functions (`FindIntWith`, `IntPoint`)
- **Registration**: Calls registrator with found intersection pairs
