# Param distribution

> **Branch:** both branches  
> **Level:** overview · [branch differences](Branches)

_All segments are generated based on some axes parallel rectangle._
_Without loss of generality in our explanation we use unit square [0,1]x[0,1] instead of the rectangle._

## Line segments
Param distribution of N segments constructs base on Random and parameter P.

1. Construct a [Random](Random-distribution) distribution of `N` segments.
2. For each segment, keep its centre fixed and scale its length by `P`.

Param is the **only** distribution where `-p` is used as given: every other one divides it by `N`
first (see [Short](Short-distribution)). That is what the name means — the parameter is the
factor, not a numerator.

We don't care the fact that the segments can be inflated outside the square [0,1]x[0,1].


The number of intersections grows proportional to (PN)<sup>2</sup>. 

This distribution was used with large P values (5 and more) to generate tailored for Trivial algorithm situations with high probability of arbitrary pair intersection and intersections number near N(N-1)/2. 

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

- [Random distribution](Random-distribution) — the base this is built on, and `P = 1`
- [Short distribution](Short-distribution) — the same construction with the `1/N`
- [Trivial algorithm](Trivial-algorithm) — what large `P` was built to favour
- [Fantastic speed for the Random distribution](Fantastic-speed-for-Random-distribution) — uses `-dp -p15` for a ~90 % intersection rate
