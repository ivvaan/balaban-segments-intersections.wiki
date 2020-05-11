_All segments are generated based on some axes parallel rectangle._
_Without loss of generality in our explanation we use unit square [0,1]x[0,1] instead of the rectangle._

## Line segments
Short distribution of N segments constructs base on Random and parameter P.

1. Construct Random distribution of N segments
1. For each of the segments fix central point and scale length to the factor P/N

The number of intersections grows proportional to P<sup>2</sup> and independent of N. 

For small values of P and several dozens intersections Simple plane sweep is the fastest choice and wins up to 40% over Suboptimal and Optimal. As P grows and intersections number counts by thousands Suboptimal and Optimal algorithms (being roughly equal to each other) runs multiple times faster than Simple plane sweep. On small and moderate P values [Bentley & Ottmann algorithm](Bentley-&-Ottmann) is slightly slower than Suboptimal and Optimal. For millions of intersections Bentley & Ottmann algorithm loose substantially.



## Arcs
Each of N arcs constructed following way:
1. Get two uniformly distributed on the interval [0,1] X-values.  They defined left and right bounds of the vertical stripe. Getting central vertical line fixed, scale width of the stripe to the factor P/N.
1. Generate the circle center randomly distributed on the square [0,1]x[0,1]. 
1. Calculate max distance (MD) from the circle center to the bounds of the vertical stripe.
1. Generate random value uniformly distributed on [MD,MD+P/N] as the radius of the circle.
1. Randomly choose upper or lower part of the circle.

Resulting arc is the upper or lower part of the intersection of the circle with the vertical line. We don't care the fact that the arc can be outside the square [0,1]x[0,1].

For arcs the algorithms show roughly the same behavior as for line segments. The only difference Bentley & Ottmann algorithm wins on moderate P values.