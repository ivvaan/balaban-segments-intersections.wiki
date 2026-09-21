# Usage

> **Branch:** both branches · differences flagged inline  
> **Level:** overview · [branch differences](Branches)

To find intersections you combine three things: a **segment collection**, a **registrar**, and an
**intersection finder**. The first two are chosen at compile time and can be mixed freely.

## 1. Pick a registrar

| Class | Alias | Reports |
|---|---|---|
| `JustCountingRegistrator` | `SimpleCounter` | a count |
| `JustCountingRegistrator` with `_RegistrationType::point` | `SimpleCounter2` | a count, but forces full intersection computation |
| `PerSegmCountingRegistrator` | `PerSegmCounter` | a count per segment |
| `PairAndPointRegistrator` | `TrueRegistrator` | every pair and every point |
| `PairRegistrator` **[degenerate_cases]** | — | every pair |

The aliases exist because the classes are templates. **[master]** they are templated on the point
type, so the spelling is `JustCountingRegistrator<TPlaneVect>`; **[degenerate_cases]** only
`PairAndPointRegistrator` still takes that parameter. Use the aliases and the difference stops
mattering. See [Intersection registrars](Intersection-registrars).

## 2. Pick a collection

| Class | Header | Segments as |
|---|---|---|
| `CLine1SegmentCollection` | `lines1_collection.h` | `origin + t·shift` |
| `CLine2SegmentCollection` | `lines2_collection.h` | `y = a·x + b`, `x1 ≤ x ≤ x2` |
| `CArcSegmentCollection` | `arcs_collection.h` | circular arcs |
| `CGraphSegmentCollection` | `graph_collection.h` | edges of a cycle |
| `CIntegerSegmentCollection` **[degenerate_cases]** | `int_lines_coll.h` | integer coordinates, exact predicates |

```cpp
SimpleCounter reg;
CLine1SegmentCollection<SimpleCounter> collection(n, segment_array, &reg);
```

The collection does not own the segment array — it takes a pointer to your data and reads it in
place.

## 3. Pick a finder and run

```cpp
CFastIntFinder finder;
finder.prepare_ends(collection);
finder.find_intersections(collection);

auto total = reg.get_stat();
```

`CTrivialIntFinder` and `CSimpleSweepIntFinder` need no preparation — call
`find_intersections` directly. Every Balaban-based finder (`CFastIntFinder`,
`COptimalIntFinder`, and **[master]** `CMemSaveIntFinder`) needs `prepare_ends` first.

In parallel:

```cpp
// [master] — you supply n_threads-1 extra registrars
CFastIntFinder finder;
finder.prepare_ends(collection);
finder.find_intersections(collection, n_threads, extra_registrars);
collection.GetRegistrator()->combine_reg_data(n_threads, extra_registrars);

// [degenerate_cases] — the registrar factory owns the clones
CFastIntFinder finder;
finder.prepare_ends(collection, /*is_parallel=*/true);
finder.find_intersections(n_threads, collection);
```

See [Suboptimal, parallel](Suboptimal-parallel).

## Why `prepare_ends` is a separate call

Usually you want to *store* the intersections, and you do not know in advance how many there will
be. A growable container is the obvious answer and a slow one.

The alternative is to run twice: once with a counting registrar to learn `K`, then allocate
exactly `K` records and run again with a storing registrar. That only pays off if the second run
can skip the work the first one already did — and the expensive preparation is sorting the
endpoints and measuring the vertical cardinality, which does not depend on the registrar at all.

Keeping `prepare_ends` separate lets you call it **once** and run `find_intersections` twice.

```cpp
// one registrar type, two modes
struct MyRegistrar {
  static constexpr uint4 reg_type = _RegistrationType::count
                                  + _RegistrationType::segments
                                  + _RegistrationType::point;
  bool storing = false;
  uint8 counter = 0;
  std::vector<Record> out;

  void register_pair_and_point(uint4 s1, uint4 s2, const TPlaneVect& p) {
    if (storing) out.push_back({s1, s2, p});
    else         ++counter;
  }
  void register_pair(uint4 s1, uint4 s2) { ++counter; }
  void Alloc(uint4) {}
  auto get_stat(uint4 = 0) { return counter; }
  void combine_reg_data(uint4, MyRegistrar*[]) {}
  void write_SVG(uint4, chostream*) {}  // only needed for -f, see the SVG output page
};

MyRegistrar reg;
CLine1SegmentCollection<MyRegistrar> collection(n, segment_array, &reg);

CFastIntFinder finder;
finder.prepare_ends(collection);          // sorts endpoints, measures VC — once

finder.find_intersections(collection);    // pass 1: count
reg.out.reserve(reg.counter);             // exact size, no reallocation
reg.storing = true;

finder.find_intersections(collection);    // pass 2: store, no second prepare_ends
```

The registrar type has to be the same in both passes: it is a template argument of the
collection, and `reg_type` is a compile-time constant, so swapping in a different registrar class
means a different collection type. A mode flag inside one registrar is the way to do it.

**[degenerate_cases]** call `collection.ResetRegistration()` between the two runs.

## Rolling your own

Both halves are open. You can write a collection for your own segment representation — implement
the interface in [New implementation](New-implementation), or, in `degenerate_cases`, satisfy the
concepts in `collection_base.h` and let the compiler tell you what is missing. The compiler will
not tell you what `InsDel` has to *do*, though: if your segments can share coordinates, read
[the contract](InsDel-and-bubbling-up#the-contract-for-a-collection-of-your-own) first, because
everything that happens exactly on a stripe boundary is the collection's responsibility there. You can write a
registrar that writes straight into your own data structures. Or you can do both in one class, if
your segments and your output naturally live together.

## Build settings

There is no build system in the repository — no `CMakeLists.txt`, no makefiles. The project is an
ordinary Visual Studio console project, and how to build it on a particular machine is left to
whoever knows how that machine's toolchain is set up.

The measurements quoted around this wiki were taken with an MSVC x64 Release build. A handful of
its switches are worth knowing about — either because they are not the defaults, or because a
hand-rolled build would not get them:

| Switch | What it is |
|---|---|
| `/std:c++20` | required — `degenerate_cases` uses concepts |
| `/O2 /Ob2 /Ot /Oi /Oy` | maximum optimization, tuned for speed rather than size |
| `/GL` with `/LTCG` | whole-program optimization and link-time code generation |
| `/fp:fast /fp:except-` | floating-point arithmetic with no restrictions on reordering, and no FP exceptions |
| `/arch:AVX2` | allow AVX2 instructions |
| `/GS- /sdl-` | buffer security checks and additional security checks off |

The rest of a typical Visual Studio command line — `/EHsc`, `/MT`, `/Gy`, `/Zc:*`, output paths,
`/D NDEBUG`, and the whole linker line apart from `/LTCG` and `/OPT:REF` — is either the default
or specific to one machine, and is not worth copying. `/Zp16` belongs in that group too: **16 bytes
is already the x64 default** for structure member alignment, so setting it explicitly changes
nothing. It is harmless — and, since `/Zp` is a cap rather than a floor, it is the one value that
cannot misalign the `double` members of the segment classes — but it is not a tuning knob.

Two of these are worth a moment's thought before reusing them. `/fp:fast` is safe here because the
geometric predicates are written so that no result depends on a particular rounding of an
intermediate value; a collection of your own may not have that property — `degenerate_cases`
avoids the question entirely with [exact integer arithmetic](Exact-integer-arithmetic). And `/GS-`
turns off a security check, which is a reasonable trade in a benchmark and a decision to make
deliberately in anything else.

## See also

- [New implementation](New-implementation) — the full collection interface
- [Intersection registrars](Intersection-registrars)
- [Command line](Command-line) — the benchmark driver, which is itself an example of all this
- [SVG output](SVG-output) — what `write_SVG` is for
- [Suboptimal algorithm](Suboptimal-algorithm) — what `CFastIntFinder` actually does
