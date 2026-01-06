_All segments are generated based on some axes parallel rectangle._  
_Without loss of generality in our explanation we use unit square [0,1]x[0,1] instead of the rectangle._

## Line segments
Short distribution of N segments constructs base on Random and parameter P.

1. Construct Random distribution of N segments
1. For each of the segments fix central point and scale length to the factor P/N

The number of intersections grows proportional to P<sup>2</sup> and is insensitive to N.

For small values of P and several dozens intersections the [Simple Plane Sweep](Simple-plane-sweep) is often the 
fastest and can win up to 40% over Balaban suboptimal and optimal variants. As P grows and intersections count 
rises to thousands the Balaban variants (suboptimal/optimal) become multiple times faster than the simple sweep. 
For small/moderate P values [Bentley & Ottmann](Bentley-&-Ottmann) is slightly slower than Balaban variants; 
for millions of intersections Bentley & Ottmann algorithm loose substantially.

For line segments the terminal procedure is critical — see [SearchInStrip](Search-in-strip) for how 
leaf‑stripe processing is implemented and optimized.

## Arcs
Each of N arcs is constructed as:
1. Get two uniformly distributed X-values in [0,1] to define stripe bounds; scale width by P/N.
1. Generate circle center uniformly in [0,1]x[0,1].
1. Compute MD (max distance) from center to stripe bounds.
1. Draw radius uniformly from [MD, MD + P/N].
1. Choose upper or lower arc.

Arcs behave similarly to lines here; see [SearchInStrip](Search-in-strip) and [Suboptimal algorithm](Suboptimal-algorithm) pages for implementation details.