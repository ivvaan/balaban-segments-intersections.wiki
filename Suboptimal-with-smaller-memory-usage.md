# Suboptimal Algorithm with Smaller Memory Usage (Memory-Saving Variant)

> **Branch:** `master` only  
> **Level:** overview · [branch differences](Branches)

## Overview

The **memory-saving variant** of the suboptimal Balaban algorithm (`CMemSaveIntFinder`) eliminates the traditional **R array** with an **alternating buffer**: instead of keeping `L` and `R` side by side, it reuses the `L` array alone, filling it from the front on one Split-Merge cycle and from the back on the next.

> This is *not* a ring buffer. Nothing wraps around and there is no modular indexing — the fill simply changes ends, and which end is current is tracked by the `from_begin` flag.

This optimization reduces memory usage by approximately **4N bytes per segment** (one `int4` array) while maintaining O(N log² N + K) time complexity.

## Core Principle: Alternating "Head-Tail" Buffer Filling Strategy

### Traditional Approach (Fast Algorithm)

The standard suboptimal algorithm maintains three arrays during the **Split-Merge cycle**:
```
L array (active segments): [s1, s2, s3, ..., sN] 
Q array (staircases):       [q1, q2, q3, ..., qm] 
R array (temporary):       Used during Merge
```

**Merge operation**: Merges `Q` staircase and `L` array, placing result in `R`. Then swaps `L ↔ R`.

### Memory-Saving Approach

Instead of a dedicated `R` array, the algorithm uses the **unused portion of the `L` array** as temporary storage:
```
If L is filled from beginning: 
[ filled segments' data |   free space used by Merge ] 
└─ L_size elements ────┘ └─ write from end backward ─┘

If L is filled from end: 
[ free space used by Merge | filled segments' data ] 
└─ write from beginning ──┘ └─ L_size elements ────┘
```

This requires tracking the **fill direction** with a `from_begin` flag.

## Implementation: CMemSaveIntFinder

### Class Definition

**File**: `mem_save_finder.h`


### Key Methods

#### 1. `Split`

Splits active segment list `L` into a new [staircase](Staircase) in `Q` and remaining segments, placing result back in `L`.


**Logic**:
1. Set `_L` pointer based on current fill direction
2. Process segments: place into `Q` or keep in `L`
3. Always reset `from_begin = true` for next iteration
4. Return count of remaining segments in `L`

#### 2. `Merge`

Merges `Q` staircase with `L` segments, placing result back in `L` (either end or beginning based on `from_begin`).

**Case 1: `from_begin == true` (L filled from start)**
Takes merging segments from last to first (from  L[cur_Size-1] to L[0]).
Places merged segments from end to begin (From L[L_Len-1] to L[L_len-new_Size]). 
Set `from_begin == false` aftermath 

**Case 2: `from_begin == false` (L filled from end)**
Takes merging segments from the end from first to last (from  L[L_len-cur_Size] to L[[L_len-1]).
Places merged segments from begin in normal order (From L[0] to L[new_Size-1]). 
Set `from_begin == true` aftermath 

All another functions are adopted to this alternating mechanics.


## Memory Layout Example

### Initial State (from_begin = true)

```
L array: [s0 s3 s5 | unused  |  unused | unused |  unused ] 
Q array: [q0 q1 | q2 q3] (staircases q0 q1 and q2 q3)
```
### Merge started s3 s5 and q2 q3 merged, s0 - not yet

```
L array: [s0 | unused | unused | s3  |  q2 | q3 |  s5 ] 
Q array: [q0 q1 | unused unused] (staircase q0 q1 left)
```
### Merge finished
```
L array: [unused | unused | s0 | s3  |  q2 | q3 |  s5 ] 
Q array: [q0 q1] (staircase q0 q1 )
```


## Performance Characteristics

| Aspect | Value |
|--------|-------|
| **Time Complexity** | O(N log² N + K) |
| **Space Complexity** | Reduced |
| **Memory Saved** | ~4N bytes (one `int4*` array) |
| **Cache Locality** | Slightly reduced (alternating access patterns) |
| **Code Complexity** | Higher (direction tracking) |

## Advantages vs. Fast Algorithm

| Aspect | Fast (CFastIntFinder) | Memory-Save (CMemSaveIntFinder) |
|--------|----------------------|--------------------------------|
| **Code simplicity** | Simpler (L ↔ R swap) | More complex (direction tracking) |
| **Cache efficiency** | Better (single block) | Slightly worse (fragmented) |
| **Time complexity** | O(N log² N + K) | O(N log² N + K) |
| **Suitable for** | Normal cases | Memory-constrained systems |

## What it costs

The saving is one `int4` array of length VC(S) — about `4·VC` bytes, which next to the segment
data itself is small. In exchange the fill direction has to be tracked through `Split`, `Merge`,
`InsDel` and `SearchInStrip`, every one of which grows a branch, and access alternates between
the two ends of one array instead of streaming through two.

Measured, it comes out slightly **slower** than the plain variant — in the benchmark output it
appears as `fast 'no R'` and typically trails `fast` by a few percent. Treat it as a
demonstration that the `R` array can be eliminated, not as the variant to reach for.

## Usage


### When to Use

- **Embedded systems**: Limited heap/stack memory
- **Very large N**: When N exceeds available memory with fast algorithm
- **Benchmark purposes**: Compare memory vs. speed tradeoffs
- **Academic interest**: Study algorithm optimization techniques

## Comparison with Other Variants

| Variant | Array Count | Class | Characteristics |
|---------|------------|-------|-----------------|
| **Fast** | 2 (L, R) | `CFastIntFinder` | Standard divide-and-conquer, simple |
| **Memory-Save** | 1 (`L`, filled alternately from each end) | `CMemSaveIntFinder` | Alternating buffer, complex, memory-efficient |
| **Optimal** | 2 (L, R) + inherited | `COptimalIntFinder` | Staircase inheritance, O(N log N + K) |
| **Parallel** | Multiple copies | `CFastIntFinder` with threading | Thread-local collections |

## Code Pointers

### Implementation Files

- **Header**: `mem_save_finder.h`
  - Class: `CMemSaveIntFinder`
  - Methods: `find_intersections`, `SearchInStrip`, `Split`, `Merge`, `InsDel` — the
    `ms*`-prefixed names belong to the [Old implementation](Old-implementation) only

- **Inherited from**: `CommonImpl` (in `new_int_finder.h`)
  - Core: `prepare_ends`, `InitialCutting`, `FindR`, `FindRNoChecks`

- **Integration**: `test_coll.cpp`
  - Entry point: Algorithm dispatch for memory-save variant

### Public Interface
```
template<class SegmentsColl> void find_intersections(SegmentsColl& segments);
```

**Parameters**:
- `segments`: Segment collection implementing the required interface

**Results**: Available through segment collection's registrator object

## See also

- [Suboptimal algorithm](Suboptimal-algorithm) — the variant this modifies
- [Split](Split) — including `CMemSaveIntFinder::Split` and its `INT_MAX` marking
- [Merge](Merge) — including the two mirror-image bodies of `CMemSaveIntFinder::Merge`
- [InsDel and bubbling up](InsDel-and-bubbling-up) — the mirrored `InsDel`, and the `L_size < 2` reset
- [Optimal algorithm](Optimal-algorithm) — O(N log N + K) with staircase inheritance
- [New implementation](New-implementation)
- [Fantastic speed for the Random distribution](Fantastic-speed-for-Random-distribution) — where `fast 'no R'` appears in the numbers
- [Branches](Branches) — this variant exists only in `master`

