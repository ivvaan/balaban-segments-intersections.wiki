_All segments are generated based on some axes parallel rectangle._  
_Without loss of generality in our explanation we use unit square [0,1]x[0,1] instead of the rectangle._

This distribution generates almost X parallel segments. In previous versions the segments were almost whole square long. 
Now Long distribution of N segments constructs base on Random and parameter P.

1. Construct Random distribution of N segments
1. For each of the segments fix central point and scale Y size to the factor P/N

So, (having P fixed) as the N increases segments become more and more close to parallel.

The number of intersections grows proportional to P*N. Each of the segments on average has ~P intersections.

When P is very small and the average intersections per segment is tends to zero the [Bentley & Ottmann](Bentley-&-Ottmann) algorithm can be competitive. 
For larger P the Balaban implementations ([Suboptimal algorithm](Suboptimal-algorithm), [Optimal algorithm](Optimal-algorithm)) 
outperform B&O. 

The [Simple Plane Sweep](Simple-plane-sweep) algorithm performs poorly on this distribution.