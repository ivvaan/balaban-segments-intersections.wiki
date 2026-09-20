# Long distribution

> **Branch:** both branches  
> **Level:** overview · [branch differences](Branches)

_All segments are generated inside some axis-parallel rectangle._  
_Without loss of generality the explanation below uses the unit square `[0,1]×[0,1]`._

This distribution generates almost x-parallel segments. In earlier versions the segments were
almost as long as the whole square, which is where the name comes from. Now a Long distribution
of `N` segments is built from [Random](Random-distribution) and the parameter `P`:

1. construct a Random distribution of `N` segments;
2. scale the `Y` extent of each segment by a factor proportional to `P/N`.

Unlike the other parameterized distributions, the scaling here is not about the segment's centre:
the begin point stays put and only the `Y` extent shrinks. (The "long" segments inside the
[Mixed](Mixed-distribution) distribution *are* recentred.)

So, with `P` fixed, the segments get closer and closer to parallel as `N` grows.

The number of intersections grows proportionally to `P·N`, which is to say each segment collects
on the order of `P` of them.

## Which algorithm wins

Once `P` is large enough that each segment picks up more than about one intersection, the Balaban
variants — [suboptimal](Suboptimal-algorithm) and [optimal](Optimal-algorithm) — are the winners,
and for large `P` they are several times faster than
[Bentley & Ottmann](Bentley-Ottmann).

The small-`P` end is less clear, and worth stating carefully. When `P` is very small and the
average number of intersections per segment tends to zero, Bentley & Ottmann is competitive; in
the [Old implementation](Old-implementation) it was the outright winner there, with the Balaban
variants trailing by up to 30 %. That figure no longer means what it used to. The
[New implementation](New-implementation) runs the same case more than twice as fast, which would
put Balaban comfortably ahead — but Bentley & Ottmann exists **only** in the Old implementation
and cannot simply be carried over to the new one.

The two can therefore only be measured across different implementations, and any number quoted
for the small-`P` regime says as much about implementation quality as about the algorithms. Treat
it as unsettled.

## Against the simple sweep

This distribution was built to be uncomfortable for the
[simple plane sweep](Simple-plane-sweep). In most other distributions that very simple algorithm
does rather well; here it does badly, because nearly x-parallel segments keep the active set
large for the whole run while intersections number is rather small.

## See also

- [Random distribution](Random-distribution) — the base this is built on
- [Simple plane sweep](Simple-plane-sweep) — what this distribution was designed to defeat
- [Bentley & Ottmann](Bentley-Ottmann) — and why it cannot be compared cleanly
- [Mixed distribution](Mixed-distribution) — this distribution combined with [Short](Short-distribution)
