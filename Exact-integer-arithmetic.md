# Exact Integer Arithmetic

## Motivation

The [degenerate case handling](Degenerate-cases) in `CIntegerSegmentCollection` requires
**exact** geometric predicates — no rounding, no floating-point error.
All segment coordinates are 32-bit integers (`int4`), and intermediate computations
(cross products, Y-at-X values) naturally produce 64-bit results.
However, **comparing** two such products — e.g., deciding whether
`a*b < c*d` for 64-bit `a, b, c, d` — overflows a 64-bit integer.

A naïve solution would be to use 128-bit integers (`__int128` on GCC/Clang),
but MSVC does not support `__int128`.
Instead, this project uses the MSVC intrinsic `_mul128` to compute
the full 128-bit signed product as a (high, low) pair, and compares
the pairs lexicographically.

## Core function: `comp_prod`

Declared in `utils.h`, implemented in `utils.cpp`:

```
std::strong_ordering comp_prod(int64_t a, int64_t b, int64_t c, int64_t d);
```

Compares the 128-bit products `a×b` and `c×d` **exactly**, returning
`std::strong_ordering::less`, `equal`, or `greater`.

### Implementation
```
std::strong_ordering comp_prod(int64_t a, int64_t b, int64_t c, int64_t d) 
{ 
	int64_t hi1, hi2; 
	uint64_t lo1 = _mul128(a, b, &hi1); // full 128-bit product → (hi1, lo1) 
	uint64_t lo2 = _mul128(c, d, &hi2); // full 128-bit product → (hi2, lo2) 
	return (hi1 != hi2) ? hi1 <=> hi2 : lo1 <=> lo2; 
}

```

The comparison logic:
1. If the high 64-bit halves differ, compare them as **signed** (they carry the sign).
2. Otherwise compare the low 64-bit halves as **unsigned** (they are the magnitude part of a two's-complement 128-bit number with the same sign).

## Higher-level types

Two lightweight types in `utils.h` build on `comp_prod` to provide
"lazy" exact arithmetic — values are stored symbolically and compared
without ever computing the actual result:

### `prod64` — lazy product
```
struct prod64 { 
	int64_t a, b;  // represents the value a*b
	auto operator<=>(const prod64& other) const 
	{
		return comp_prod(a, b, other.a, other.b); 
	}; 
};
```
Used when you need to compare two products without materializing them.

### `frac64` — exact fraction
```
struct frac64 {
	int64_t num, denum;  // represents num/denum, denum > 0
	auto operator<=>(const frac64& other) const 
	{ 
		assert((denum > 0) == (other.denum > 0)); 
		return comp_prod(num, other.denum, other.num, denum); 
	}; 
};
```

Comparison of `num₁/denum₁` vs `num₂/denum₂` is equivalent to comparing
`num₁ × denum₂` vs `num₂ × denum₁` (since both denominators are positive).
No division is performed.

### `div64` — safe fraction construction
```
inline frac64 div64(int64_t n, int64_t d) 
{ 
	if (d < 0) 
		return { -n, -d }; 
	return { n, d }; 
}
```

Normalizes the sign so that `denum > 0`, which is a precondition of `frac64::operator<=>`.

## Where it is used

The primary consumer is `TIntegerSegment::YAtX_frac` (`segments.h`):
```
frac64 YAtX_frac(int4 X) const 
{ 
	return { YAtX_Numerator(X), shift.x }; 
}
```

where `YAtX_Numerator` returns `org.y * shift.x + (X - org.x) * shift.y`
as a 64-bit integer. The result is the **exact** Y-coordinate of the segment
at abscissa `X`, represented as a fraction.

This is used throughout `CIntegerSegmentCollection` for:

- **Vertical ordering** (`XBelow`, `LBelow`, `RBelow`) — comparing Y-coordinates
  of two segments at a stripe boundary without any floating-point computation.
- **Reorder detection** (`ReorderStep`) — detecting groups of segments that share
  the same exact Y at a boundary (these are exactly the segments that intersect at
  that X-coordinate).
- **Endpoint sorting** in `PrepareEndpointsSortedList` — angular tie-breaking when
  multiple endpoints share the same integer coordinates.

## Portability

### Current status: Windows / MSVC only

The implementation relies on the MSVC compiler intrinsic:
```
#include <intrin.h> unsigned __int64 _mul128(__int64 a, __int64 b, __int64* hi);
```

This intrinsic computes the full signed 128-bit product of two 64-bit integers,
returning the low 64 bits and storing the high 64 bits via the output pointer.
It compiles to a single `imul` instruction on x86-64.

### GCC / Clang

GCC and Clang support `__int128` natively, so a portable `comp_prod` could be:

```
std::strong_ordering comp_prod(int64_t a, int64_t b, int64_t c, int64_t d) 
{ 
	__int128 p1 = (__int128)a * b; 
	__int128 p2 = (__int128)c * d; 
	return (p1 < p2) ? std::strong_ordering::less : (p1 > p2) ? std::strong_ordering::greater :std::strong_ordering::equal; 
}
```

The `<intrin.h>` header is also MSVC-specific. On GCC/Clang the include would
need to be guarded or replaced. 


### Note on ARM

MSVC for ARM64 provides `__mulh` (signed high multiply) instead of `_mul128`.
On ARM with GCC/Clang, `__int128` is available. If ARM/MSVC support is ever
needed, the portable `#if` approach above is the recommended path.

## Overflow budget

`TIntegerVect` coordinates are `int4` (32-bit signed). The cross product
`v1 % v2 = v1.x*v2.y - v2.x*v1.y` fits in 64 bits. Differences of
coordinates also fit in 32 bits (with the `full_int_range` constraint).

The critical overflow point is `comp_prod`: its inputs are 64-bit values
(e.g., `YAtX_Numerator` results), and the products are 128-bit. With
`_mul128` / `__int128`, no overflow occurs.

The `full_int_range` constant (`utils.h`) is set to `INT_MAX/2 - 16`,
ensuring that sums of two coordinates stay within 32-bit range and that
cross products stay within 64-bit range.

## Related pages

- [Degenerate cases](Degenerate-cases) — how exact arithmetic enables degenerate case handling
- [New Implementation](New-implementation) — `CIntegerSegmentCollection` documentation
- [Intersection registrars](Intersection-registrars) — registration system used with integer segments
