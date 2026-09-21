# Intersecting-pairs-only Algorithm (Optimized Version for Finding Intersection Pairs)

> **Branch:** `master` only · the underlying idea also lives inside the New implementation collections in both branches  
> **Level:** overview · [branch differences](Branches)

## Core Idea

This is a special optimized version of the Balaban algorithm that is capable of finding only intersecting pairs of segments. The algorithm leverages the straightness properties of line segments to significantly accelerate the computation by replacing complex intersection checking with simple Y-coordinate comparisons.

### Working Principle

#### Y-order on the right boundary 
To find intersecting pairs of line segments within a vertical stripe, it is possible to use the difference in Y-order of segments on the left and right boundaries of the stripe:

- If two segments have the same Y-order on the left boundary of the stripe but different Y-order on the right boundary, then they must intersect within the stripe
- This allows replacing a complex intersection checking function (containing dozens of operations) with simple Y-coordinate comparisons
- Segments that maintain the same Y-order on both boundaries cannot intersect within the stripe

#### Right end location
- When searching for intersections of the current segment 
["down the staircase"](Split), to check the intersection with the next stair it is enough to check that the rightmost point of 
the segment in the strip (this can be the end of the segment or the point where it is cut off by the strip) lies below this stair.

## Implementation

### Old Implementation (Function-pointer Based)

In the [Old](Old-implementation) implementation, the `balaban_no_ip` function implements this idea as a separate algorithm variant:

```
void balaban_no_ip(uint4 n, PSeg _Scoll[]);
```
Key data structures and helper functions:
- `no_ipSegmentInfo` - structure containing segment index `s` and cached Y-coordinate `y` at the current x-position
- `no_ipL`, `no_ipR`, `no_ipQ` - arrays storing segment information during algorithm execution
- `no_ipSplit`, `no_ipMerge`, `no_ipFindInt`, `no_ipFindIntI`, `no_ipSearchInStrip` - core algorithm operations
- `no_ipAllocMem`, `no_ipExchangeLR` - memory management helpers

**Key Difference**: Instead of computing and registering intersection points, the `no_ipFindInt` function only checks Y-coordinates and registers intersecting pairs via `_RegIntersection` with `NULL` as the point coordinate parameter (indicating no intersection point is available).

The optimization logic:
- `no_ipSplit` compares Y values at the right stripe edge instead of computing actual intersections
- `no_ipMerge` uses Y-value ordering to match segments from the parent [staircase](Staircase)
- Intersection detection becomes: `no_ipQ[step].y > cur_L_pos->y` (coordinate comparison instead of geometric computation)


### New Implementation (Class-based with Internal Buffering)

In the [New](New-implementation) implementation, the concept is integrated as an internal buffering mechanism within the segment collection class. A prime example of this can be observed in the `CLine1SegmentCollection` class, particularly the `chopped_Y` member. The refined workflow is as follows:

- During `SetCurSegCutBE()` (Set Current Segment Cut Begin-End), the Y-value of the current segment at stripe boundaries is computed and cached
- These cached Y-values are used for efficient intersection checks via coordinate comparisons instead of full intersection testing
- Functions like `FindCurSegIntDownWith()`, `FindCurSegIntUpWith()` leverage these cached Y-values for fast checking

### IMPORTANT!!!

To correctly cache all necessary segments `SetCurSegCutBE()` needs additional calls compared to non 
caching situation. If you implement your own segment collection caching by `SetCurSegCutBE()` calls,
**CYourCollection::get_coll_flag(_Coll_flags::needs_SetCurSegCutBE_at_start) must return _Coll_flag_state::state_true**

## Performance Characteristics

**When to Use**:
- When only intersecting segment pairs are needed (no intersection coordinates required)
- When only some of intersecting segements intersection points are actually used 
(for example red-blue intersections) and they can be found using intersection function for 
appropriate pairs found.

**Advantages**:
- Complex intersection checking (with point computation) is replaced with Y-coordinate comparisons
- Particularly effective for dense segment configurations

**Limitations**:
- Applicable only to straight line segments (not curves)
- Intersection points are not available (only pairs are registered)
- Require more memory to store Y coords
- Correct degenerate case (Y coords are equal) handling can wipe out all advantages 
## Related Functions and Structures

**Old Implementation**:
- Entry point: `CIntersectionFinder<is_line_seg>::balaban_no_ip()`
- Registration: via `_RegIntersection(..., s1, s2, 1, NULL)` - pairs only, no coordinates
- Supporting functions: `no_ipFindInt()`, `no_ipSplit()`, `no_ipMerge()`

**New Implementation**:
- Entry point: methods provided by segment collection class
- Key methods: `SetCurSegCutBE()`, `FindCurSegIntDownWith()`, `FindCurSegIntUpWith()`

## Practical Remarks

1. Both implementations require segments to be linear (not curves with variable slope)
2. The new template-based implementation is more flexible and integrates better with modern C++ practices
3. For segments with high intersection density, this optimization yields greater performance improvement
4. The tradeoff is: faster execution vs. no intersection point coordinates and more memory usage
5. Can be combined with parallel processing in the new implementation via `find_intersections(..., n_threads, regs[])`

## Complexity Analysis

- **Time**: **O(N log² N + K)** — the same as the full suboptimal algorithm; what changes is the
  constant in front of `K`, not the shape.
- **Space**: one extra `REAL` per segment for the cached `Y` values (`chopped_Y`).
- **Practical Performance**: Actual speedup depends on:
  - Cost of geometric predicates in the segment collection implementation
  - Cache locality of Y-value access patterns
  - Number and distribution of intersections K

## Code References

- Old implementation: `CIntersectionFinder<is_line_seg>::balaban_no_ip()` in `intersection_finder.cpp`
- New implementation: `CFastIntFinder::find_intersections()` and `COptimalIntFinder::find_intersections()` in `fast_finder.h` and `optimal_finder.h`
- Test/example usage: segment collection classes implementing the required interface

## See also

- [Suboptimal algorithm](Suboptimal-algorithm) — the algorithm this modifies
- [SearchInStrip](Search-in-strip) — where the same equivalence is used in the opposite direction
- [Merge](Merge) — `no_ipMerge`, the cached comparison in place of a predicate
- [Branches](Branches) — this variant exists only in `master`
