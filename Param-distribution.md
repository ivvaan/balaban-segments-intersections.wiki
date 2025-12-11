_All segments are generated based on some axes parallel rectangle._
_Without loss of generality in our explanation we use unit square [0,1]x[0,1] instead of the rectangle._

## Line segments
Param distribution of N segments constructs base on Random and parameter P.

1. Construct Random distribution of N segments
1. For each of the segments fix central point and scale length to the factor P

We don't care the fact that the segments can be inflated outside the square [0,1]x[0,1].


The number of intersections grows proportional to (PN)<sup>2</sup>. 

This distribution was used with large P values (5 and more) to generate tailored for Trivial algorithm situations with high probability of arbitrary pair intersection and intersections number near N(N-1)/2. 

## Arcs
Each of N arcs constructed following way:
1. Get two uniformly distributed on the interval [0,1] X-values.  They defined left and right bounds of the vertical stripe. Getting central vertical line fixed, scale width of the stripe to the factor P.
1. Generate the circle center randomly distributed on the square [0,1]x[0,1]. 
1. Calculate max distance (MD) from the circle center to the bounds of the vertical stripe.
1. Generate random value uniformly distributed on [MD,MD+P] as the radius of the circle.
1. Randomly choose upper or lower part of the circle.

Resulting arc is the upper or lower part of the intersection of the circle with the vertical line. We don't care the fact that the arc can be outside the square [0,1]x[0,1].

