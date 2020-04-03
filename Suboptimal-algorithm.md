This is the algorithm called Intermediate in the original paper [Ivan J. Balaban, An optimal algorithm for finding segments intersections, Proceedings of the eleventh annual symposium on Computational geometry, p.211-219, June 05-07, 1995, Vancouver, British Columbia, Canada](https://dl.acm.org/doi/pdf/10.1145/220279.220302)

To get idea how it works and some graphical illustration you can follow the link above. 

Here we use the terms from the paper and focus on several important improvements and implementation details. 

The algorithm uses X sorted list of endpoints p[0..2N-1] and called recursive procedure TreeSearch (in the implementation it named FindR). The procedure runs on vertical stripe [l,r] defined by appropriate endpoints p[l] and p[r] and uses three arrays L,Q and R to store segments indexes (we access a segment by its integer index in some array or structure). Let's define a _segment set S vertical cardinality_ as maximal number of the segments crossing some vertical line, and denote as VC(S). **For each of the arrays L,Q and R we allocate VC(S)+1 integers memory** at preliminary steps(function AllocMem()). The value of VC(S)+1 is calculated in function  prepare_ends and named LR_len. 

R is used as intermediate storage on Merge stage and there is a more complicated version of the algorithm (Balaban suboptimal with smaller memory usage) without R. L is used to store sorted (according to <<sub>l</sub> - Y order along the vertical line through p[l]) list of segments crossing the vertical line through p[l]. 