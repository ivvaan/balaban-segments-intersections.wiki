# Command line

> **Branch:** both branches · the flag sets differ  
> **Level:** overview · [branch differences](Branches)

`seg_int` is the benchmark driver. It builds one synthetic segment set and runs every selected
algorithm on it, reporting the intersection count and the best wall-clock time over several
repeats. Running it with no arguments prints the built-in help.

```
seg_int -a14 -sa -dp -n20000 -p5.5
```

## Flags available in both branches

| Flag | Meaning | Default |
|---|---|---|
| `-aA` | bit mask of algorithms to run, see below | `255` **[master]**, `31` **[degenerate_cases]** |
| `-sS` | segment type: `L` `l` `a` `g` (and `i` in `degenerate_cases`) | `a` — arcs, in both branches |
| `-dD` | distribution: `r` `l` `m` `s` `p` `c` | `r` |
| `-nN` | number of segments | `20000` **[master]**, `10000` **[degenerate_cases]** |
| `-pP` | distribution parameter, must be positive | `1.0` |
| `-rR` | registrar and reported statistic: `c` `C` `p` `P` `r` | `c` (just count) |
| `-SR` | random seed; `-S0` uses a non-deterministic generator | `317` |
| `-eE` | report time per intersection in ICT units; `E` is an ICT estimate in nanoseconds. Plain `-e` derives ICT from the trivial algorithm, which must then be selected | off |
| `-fFILE` | write an SVG picture of the segments and intersections into an HTML file, e.g. `-fC:/tmp/res.htm`; **[degenerate_cases]** the page also replays the order in which each algorithm found them — see [SVG output](SVG-output) | off |
| `-m` | print one truncated row per run, for building tables | off |
| `-w` | wait for Enter before exiting | off |

### `-a` — algorithm mask

Sum the values of the algorithms you want.

| Value | `master` | `degenerate_cases` |
|---|---|---|
| 1 | [trivial](Trivial-algorithm) | [trivial](Trivial-algorithm) |
| 2 | [simple sweep](Simple-plane-sweep) | [simple sweep](Simple-plane-sweep) |
| 4 | [Balaban fast](Suboptimal-algorithm) | [Balaban fast](Suboptimal-algorithm) |
| 8 | [Balaban optimal](Optimal-algorithm) | [Balaban optimal](Optimal-algorithm) |
| 16 | [Balaban fast, parallel](Suboptimal-parallel) — 6 threads | [Balaban fast, parallel](Suboptimal-parallel) — `-T` threads |
| 32 | [Bentley & Ottmann](Bentley-Ottmann) | [bounding-rectangle intersection](Rectangles-algorithm) |
| 64 | [intersecting pairs only](Intersecting-pairs-only-algorithm) | — |
| 128 | [memory-saving fast](Suboptimal-with-smaller-memory-usage) | — |

`-a255` **[master]** or `-a63` **[degenerate_cases]** runs everything.

### `-s` — segment type

| Flag | Class | Representation |
|---|---|---|
| `-sL` | `CLine1SegmentCollection` | `r = origin + t·shift`, `0 ≤ t ≤ 1` |
| `-sl` | `CLine2SegmentCollection` | `y = a·x + b`, `x1 ≤ x ≤ x2` |
| `-sa` | `CArcSegmentCollection` | circular arcs |
| `-sg` | `CGraphSegmentCollection` | edges of a cycle through `N` vertices; only valid together with `-dr` |
| `-si[range]` | `CIntegerSegmentCollection` | **[degenerate_cases]** integer coordinates. `-si100` puts coordinates in `[-100, 100]`; plain `-si` uses half of the `int` range |

### `-d` — distribution

| Flag | Distribution |
|---|---|
| `-dr` | [Random](Random-distribution) |
| `-dl` | [Long](Long-distribution) — nearly x-parallel segments |
| `-dm` | [Mixed](Mixed-distribution) — 1/3 long, 2/3 short |
| `-ds` | [Short](Short-distribution) |
| `-dp` | [Param](Param-distribution) — the only distribution where `-p` is not divided by `N` |
| `-dc` | [Circle](Circle-distribution) — every segment meets every other |

### `-r` — registrar and statistic

See [Intersection registrars](Intersection-registrars).

| Flag | Registrar | Reported |
|---|---|---|
| `-rc` | counting only | total count |
| `-rC` | counting only, but the collection is told that points are required, so the full intersection computation runs | total count |
| `-rp` | per-segment counting | total count |
| `-rP` | per-segment counting | maximum intersections on a single segment |
| `-rr` | stores every pair and point | total count |

`-rc` versus `-rC` matters: with `-rc` the line collections skip computing intersection
coordinates and compare cached `Y` values instead (see
[Intersecting pairs only](Intersecting-pairs-only-algorithm)), so the two options measure
different amounts of work.

`-rr` is refused above 20 000 segments (`max_truereg_items`), since `K` can be `O(N²)`.

## Flags only in `master`

| Flag | Meaning | Default |
|---|---|---|
| `-iI` | implementation: `1` [Old](Old-implementation), `2` [New](New-implementation), `3` both | `3` |
| `-c` | print internal counters; only compiled in when `COUNTERS_ON` is defined | off |

## Flags only in `degenerate_cases`

| Flag | Meaning | Default |
|---|---|---|
| `-Tn` | number of threads for `-a16` | `8` |
| `-An` | pin the benchmark thread to logical CPU *n*, 0-based; `-A-1` disables | `-1` |
| `-Pp` | priority preset: `0` unchanged, `1` above normal, `2` high, `3` realtime. Windows only | `0` |
| `-Rn` | minimum number of benchmark repeats in a release build | `3` |

## Other limits

- SVG output (`-f`) is produced only for at most 5 000 segments (`max_SVG_items`), and only the
  first 150 000 intersection points are drawn (`max_SVG_points`), per algorithm. **[master]**
  double-clicking the resulting page zooms it; **[degenerate_cases]** the page is a player with its
  own buttons — see [SVG output](SVG-output) for both.
- In a release build every algorithm is re-run until at least 3 seconds have elapsed **and** at
  least 3 runs have completed; the **minimum** of the observed times is reported. The compiler
  switches the published timings were taken with are listed under
  [Build settings](Usage#build-settings).
- **[master]** `seg_int.cpp` also contains a `-c` flag, for printing operation counters. It sits
  inside `#ifdef COUNTERS_ON`, which is off, so a default build neither parses it nor lists it in
  the help — and the counting statements it would report have been removed from the algorithms.
  See [comparing with the theory](Mixed-distribution#comparing-with-the-theory-instead).

## See also

- [Usage](Usage) — calling the library from your own code
- [Branches](Branches)
- [Fantastic speed for the Random distribution](Fantastic-speed-for-Random-distribution) — worked examples of `-e`
