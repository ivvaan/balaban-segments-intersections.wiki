_All segments are generated based on some axes parallel rectangle._
_Without loss of generality in our explanation we use unit square [0,1]x[0,1] instead of the rectangle._

This distribution generates almost X parallel segments. In previous versions the segments was almost whole square long. That was the reason for the name of the distribution. Now Long distribution of N segments constructs base on Random and parameter P.

1. Construct Random distribution of N segments
1. For each of the segments fix central point and scale Y size to the factor P/N

So, (having P fixed) as the N increases segments become more and more close to parallel. 

The number of intersections grows proportional to P*N. Each of the segments in average have proportional to P number of intersections.

When P is small and average intersections number per segment is smaller than one Bentley & Ottmann algorithm is the winner. Suboptimal and optimal algorithms follows up to 30% below. If average intersections number per segment is grater than one Suboptimal and Optimal became winner and easy can be several times (for big values of P) faster than Bentley & Ottmann algorithm.

This distribution was created to be uncomfortable for Simple sweep line algorithm. Indeed, in most other distributions this really simple algorithm shows rather good performance. But Long distribution is a situation where it works really badly.  