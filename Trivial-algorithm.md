# Trivial algorithm

> **Branch:** both branches  
> **Level:** overview · [branch differences](Branches)

The trivial algorithm checks every pair. For `N` segments:

```cpp
for (uint4 i = 0; i < N; ++i) {
  segments.SetCurSeg(i);
  for (uint4 j = i + 1; j < N; ++j)
    segments.TrivCurSegIntWith(j);
}
```

`N(N−1)/2` intersection tests, **O(N²)** time and **O(1)** extra space, with no preparation step
— `prepare_ends` is not needed.

It exists for three reasons, and all three matter more than they sound:

- **Correctness reference.** Its answer is unarguable, so every other algorithm is checked
  against it.
- **A unit of time.** With `-e` the driver divides its running time by `N(N−1)/2` to get the cost
  of one intersection check — the **ICT** — and reports every other algorithm in those units.
  See [Fantastic speed for the Random distribution](Fantastic-speed-for-Random-distribution).
- **A real competitor in one case.** When every pair intersects, there is nothing to skip and
  nothing to gain from being clever. On the [Circle distribution](Circle-distribution) the
  trivial algorithm is the fastest thing in the benchmark.

Selected with `-a1`. Class: `CTrivialIntFinder` in `new_int_finder.h`;
**[master]** also `CIntersectionFinder::trivial()` in `intersection_finder.cpp`.

## See also

- [Simple plane sweep](Simple-plane-sweep) — the next step up
- [Circle distribution](Circle-distribution) — where this wins
- [Fantastic speed for the Random distribution](Fantastic-speed-for-Random-distribution) — the ICT metric
- [Command line](Command-line)
