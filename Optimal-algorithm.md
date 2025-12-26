# Optimal Algorithm

## Overview

This implementation is based on the original paper by Ivan J. Balaban: "An optimal algorithm for finding segments intersections," Proceedings of the Eleventh Annual Symposium on Computational Geometry, pp. 211–219, June 5–7, 1995, Vancouver, British Columbia, Canada. ([Available from ACM Digital Library](https://dl.acm.org/doi/pdf/10.1145/220279.220302))

The optimal algorithm builds on all improvements described in the [Suboptimal Algorithm](Suboptimal-algorithm) documentation, including:
- Segment "bubbling up" to efficiently find internal intersections
- Adaptive stripe subdivision strategy for improved performance

The key enhancement is inheritance of ancestor staircase segments, which reduces the recursion depth and achieves O(N log N + K) complexity.

## Key Differences from the Paper

The original paper's splitting procedure for the optimal algorithm is unnecessarily complicated. Specifically, Condition 3 (p. 216) is redundant and has been removed from this implementation.

Additionally, instead of inheriting one segment per four (as suggested in the paper), this implementation inherits one segment per 16 (controlled by the `inherit_each` constant, currently set to 15). This provides a better balance between recursion depth and staircase complexity.

## Recursion Depth Control

To maintain the O(N log N + K) complexity guarantee, the implementation limits the maximum number of consecutive recursive calls without stripe subdivision to a constant value (currently 32, defined as `max_call` in the code).

## Optimal Split Procedure

The optimal Split procedure constructs a new staircase D and updates the active segment list L using the parent staircase F and the current L. The procedure follows these steps:

### Initialization
1. Set the first inherited stair (specifically, the stair at position `inherit_offset`) as the *candidate to inherit*
2. Initialize the constructed staircase D as empty (with an implicit sentinel as the *last stair*)
3. Initialize the *current segment* as the first segment in L

### Main Loop

Repeat until both the parent staircase F and the active list L are exhausted:

1. **Inherit steps from parent staircase:** While the *candidate to inherit* is positioned "left below" the *current segment* (see definition below):
   - Add the *candidate to inherit* to staircase D, making it the new *last stair*
   - Advance the *candidate to inherit* by `inherit_each` positions (approximately every 16 stairs)

2. **Process current segment:**
   - If the *current segment* has an endpoint inside the current stripe, **or** it intersects the *last stair*, **or** it intersects the *candidate to inherit*:
     - Add it to the new L (segments not covering the stripe or needing further processing)
   - Otherwise:
     - Add it to staircase D, making it the new *last stair*
   
   - Advance to the next segment in L

### Definition

**Segment s1 is "left below" segment s2** if s1 is positioned below s2 on the left vertical boundary of the current stripe.

## Adaptive Strategy: Suboptimal Fallback

An additional performance optimization uses the suboptimal (faster) procedures when the parent staircase is "small" — that is, when it has fewer than `big_staircase_threshold` stairs (currently 64 in the new implementation, 128 in the old implementation).

This hybrid approach leverages the strengths of both algorithms:
- For small parent staircases, the simpler suboptimal procedures are faster
- For large parent staircases, the optimal procedures reduce recursion depth

## Performance Testing: Mixed Distribution

To demonstrate situations where the optimal algorithm can outperform the suboptimal variant, a special test distribution called **Mixed** has been added.

### Mixed Distribution Description

The Mixed distribution is a combination of:
- **"Long" segments** (1/3 of total): Nearly X-parallel segments with heights scaled by p/N
- **"Short" segments** (2/3 of total): Short segments with lengths scaled by p/N

where p is a user-supplied parameter and N is the total number of segments.

### Construction Details

**"Long" segments** are constructed as follows:
1. Generate a set of segments with uniformly distributed endpoints
2. Scale the Y-extent (height) of each segment by the factor p/N

**"Short" segments** are constructed as follows:
1. Generate a set of segments with uniformly distributed endpoints
2. Scale the length of each segment by the factor p/N

### Performance Results

On the Mixed distribution:
- The optimal algorithm can be faster than the suboptimal variant starting from several millions segments
- It also outperforms the Bentley & Ottmann algorithm

![Fast (suboptimal) vs optimal for mixed distribution](https://github.com/ivvaan/balaban-segments-intersections/blob/master/img/fast_vs_optimal.png)


**Practical Note:** The Mixed distribution is highly artificial and does not represent typical real-world data. Therefore, for practical applications, the suboptimal (fast) algorithm is recommended in most cases.

## Code Pointers

- **New implementation (template-based SHF):**
  - `COptimalIntFinder` class in `optimal_finder.h`
  - `optSplit`, `optFindIntI`, `optMerge` methods
  - Constants: `inherit_each`, `inherit_offset`, `big_staircase_threshold`, `max_call`

- **Old implementation (function-pointer SHF):**
  - `CIntersectionFinder<is_line_seg>::optFindR` in `intersection_finder.cpp`
  - `optSplit`, `optFindIntI`, `optMerge` helper functions
  - Same constant definitions

## Related Documentation

- [Suboptimal Algorithm](Suboptimal-algorithm) — foundation and core concepts
- [Home](Home) — overview of all algorithms