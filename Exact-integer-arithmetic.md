# Exact integer arithmetic

> **Branch:** `degenerate_cases` only  
> **Level:** internals · [branch differences](Branches)

## Why it is needed

[Degenerate-case handling](Degenerate-cases) in `CIntegerSegmentCollection` requires **exact**
geometric predicates — no rounding, no floating-point error, so that "equal" really means equal.
All segment coordinates are 32-bit integers (`int4`), and the intermediate results naturally
land in 64 bits.

Most of the predicates stop there. `point_pos` is a single cross product,

```cpp
auto point_pos(TIntegerVect v) const { return (v - org) % shift; }
```

which comfortably fits in 64 bits, and everything built on it — `under`, `upper`, `exact_on`,
`exact_under`, `exact_upper` — inherits that. None of it needs anything wider.

The one operation that does not fit is **comparing two `Y`-at-`X` values**. Each is a fraction
with a 64-bit numerator, so comparing `num₁/denum₁` against `num₂/denum₂` means comparing
`num₁ × denum₂` against `num₂ × denum₁` — a product of two 64-bit quantities, which overflows a
64-bit integer. That single comparison is what the machinery on this page exists for.

The obvious answer would be 128-bit integers (`__int128` on GCC and Clang), but MSVC has no
`__int128`. Instead the project uses the MSVC intrinsic `_mul128` to obtain the full 128-bit
signed product as a (high, low) pair, and compares the pairs lexicographically.

## `comp_prod`

Declared in `utils.h`, implemented in `utils.cpp`:

```cpp
std::strong_ordering comp_prod(int64_t a, int64_t b, int64_t c, int64_t d);
```

It compares the 128-bit products `a×b` and `c×d` **exactly**, returning
`std::strong_ordering::less`, `equal` or `greater`.

```cpp
std::strong_ordering comp_prod(int64_t a, int64_t b, int64_t c, int64_t d) {
  int64_t hi1, hi2;
  uint64_t lo1 = _mul128(a, b, &hi1);   // full 128-bit product -> (hi1, lo1)
  uint64_t lo2 = _mul128(c, d, &hi2);
  return (hi1 != hi2) ? hi1 <=> hi2 : lo1 <=> lo2;
}
```

A 128-bit value is held here as a **signed** high half and an **unsigned** low half. For two such
values: if the high halves differ, compare them as signed; if they are equal, compare the low
halves as unsigned. That is correct whatever the signs of the operands — no reasoning about
magnitudes is needed.

## `frac64`

`utils.h` wraps `comp_prod` in a lightweight type that stores a fraction symbolically and compares
without ever computing it:

```cpp
struct frac64 {           // a proper fraction num/denum, denum > 0
  int64_t num, denum;

  auto operator<=>(const frac64& other) const {
    assert(denum > 0 && other.denum > 0);
    return comp_prod(num, other.denum, other.num, denum);
  };
};
```

Comparing `num₁/denum₁` with `num₂/denum₂` reduces to comparing `num₁ × denum₂` with
`num₂ × denum₁`, both denominators being positive. No division is performed anywhere.

## Where it is used

The only producer is `TIntegerSegment::YAtX_frac` (`segments.h`):

```cpp
auto YAtX_Numerator(int4 X) const {
  return (int8)org.y * (int8)shift.x + ((int8)X - (int8)org.x) * (int8)shift.y;
}

frac64 YAtX_frac(int4 X) const {
  return { YAtX_Numerator(X), shift.x };
}
```

The result is the **exact** `Y` of the segment at abscissa `X`, kept as a fraction.

There are exactly three consumers, all in `int_lines_coll.h`:

| Consumer | What it needs the comparison for |
|---|---|
| `ReorderStep` | detecting runs of segments with the *same* exact `Y` at a boundary — precisely the segments that meet at that `X`. See [Degenerate cases](Degenerate-cases#2-reorderstep) |
| `XBelow`, and `LBelow` / `RBelow` built on it | the vertical order of two segments at a stripe boundary |
| `RStumpIntersect` | comparing the current segment's right stump against a [staircase](Staircase) stair |

Everything else in the collection works in plain 64-bit arithmetic.

## Portability

### Current status: MSVC only

The implementation depends on an MSVC intrinsic:

```cpp
#include <intrin.h>
unsigned __int64 _mul128(__int64 a, __int64 b, __int64* hi);
```

It computes the full signed 128-bit product of two 64-bit integers, returning the low half and
storing the high half through the pointer. On x86-64 it compiles to a single `imul`.

Note that `<intrin.h>` is included unconditionally from both `utils.h` and `utils.cpp`, so a
non-MSVC build fails at the include, not just at the call.

### GCC and Clang

Both support `__int128` natively, so a portable `comp_prod` is straightforward:

```cpp
std::strong_ordering comp_prod(int64_t a, int64_t b, int64_t c, int64_t d) {
  __int128 p1 = (__int128)a * b;
  __int128 p2 = (__int128)c * d;
  return (p1 < p2) ? std::strong_ordering::less
       : (p1 > p2) ? std::strong_ordering::greater
                   : std::strong_ordering::equal;
}
```

The `<intrin.h>` include would need to be guarded or replaced alongside it.

### ARM

MSVC for ARM64 offers `__mulh`, the signed high multiply, instead of `_mul128`. On ARM with GCC
or Clang, `__int128` is available. If ARM plus MSVC ever has to be supported, the `#if` approach
above is the way.

## Overflow budget

`TIntegerVect` coordinates are `int4`. The cross product `v1 % v2 = v1.x·v2.y − v2.x·v1.y` fits in
64 bits, and coordinate differences fit in 32. The one place where overflow would bite is
`comp_prod`, whose inputs are already 64-bit; with `_mul128` or `__int128` the 128-bit product
cannot overflow.

`full_int_range` in `utils.h` is `INT_MAX/2 − 16`. The halving is what keeps the sum of two
coordinates inside 32 bits, and the cross products inside 64.

This is also the ceiling that makes the integer route impractical for non-linear objects:
predicates on arcs would need considerably more than 128 bits. See
[Rectangles algorithm](Rectangles-algorithm), which reaches degeneracy robustness a different way
and therefore works with floating-point representations too.

## See also

- [Degenerate cases](Degenerate-cases) — what exact arithmetic makes possible
- [New implementation](New-implementation) — the collection interface
- [Rectangles algorithm](Rectangles-algorithm) — robustness without integer geometry
- [Intersection registrars](Intersection-registrars) — why the integer collection registers pairs only
- [Branches](Branches)
