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
the deep recursion over large staircases that staircase inheritance is designed for — and it is
the one setting in this project where the optimal variant beats the
[suboptimal](Suboptimal-algorithm) one.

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

## See also

- [Optimal algorithm](Optimal-algorithm) — the algorithm this distribution exists to showcase
- [Long distribution](Long-distribution) · [Short distribution](Short-distribution) — the ingredients
- [Suboptimal algorithm](Suboptimal-algorithm) — the one it has to beat
- [Command line](Command-line)
