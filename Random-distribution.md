# Random distribution

> **Branch:** both branches  
> **Level:** overview · [branch differences](Branches)

_All segments are generated based on some axes parallel rectangle._
_Without loss of generality in our explanation we use unit square [0,1]x[0,1] instead of the rectangle._

For this distribution [Balaban suboptimal](Suboptimal-algorithm) and its variants are the fastest algorithms. [The optimal](Optimal-algorithm) like 10-20% worse. All another algorithms runs substantially slower, [Bentley & Ottmann algorithm](Bentley-Ottmann) is just disaster.

## Line segments
A set of `N` line segments whose four endpoint coordinates are drawn independently and uniformly
from `[0,1]`. The distribution takes no parameter.

Two uniformly random segments in the unit square intersect with probability **25/108 ≈ 0.2315**,
so the expected number of intersections is

`E[K] = (25/108) · N(N−1)/2 = 25·N(N−1)/216`

which grows as O(N²). Equivalently, about **one pair in 4.32** intersects — the number the
[ICT analysis](Fantastic-speed-for-Random-distribution) is built on.

A tiny `1e-6` is added to `shift.x` after generation so that no segment comes out exactly
vertical.


## Arcs

Arc sets are **derived from line-segment sets**, not generated independently. For each arc,
`TArcSegment::InitRandom` (`segments.cpp`):

1. generates a random line segment of the *same* distribution, rejecting any with
   `shift.x` below a small threshold — a near-vertical segment would need an enormous radius;
2. takes the perpendicular direction to that segment, `norm = (slope/2, −1/2)`;
3. places the circle centre at the segment's midpoint, offset along `±norm` (the sign is chosen at
   random) by an amount large enough for the circle to span the segment's `X` interval;
4. sets the squared radius to the squared distance from that centre to the segment's begin point,
   so **the arc passes exactly through that point**;
5. keeps the segment's `X` interval as the arc's `[x1, x2]`, and picks the upper or lower half of
   the circle according to which side of the centre the begin point fell on.

In short: each arc is a random line segment of the chosen distribution, bent into a circular arc
over the same `X` interval. Arcs may leave the unit square; that is not corrected for.

## See also

- [Fantastic speed for the Random distribution](Fantastic-speed-for-Random-distribution) — why the fast algorithm does better here than looks possible
- [Long](Long-distribution) · [Short](Short-distribution) · [Mixed](Mixed-distribution) · [Param](Param-distribution) — all built on this one
- [Suboptimal algorithm](Suboptimal-algorithm) — the winner here
