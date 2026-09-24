# balaban-segments-intersections

Implementations of several segment-intersection algorithms, built around the suboptimal and
optimal algorithms of

> Ivan J. Balaban, *An optimal algorithm for finding segments intersections*,
> Proc. 11th Annual Symposium on Computational Geometry, pp. 211–219,
> June 5–7 1995, Vancouver, British Columbia, Canada.
> [ACM Digital Library](https://dl.acm.org/doi/pdf/10.1145/220279.220302)

The aim of the project is to show how these algorithms behave **in practice**, so most of the
repository is a benchmark harness: several segment representations, several synthetic
distributions, several ways of collecting the results, and a set of competing algorithms to
measure against.

**The repository has two branches that differ substantially — start at [Branches](Branches)
if you are not sure which one you are reading.** Every page below says which branch it describes.

---

## Start here

- [Suboptimal algorithm](Suboptimal-algorithm) — the core of the project. **Read this first.**
- [Usage](Usage) — how to call the library from your own code.
- [SVG output](SVG-output) — drawing the result, cross-checking the algorithms against each other, and replaying the order in which each one finds the intersections.
- [Command line](Command-line) — how to run the benchmark program.
- [Branches](Branches) — what differs between `master` and `degenerate_cases`.

## Algorithms

Pages in this group are written for a reader who knows computational geometry but has not
necessarily read the paper.

| Algorithm | `-a` | Branch |
|---|---|---|
| [Trivial](Trivial-algorithm) | 1 | both |
| [Simple plane sweep](Simple-plane-sweep) | 2 | both |
| [Balaban suboptimal ("fast")](Suboptimal-algorithm) | 4 | both |
| [Balaban optimal](Optimal-algorithm) | 8 | both |
| [Suboptimal, parallel](Suboptimal-parallel) | 16 | both |
| [Bentley & Ottmann](Bentley-Ottmann) | 32 | `master` only |
| [Bounding-rectangle intersection](Rectangles-algorithm) | 32 | `degenerate_cases` only |
| [Intersecting pairs only](Intersecting-pairs-only-algorithm) | 64 | `master` only |
| [Suboptimal, smaller memory](Suboptimal-with-smaller-memory-usage) | 128 | `master` only |

## Implementations

How segments are handed to the algorithms.

- [Old implementation](Old-implementation) — function pointers, `void*` segments. `master` only.
- [New implementation](New-implementation) — templates and duck typing. Both branches.
- [Degenerate cases](Degenerate-cases) — integer geometry, overlap remapping, multi-events. `degenerate_cases` only.
- [Intersection registrars](Intersection-registrars) — how found intersections are reported.
- [Exact integer arithmetic](Exact-integer-arithmetic) — the 128-bit comparison the integer collection rests on. `degenerate_cases` only.

## Internals

Pages in this group assume you have the source open. They document individual procedures and
the contracts between them.

- [Staircase](Staircase) — the structure everything else is built on, and the `Q` array that holds it.
- [Split](Split) — the procedure that finds most of the intersections and burns most of the CPU.
- [Merge](Merge) — its inverse, and the accounting that makes the three searches add up.
- [SearchInStrip](Search-in-strip) — the terminal procedure at the bottom of the recursion.
- [InsDel and bubbling up](InsDel-and-bubbling-up) — advancing the active list across a boundary, and finding the intersections of internal segments.
- [Cut-dispatching functions](Cut-dispatching-functions) — how the stripe subdivision strategy is chosen.
- [SetCurSeg functions](SetCurSeg-functions) — the clipping contract between stripe setup and intersection search.
- [Sentinels and guards](Sentinels-and-guards) — removing a bound check from the innermost loops.

## Test data

All distributions are generated inside an axis-parallel rectangle; the pages use the unit
square `[0,1]×[0,1]` without loss of generality.

| Distribution | `-d` | Parameter |
|---|---|---|
| [Random](Random-distribution) | `r` | none |
| [Long](Long-distribution) | `l` | `-p` |
| [Short](Short-distribution) | `s` | `-p` |
| [Mixed](Mixed-distribution) | `m` | `-p` |
| [Param](Param-distribution) | `p` | `-p` |
| [Circle](Circle-distribution) | `c` | none |

## Benchmarks

- [Fantastic speed for the Random distribution](Fantastic-speed-for-Random-distribution) — why
  the fast algorithm beats a bound that looks like a hard ceiling.

---

## Segment types

| `-s` | Class | Representation | Branch |
|---|---|---|---|
| `L` | `CLine1SegmentCollection` | `origin + shift` (two vectors) | both |
| `l` | `CLine2SegmentCollection` | `y = a·x + b`, `x1 ≤ x ≤ x2` | both |
| `a` | `CArcSegmentCollection` | circular arcs | both |
| `g` | `CGraphSegmentCollection` | edges of a cycle | both |
| `i` | `CIntegerSegmentCollection` | integer coordinates, exact predicates | `degenerate_cases` only |

Straight line segments admit optimizations that curved segments do not: a line segment can
cross a staircase in one direction only, which lets several inner loops stop early. A set
containing even one non-linear segment must therefore be treated as non-linear — the collection
reports this through
`get_coll_flag(_Coll_flags::line_segments)`.
