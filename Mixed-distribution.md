# Mixed distribution

> **Branch:** both branches  
> **Level:** overview · [branch differences](Branches)

A mixture of [Long](Long-distribution) — one third of the segments — and
[Short](Short-distribution), the other two thirds.

Construction (`TLineSegment1::InitRandom`, `_Distribution::mixed`): start from a
[Random](Random-distribution) set, then scale every segment's `Y` extent about its centre by a
factor proportional to `P/N`. Segments with `seg_n % 3 != 0` — two thirds of them — additionally
have their `X` extent scaled about the centre, which makes them short in both directions. The
remaining third keep their full `X` extent and so become nearly x-parallel "long" segments.

## Why it exists

This distribution is tailored to show the [optimal algorithm](Optimal-algorithm)'s advantage. The
combination of a few long, nearly parallel segments with a crowd of short ones is what produces
the deep recursion over large [staircases](Staircase) that staircase inheritance is designed for — and it is
the one setting in this project where the optimal variant beats the
[suboptimal](Suboptimal-algorithm) one.

More precisely, this is the distribution on which the suboptimal algorithm's bound
O(N log² N + K) is actually **attained**. Its extra logarithm is the binary search that a newly
inserted segment performs in each ancestor staircase while
[bubbling up](InsDel-and-bubbling-up#where-the-second-logarithm-comes-from); reaching it needs
large staircases high in the recursion, a crowd of short segments to do the bubbling, and few
enough intersections that the suboptimal algorithm's much lower cost per reported intersection
cannot compensate. Long nearly x-parallel segments plus short ones, with a small `-p`, is exactly
that combination. On most distributions bubbling up costs O(N log N) in practice and the optimal
algorithm has nothing to win back.

It is, of course, a highly artificial distribution, and the advantage is not large enough to
recommend the optimal algorithm for practical use. What it demonstrates is proof of concept.

## Where the crossover is

[[/img/fast_vs_optimal.png|alt=Fast (suboptimal) versus optimal on the Mixed distribution]]

Running time divided by `N`, so a horizontal line would mean linear behaviour. The two curves
cross at roughly **N = 1.1·10⁷**: below that the suboptimal variant wins, above it the optimal
one does, and the gap widens from there. Measured with
`-a12 -sl -dm -rC -i2 -p.005 -m -nN` — note `-i2`, a **[master]**-only flag selecting the
[New implementation](New-implementation).

So the optimal algorithm needs **millions** of segments before it comes out ahead. A run you can
try:

```
seg_int -a12 -sL -dm -rc -i2 -n10000000 -p.01
```

Earlier versions of this page put the crossover at a few hundred thousand segments. Improvements
to the fast variant have pushed it out by more than an order of magnitude; the shape of the
comparison is unchanged, only the point where the lines meet.

On this distribution the optimal algorithm also outperforms
[Bentley & Ottmann](Bentley-Ottmann).

## Why neither curve is straight

At these parameters the number of intersections is about **one per hundred segments** and grows
linearly with `N` — the construction makes that plausible, since the long segments keep their full
`X` extent while their `Y` extent is proportional to `P/N`, so the number of long–long crossings
grows like `N·P`. A linear `K` contributes a *constant* to `t/N`, which means an algorithm running
in O(N log N + K) should appear on this plot — `t/N` against a logarithmic `N` axis — as a
**straight line**.

Neither curve is straight, and the discrepancy is not marginal. Between `N = 2·10⁵` and
`N = 10⁸`, `t/N` grows by a factor of roughly **eleven**, while `log N` over the same range grows
by a factor of **1.5**.

The missing factor is memory. With `-sl` a segment is four `double`s, so the segment array alone
runs from about 6 MB at the left edge of the plot to 3.2 GB at the right, and `ENDS`, `SegL` and
`SegR` add some 1.6 GB more. At the left edge the whole working set is of the order of a
last-level cache; at the right edge it is hundreds of times larger, and essentially every touch of
a segment is a cache miss, frequently a TLB miss as well.

Two parts of the run pay for that directly:

- the endpoint sort in `prepare_ends` is **inside** the measured region, and it is an indirect
  sort — `std::sort` over `2N` indices whose comparator reads coordinates out of the segment
  array. That is about as cache-hostile as sorting gets;
- in the sweep itself `L` and `Q` stay small and cache-friendly — they are `VC(S)`-sized — but
  every stair and every active segment is an **index** into the big array, and those reads
  scatter.

So the right way to read the plot is as a **comparison between the two algorithms at each `N`**,
not as a measurement of the complexity term. Both curves carry a memory-hierarchy factor of the
same kind, so the distance between them stays meaningful even though neither curve on its own
follows its asymptotic bound over this range. The crossover is the feature that means something.

### Comparing with the theory instead

To check an implementation against its bound you have to count **operations**, not seconds:
instrument the algorithm, plot the counters, and the memory hierarchy drops out of the picture
entirely. That was done in early versions of this project, and the counts did agree with the
bounds.

What survives of it is a shell, in `master` only:

- `#define COUNTERS_ON` in `intersection_finder.h` — **commented out**;
- the `INC_COUNTER`, `ADD_COUNTER`, `SET_COUNTER`, `SET_COUNTER_IFGT` macros, which expand to
  nothing while it is off;
- `double my_counter[8]` in `CIntersectionFinder`, zeroed at the start of a run and copied out to
  the caller in `find_intersections`, on the line-segment paths only;
- a `-c` flag in `seg_int.cpp` that prints those eight numbers — and which is itself inside
  `#ifdef COUNTERS_ON`, so in a default build it is neither parsed nor listed in the help.

The counting statements themselves are gone from the algorithm bodies: there is not one call site
left. Switching the define back on therefore gives eight zeros until they are written in again.
Reviving it would mean choosing what to count, adding the calls, and — since `my_counter` belongs
to the [Old implementation](Old-implementation) — doing something equivalent for the
[New implementation](New-implementation), which has no counters at all.

## See also

- [Optimal algorithm](Optimal-algorithm) — the algorithm this distribution exists to showcase
- [InsDel and bubbling up](InsDel-and-bubbling-up) — the search whose cost this distribution maximises
- [Long distribution](Long-distribution) · [Short distribution](Short-distribution) — the ingredients
- [Suboptimal algorithm](Suboptimal-algorithm) — the one it has to beat
- [Command line](Command-line)
