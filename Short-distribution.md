# Short distribution

> **Branch:** both branches  
> **Level:** overview · [branch differences](Branches)

_All segments are generated based on some axes parallel rectangle._
_Without loss of generality in our explanation we use unit square [0,1]x[0,1] instead of the rectangle._

## Line segments
Short distribution of N segments constructs base on Random and parameter P.

1. Construct a [Random](Random-distribution) distribution of `N` segments.
2. For each segment, keep its centre fixed and scale its length by a factor proportional to `P/N`.

The number of intersections grows proportional to P<sup>2</sup> and independent of N. 

For small values of P and several dozens intersections Simple plane sweep is the fastest choice and wins up to 40% over Suboptimal and Optimal. As P grows and intersections number counts by thousands Suboptimal and Optimal algorithms (being roughly equal to each other) runs multiple times faster than Simple plane sweep. On small and moderate P values [Bentley & Ottmann algorithm](Bentley-Ottmann) is slightly slower than Suboptimal and Optimal. For millions of intersections Bentley & Ottmann algorithm loose substantially.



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

For arcs the algorithms behave roughly as they do for line segments. The one difference is that
[Bentley & Ottmann](Bentley-Ottmann) wins over a wider range of moderate `P` values.

## See also

- [Random distribution](Random-distribution) — the base this is built on
- [Simple plane sweep](Simple-plane-sweep) — the winner for small `P`
- [Cut-dispatching functions](Cut-dispatching-functions) — `MultipleCutting` exists for this distribution
- [Param distribution](Param-distribution) — the same construction without the `1/N`
