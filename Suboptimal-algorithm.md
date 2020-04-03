This is the algorithm called Intermediate in the original paper [Ivan J. Balaban, An optimal algorithm for finding segments intersections, Proceedings of the eleventh annual symposium on Computational geometry, p.211-219, June 05-07, 1995, Vancouver, British Columbia, Canada](https://dl.acm.org/doi/pdf/10.1145/220279.220302)

To get idea how it works and some graphical illustration you can follow the link above. 

Here we use the terms from the paper and focus on several important improvements and implementation details. 

The algorithm uses X sorted list of endpoints p[0..2N-1] and called recursive procedure TreeSearch (in the implementation it named FindR). The procedure runs on vertical stripe [l,r] defined by appropriate endpoints p[l] and p[r] and uses three arrays L,Q and R to store segments indexes (we access a segment by its integer index in some array or structure). Let's define a _segment set S vertical cardinality_ as maximal number of the segments crossing some vertical line, and denote as VC(S). **For each of the arrays L,Q and R we allocate VC(S)+1 integers** at preliminary steps(function AllocMem()). The value of VC(S)+1 is calculated in function  prepare_ends and named LR_len. 

R is used as intermediate storage on Merge stage and there is a more complicated version of the algorithm (Balaban suboptimal with smaller memory usage) without R. L is used to store sorted (according to <<sub>l</sub> - Y order along the vertical line through p[l]) list of segments crossing the vertical line through p[l]. Q is storing staircases of all recurent calls of TreeSearch up to current. 

The TreeSearch procedure looks like :

```
//precondition L is ordered according to <l
TreeSearch(L,Q,l,r) //finds intersections of in a vertical strip [l,r] and gets R set
                    //ordered according to <r stored in L

  // Recursion exit stage
1.  if r-l==1 SearchInStrip(L,Q,l,r)  //finds intersections in a vertical strip containing no 
         return;                     //endpoints and reorder L according to <r.

  //Split stage
2.  Split (L,Q,l,r) // splits L into new staircase D (and appends to Q), new L (and writes  
                  //it over L), and finds intersections between D and new L. 

  //Stripe division stage
3.  m=(l+r)/2
4.  TreeSearch(L,Q,l,m)
5.  InsDel(L,Q,m) //for p[m] insert/delete appropriate segment s into/from L and finds 
                // internal intersections of s with staircases in Q above current call.
6.  TreeSearch(L,Q,m,r)

  //Merge stage
7.  Merge(L,Q,l,r) //pops staircase D (see Split) from Q finds intersections between non 
                 //spanning segments of L and D; merges D with L (according to <r) 
                 ///using R as destination, and finally, exchange R and L.
```

You can look at the figure 6 in the article to get a picture how the algorithm works. 

If you compare the procedure above and the procedure TreeSearch p.215 in the article, you can find that now steps 5,10 and 11 are omitted. It is because dealing with intersections of internal (see the article for the definition) segments are solved very different more effective way. In this implementation we don't use set of internal segments for the current staircase _I_, instead we use segments "bubbling" when inserting the segment into L on step 5. 

The key observation is: when the segment _s_ inserted into L on the step 5 it can be internal only for currents staircase or staircases above it in the procedure call stack. So the structure named ProgramStackRec is used to keep linked list of necessary data for all the procedure calls above current.  The necessary data contain position of Q delimiting current staircase from staircases above and right index of current stripe.  So the segment _s_ is "bubbling" through the procedure call stack using ProgramStackRec list until it encounter the stripe having right index bigger than right endpoint of _s_. That means we have found the first staircase for which _s_ is internal and for all staircases above it _s_ is internal too. Then the segment _s_ continues to "bubble" but in each step we search its intersection with current staircase using the procedure for the internal segment described in the article.

In the new implementation "bubbling" part written this way

```
    void FindIntI(SegmentsColl* segments, uint4 r_index, ProgramStackRec* stack_pos)
    {
        while (stack_pos->right_bound <= r_index)
            stack_pos = stack_pos->prev; // go from bottom to top and find first staircase
                                         //for which current segment is internal.
        int4 l, r, m, QB, QE = stack_pos->Q_pos;
        for (stack_pos = stack_pos->prev; stack_pos!=nullptr; stack_pos = stack_pos->prev) {
            // for all staircases above find intersections with current segment.
            l = QB = stack_pos->Q_pos; 
            r = QE + 1;
            // current staircase stairs have indexes between l and r (exclusive)
            while ((r - l) > 1) // binary search finding current segment position
            {
                m = (r + l) >> 1; //        m=(r+l)/2;
                if (segments->UnderCurPoint(Q[m]))
                    l = m;
                else
                    r = m;
            }
            // now l is position of the current segment in the current staircase 
            // defined by QB and QE
            FindInt(segments, QB, QE, l);
            QE = QB; // move staircase bound to parent staircase
        };
    };
};
```