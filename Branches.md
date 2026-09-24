# Branches

> **Level:** overview

The repository has two long-lived branches, and they differ by much more than a few files.
Every wiki page carries a **Branch:** banner saying which of them it describes.

**`master`** is the reference implementation and the benchmark harness. It assumes segments in
general position and does nothing about degenerate input, which is exactly what keeps it fast and
close to the paper. Everything measured on these pages was measured here.

**`degenerate_cases`** runs the same algorithms on input that breaks those assumptions —
collinear segments overlapping along an interval, shared endpoints, several endpoints on one
vertical line, zero-length segments. The algorithms themselves are unchanged; the geometry
underneath them was replaced, by `CIntegerSegmentCollection` working in exact integer arithmetic,
`CRemaper` splitting collinear overlaps before the sweep, and the multi-event path collapsing
endpoints that share an `X`. See [Degenerate cases](Degenerate-cases).

The rest of this page is what that cost, organised by where you are likely to trip over it.

## Algorithms

| `-a` | `master` | `degenerate_cases` |
|---|---|---|
| 1 | [Trivial](Trivial-algorithm) | [Trivial](Trivial-algorithm) |
| 2 | [Simple plane sweep](Simple-plane-sweep) | [Simple plane sweep](Simple-plane-sweep) |
| 4 | [Balaban suboptimal ("fast")](Suboptimal-algorithm) | [Balaban suboptimal ("fast")](Suboptimal-algorithm) |
| 8 | [Balaban optimal](Optimal-algorithm) | [Balaban optimal](Optimal-algorithm) |
| 16 | [Suboptimal, parallel](Suboptimal-parallel) — 6 threads, fixed | [Suboptimal, parallel](Suboptimal-parallel) — 8 threads, `-T` |
| 32 | [Bentley & Ottmann](Bentley-Ottmann) | **different algorithm**: [bounding-rectangle intersection](Rectangles-algorithm) |
| 64 | [Intersecting pairs only](Intersecting-pairs-only-algorithm) | — |
| 128 | [Suboptimal, smaller memory](Suboptimal-with-smaller-memory-usage) | — |

Note the collision at `-a32`: the same flag selects two unrelated algorithms in the two branches.

## Code structure

| | `master` | `degenerate_cases` |
|---|---|---|
| Two implementations (Old / New) | yes — selected with `-i1` / `-i2` / `-i3` | **no**, the [Old implementation](Old-implementation) was removed; only the template-based one remains |
| Old implementation files | `intersection_finder.h`, `intersection_finder.cpp` | — |
| Memory-saving finder | `mem_save_finder.h` | — |
| Algorithm base class | `CommonImpl` in `new_int_finder.h` | none; everything lives in `CFastIntFinder` (`fast_finder.h`) |
| Collection base class | none — each collection is standalone | `CollectionBase<Derived, Registrator>` (CRTP) in `collection_base.h` |
| `SegmentsColl` contract | implicit duck typing | **C++20 concepts**: `SegCollCore`, `TrivialSegColl`, `SweepSegColl`, `BalabanSegCollBase`, `FastSegColl`, `OptimalSegColl`, `ParallelSegColl` in `collection_base.h` |
| Who owns `ENDS`, `SegL`, `SegR` | the finder — `CommonImpl::prepare_ends` | the **collection** — `CollectionBase::Prepare`, returning `PrepareResult` |
| Stripe bounds are | endpoint numbers | **ranks** in the sorted endpoint array (`SetCurStripe(left_rank, right_rank)`) |
| Array element type in `L` / `Q` | `int4` | `uint4` |
| Command-line parsing | inline in `seg_int.cpp` | `Options` struct in `options_base.h` |
| Registrators | 3 classes | + `PairRegistrator`, + `CRegistratorFactory` (cache-line-padded per-thread objects) |
| Exact arithmetic helpers | — | `comp_prod`, `frac64` in `utils.h` / `utils.cpp`, see [Exact integer arithmetic](Exact-integer-arithmetic) |
| SVG page (`-f`) | static picture, template inline in `seg_int.cpp`, double-click zoom | player replaying each algorithm's order, template in `svg_player.html` — see [SVG output](SVG-output) |
| Files unique to the branch | `intersection_finder.{h,cpp}`, `mem_save_finder.h` | `collection_base.h`, `int_lines_coll.h`, `options_base.h`, `rectangles_isect.h`, `remaper.h`, `svg_player.html` |

## Segment types (`-s`)

| | `master` | `degenerate_cases` |
|---|---|---|
| `-sL` `CLine1SegmentCollection` — `origin + shift` | yes | yes |
| `-sl` `CLine2SegmentCollection` — `y = a·x + b` | yes | yes |
| `-sa` `CArcSegmentCollection` | yes | yes |
| `-sg` `CGraphSegmentCollection` | yes (New implementation only) | yes |
| `-si[range]` `CIntegerSegmentCollection` — integer coordinates, exact predicates | — | **yes** |

## Command line

Flags present in both: `-a -s -d -n -p -r -S -f -m -e -w`.

| Flag | `master` | `degenerate_cases` |
|---|---|---|
| `-i1/-i2/-i3` | select Old / New / both implementations | — (no Old implementation) |
| `-si[range]` | — | integer segments, optional coordinate range |
| `-T n` | — | number of threads for `-a16` |
| `-A n` | — | pin the benchmark thread to logical CPU *n* |
| `-P 0..3` | — | process/thread priority preset |
| `-R n` | — | minimum number of benchmark repeats |
| `-a` range | 1…255 | 1…63 |

See [Command line](Command-line) for the full reference.

## See also

- [Home](Home)
- [Old implementation](Old-implementation) — `master` only
- [New implementation](New-implementation)
- [Degenerate cases](Degenerate-cases) — `degenerate_cases` only
