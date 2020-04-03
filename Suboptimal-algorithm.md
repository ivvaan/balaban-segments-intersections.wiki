This is the algorithm called Intermediate in the original paper [Ivan J. Balaban, An optimal algorithm for finding segments intersections, Proceedings of the eleventh annual symposium on Computational geometry, p.211-219, June 05-07, 1995, Vancouver, British Columbia, Canada](https://dl.acm.org/doi/pdf/10.1145/220279.220302)

To get idea how it works and some graphical illustration you can follow the link above. 

Here we use the terms from the paper and focus on several important improvements and implementation details. 

The algorithm uses X sorted list of endpoints p[0..2N-1] and called recursive procedure TreeSearch (in the implementation it named FindR). The procedure runs on vertical stripe [l,r] defined by appropriate endpoints p[l] and p[r] and uses three arrays L,Q and R to store segments indexes (we access a segment by its integer index in some array or structure). Let's define a _segment set S vertical cardinality_ as maximal number of the segments crossing some vertical line, and denote as VC(S). **For each of the arrays L,Q and R we allocate VC(S)+1 integers** at preliminary steps(function AllocMem()). The value of VC(S)+1 is calculated in function  prepare_ends and named LR_len. 

R is used as intermediate storage on Merge stage and there is a more complicated version of the algorithm (Balaban suboptimal with smaller memory usage) without R. L is used to store sorted (according to <<sub>l</sub> - Y order along the vertical line through p[l]) list of segments crossing the vertical line through p[l]. Q is storing staircases of all recurent calls of TreeSearch up to current. 

The TreeSearch  procedure looks like:

```
//precondition L is ordered according to <l
TreeSearch(L,Q,l,r) //finds intersections of in a vertical strip [l,r] and gets R set
                    //ordered according to <r stored in L

  // Recursion exit stage
  if r-l==1 SearchInStrip(L,Q,l,r)  //finds intersections in a vertical strip containing no 
         return;                     //endpoints and reorder L according to <r.
  //Split stage

  Split (L,Q,l,r) // splits L into new staircase D (and appends to Q), new L (and writes  
                  //it over L), and finds intersections between D and new L. 

  //Stripe division stage
  m=(l+r)/2
  TreeSearch(L,Q,l,m)
  InsDel(L,Q,m) //for p[m] insert/delete appropriate segment s into/from L and finds 
                // internal intersections of s with staircases in Q above current call.
  TreeSearch(L,Q,m,r)

  //Merge stage
  Merge(L,Q,l,r) //pops staircase D (see Split) from Q finds intersections between non 
                 //spanning segments of L and D; merges D with L (according to <r) 
                 ///using R as destination, and finally, exchange R and L.
```
