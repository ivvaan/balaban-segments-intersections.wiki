_All segments are generated based on some axes parallel rectangle._
_Without loss of generality in our explanation we use unit square [0,1]x[0,1] instead of the rectangle._

For this distribution [Balaban suboptimal](Suboptimal-algorithm) and its variants are the fastest algorithms. [The optimal](Optimal-algorithm) like 10-20% worse. All another algorithms runs substantially slower, [Bentley & Ottmann algorithm](Bentley-&-Ottmann) is just disaster.

## Line segments
Random distribution is a set of N line segments with uniformly distributed endpoints. The distribution has no parameters. Expected number of intersections is 25N(N-1)/216 so it grows as O(N[sup]2[/sup]).


## Arcs
Each of N arcs constructed following way:
1. Get two uniformly distributed on the interval [0,1] X-values. They defined left and right bounds of the vertical stripe.
1. Generate the circle center randomly distributed on the square [0,1]x[0,1]. 
1. Calculate max distance (MD) from the circle center to the bounds of the vertical stripe.
1. Generate random value uniformly distributed on [MD,MD+1] as the radius of the circle.
1. Randomly choose upper or lower part of the circle.

Resulting arc is the upper or lower part of the intersection of the circle with the vertical line. We don't care the fact that the arc can be outside the square [0,1]x[0,1].