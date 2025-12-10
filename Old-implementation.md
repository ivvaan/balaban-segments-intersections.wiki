# Old Implementation (Function-Pointer Based)

## Overview

The old implementation uses a **function-pointer based** design pattern for segment handling. This approach provides flexibility by allowing different segment types to be plugged in without modifying the algorithm code. Segments are passed as opaque `void*` pointers to hide their internal structure, and all segment operations are performed through function pointers (Segment Handling Functions — SHF).

## Design Philosophy

**Key Principles:**
1. **Encapsulation via void pointers**: Segment internal structure remains hidden from the algorithm implementation
2. **Flexibility through function pointers**: Different segment types (line segments, arcs) can be supported without code duplication
3. **Single algorithm implementation**: Core algorithm logic is template-instantiated for line vs. non-line segments only

**Trade-off:**
- The algorithm has direct access to segment coordinates and real-valued geometric properties
- To support degenerate cases (e.g., overlapping endpoints), **algorithm implementation must be changed**, not just the SHF
- This is more restrictive than the new template-based implementation where degenerate cases are handled by the segment collection interface

## Segment Handling Functions (SHF)

All segment operations are abstracted through the following function pointer types (defined in `intersection_finder.h`):

### Function Pointer Types
'''
typedef bool (*FBelow)(REAL x, PSeg s1, PSeg s2); 
typedef int4 (*FFindAndRegIPoints)(PSeg s1, PSeg s2, PRegObj reg_obj); 
typedef int4 (*FFindAndRegIPointsInStripe)(REAL b, REAL e, PSeg s1, PSeg s2, PRegObj reg_obj); 
typedef int4 (*FIsIntersectInStripe)(REAL b, REAL e, PSeg s1, PSeg s2); 
typedef void (*FGetPoint)(PSeg s, REAL& x, REAL& y); 
typedef int4 (FUnder)(PSeg s1, PSeg s2); 
typedef int4 (FFindAndRegIPointOnRightOfSWL)(REAL swl_x, PSeg s1, PSeg s2, TPlaneVect p1, TPlaneVect p2); 
typedef REAL (*FYAtX)(PSeg s, REAL X); 
typedef void (FRegIntersection)(PRegObj reg_obj, PSeg s1, PSeg s2, int4 n, TPlaneVect p);
'''

### Detailed SHF Descriptions

| # | Function | Purpose | Parameters | Used By |
|---|----------|---------|------------|---------|
| 1 | `FBelow` | Check if segment **s1** is positioned below **s2** on a vertical line with X-coordinate **x** | `x`: X-coordinate; `s1`, `s2`: segments | Fast, Optimal, Bentley & Ottmann, Merge |
| 2 | `FFindAndRegIPoints` | Find all intersection points between segments **s1** and **s2**, register them | `s1`, `s2`: segments; `reg_obj`: registrator | Trivial, Simple Sweep, all Balaban variants |
| 3 | `FGetPoint` (begin & end) | Get X and Y coordinates of segment **s** endpoints | `s`: segment; `x`, `y`: output coordinates | Split, InsDel, Prepare |
| 4 | `FFindAndRegIPointsInStripe` | Find all intersections of **s1** and **s2** within vertical stripe [**b**, **e**], register them | `b`, `e`: stripe bounds; `s1`, `s2`: segments | Fast/Optimal Split, Merge |
| 5 | `FIsIntersectInStripe` | Check if **s1** and **s2** have an intersection within stripe [**b**, **e**] (no registration) | `b`, `e`: stripe bounds; `s1`, `s2`: segments | Optimal algorithm only |
| 6 | `FYAtX` | Return Y-coordinate of segment **s** at abscissa **X** | `s`: segment; `X`: X-coordinate | Balaban no-IP variant (pairs only) |
| 7 | `FUnder` | Check if **s1** is positioned under the **begin point** of **s2** | `s1`, `s2`: segments | InsDel, Bubbling |
| 8 | `FFindAndRegIPointOnRightOfSWL` | Find intersections of **s1** and **s2** on the **right side** of sweep line at **x**, register them | `swl_x`: sweep line X; `s1`, `s2`: segments; `p1`, `p2`: output points | Bentley & Ottmann only |
| 9 | `FRegIntersection` | Register a found intersection: **n** intersection points **p** for pair (**s1**, **s2**) | `reg_obj`: registrator; `s1`, `s2`: segments; `n`: count; `p`: points | All algorithms |

## Class Structure

The old implementation is centered on the **`CIntersectionFinder<bool is_line_seg>`** template class in `intersection_finder.h` / `intersection_finder.cpp`:
'''
// Template specializations for different segment types 
typedef CIntersectionFinder<true>  CLineFinder;      
// For line segments 
typedef CIntersectionFinder<false> CCommonFinder;    
// For arc segments and general curves
'''

**Template Parameter `is_line_seg`:**
- `true` — optimize for straight line segments (early exit possible in some searches)
- `false` — general case with potential multiple intersections per segment pair

### Setting Segment Functions
'''
void set_segm_fuctions( FBelow _below, FFindAndRegIPoints findAndRegIPoints, FFindAndRegIPointsInStripe findAndRegIPointsInStripe, FIsIntersectInStripe isIntersectInStripe, FGetPoint begPoint, FGetPoint endPoint, FUnder under, FFindAndRegIPointOnRightOfSWL findAndRegIPointOnRightOfSWL, FYAtX yAtX, FRegIntersection regIntersection, PRegObj reg_obj, int4 is_line );
'''

## Algorithms and Their SHF Requirements

The old implementation provides the following algorithms, each using specific SHF combinations:

### Simple Algorithms

| Algorithm | Public Method | SHF Used | Complexity | Note |
|-----------|---------------|----------|-----------|------|
| **Trivial** | `trivial()` | 2, 9 | O(N²) | Checks all segment pairs |
| **Simple Plane Sweep** | `simple_sweep()` | 3, 2, 9 | O((N + K) log N) | Maintains active segment set |

### Balaban Algorithms (Suboptimal & Variants)

| Algorithm | Public Method | SHF Used | Complexity | Note |
|-----------|---------------|----------|-----------|------|
| **Suboptimal (Fast)** | `balaban_fast()` | 1, 2, 3, 4, 9 | O(N log N + K) | Divide-and-conquer with segment bubbling |
| **Suboptimal (Memory-Saving)** | `balaban_memory_save()` | 1, 2, 3, 4, 9 | O(N log N + K) | Avoids `R` array by using ring buffer on `L` |
| **Suboptimal (Parallel)** | `fast_parallel()` | 1, 2, 3, 4, 9 | O(N log N + K) per thread | Multi-threaded, independent stripe processing |
| **Suboptimal (Pairs Only)** | `balaban_no_ip()` | 1, 3, 4, 6, 9 | O(N log N + K) | Line segments only; no intersection points; Y-value caching |
| **Optimal** | `balaban_optimal()` | 1, 2, 3, 4, 5, 9 | O(N log N + K) guaranteed | With staircase inheritance |

### Specialized Algorithms

| Algorithm | Public Method | SHF Used | Complexity | Note |
|-----------|---------------|----------|-----------|------|
| **Bentley & Ottmann** | `bentley_ottmann()` | 1, 3, 8, 9 | O((N + K) log N) | Event-driven sweep with binary tree |

## Key Implementation Characteristics

### Advantages
- **Simple interface**: Single class instantiation with function pointer setup
- **Backward compatibility**: Well-established design pattern
- **Flexible segment types**: New segment types need only SHF implementation
- **No compilation overhead**: Function pointers avoid template bloat
- **Clear separation of concerns**: Algorithm and geometry are loosely coupled

### Disadvantages
- **Limited degenerate case handling**: Modifying algorithm implementation required (not just SHF)
- **Runtime indirection**: Function pointer calls have overhead compared to inlined templates
- **Opaque segments**: Type safety is lost with `void*` pointers
- **Less optimal code generation**: Compiler cannot optimize across function pointer boundaries
- **Difficult to debug**: Function pointer indirection obscures call stacks

## Adapter Pattern: `SegmentFunctions<T>`

The old implementation provides an adapter pattern in `test_coll.cpp` that converts segment types to SHF:
'''
template<class SEGMENT> 
class SegmentFunctions { 
	public: 
		static void register_intersection(PRegObj r, PSeg s1, PSeg s2, int4 nInt, TPlaneVect* points); 
		static int4 __FindAndRegIPoints(PSeg s1, PSeg s2, PRegObj reg_obj); 
		static bool __Below(REAL x, PSeg s1, PSeg s2); // ... other SHF implementations };
'''

This allows using segment types like `TLineSegment1`, `TLineSegment2`, `TArcSegment` with the old implementation by providing wrapper functions.

## Code Pointers

### Core Implementation Files

- **Header**: `intersection_finder.h`
  - Class definition: `CIntersectionFinder<is_line_seg>`
  - Function pointer typedefs: `FBelow`, `FFindAndRegIPoints`, etc.
  - Template specializations: `CLineFinder`, `CCommonFinder`
  - Method declarations for all algorithms

- **Implementation**: `intersection_finder.cpp`
  - Core algorithm implementations: `FindR`, `Split`, `Merge`, `InsDel`, `SearchInStrip`
  - Specialized variants: `optFindR`, `optSplit` (optimal), `no_ipFindR` (pairs only), `msFindR` (memory-save)
  - Bentley & Ottmann: `bentley_ottmann`, `SweepLineInsert`, `SweepLineDelete`, `SweepLineExchange`
  - Helper functions: `prepare_ends`, `AllocMem`, `FreeMem`

- **Test Harness**: `test_coll.cpp`
  - Adapter implementations: `SegmentFunctions<T>` for `TLineSegment1`, `TLineSegment2`, `TArcSegment`
  - Integration glue: `find_intersections` function
  - Collection creation: `create_test_collection`, `delete_test_collection`

### Public Method Signature
'''
// Trivial and simple sweep 
void trivial(uint4 n, PSeg sgm[]); 
void simple_sweep(uint4 n, PSeg Scoll[]);
// Balaban variants 
void balaban_fast(uint4 n, PSeg _Scoll[]); 
void balaban_memory_save(uint4 n, PSeg _Scoll[]); 
void balaban_no_ip(uint4 n, PSeg _Scoll[]); 
void balaban_optimal(uint4 n, PSeg _Scoll[]); 
void fast_parallel(uint4 n, PSeg _Scoll[], int4 n_threads, PRegObj add_reg[]);
// Bentley & Ottmann 
void bentley_ottmann(uint4 n, PSeg _Scoll[]);
'''


## Comparison with New Implementation

| Aspect | Old (Function-Pointer) | New (Template-Based) |
|--------|------------------------|----------------------|
| **Segment abstraction** | `void*` with function pointers | Template interface (`SegmentsColl`) |
| **Performance** | Function pointer indirection overhead | Compile-time linkage (inline, optimized) |
| **Degenerate cases** | Algorithm must be modified | Handled in segment collection interface |
| **Compilation** | Faster compile times | Template instantiation overhead |
| **Type safety** | Lost with `void*` | Compile-time checked templates |
| **Supported segment types** | Any (with SHF adapters) | Any (with template interface) |
| **Code generation** | Indirect function calls | Inlined, optimized code |
| **Encapsulation** | Hidden behind `void*` | Duck-typing via interface |

## Historical Context

The old implementation was the original approach, providing a working baseline for all algorithms. It remains valuable for:
- Understanding algorithm fundamentals without C++ template complexity
- Comparing performance with the newer template-based approach
- Educational purposes and algorithm validation
- Legacy code compatibility
- Verifying correctness against function-pointer implementation

## Degenerate Cases Handling

One of the most significant limitations of the old 
implementation is handling of degenerate cases:

**Examples of degenerate cases:**
- Segments with coinciding endpoints
- Overlapping segments (collinear segments)
- Segments touching at a single point
- Segments with identical coordinates

**Old approach limitation:**
- The algorithm implementation has direct access to coordinates
- To handle degenerate cases, the algorithm logic itself must be modified
- This requires changes across multiple functions: `Split`, `Merge`, `FindInt`, etc.
- Changes may affect all segment types, even those not experiencing degeneracies

**New approach advantage:**
- The segment collection interface handles all geometric details
- Degenerate cases are resolved by the `SegmentsColl` implementation
- Algorithm logic remains unchanged
- Different segment types can handle degeneracies differently

## Related Documentation

- [New Implementation](New-implementation) — template-based alternative approach
- [Trivial Algorithm](Trivial-algorithm) — simplest O(N²) algorithm
- [Simple Plane Sweep](Simple-plane-sweep) — classical event-driven approach
- [Suboptimal Algorithm](Suboptimal-algorithm) — core Balaban algorithm
- [Optimal Algorithm](Optimal-algorithm) — improved Balaban variant
- [Bentley & Ottmann](Bentley-&-Ottmann) — alternative sweep-line algorithm
