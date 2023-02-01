This is the algorithm called Intermediate in the original paper [Ivan J. Balaban, An optimal algorithm for finding segments intersections, Proceedings of the eleventh annual symposium on Computational geometry, p.211-219, June 05-07, 1995, Vancouver, British Columbia, Canada](https://dl.acm.org/doi/pdf/10.1145/220279.220302)

To get idea how it works and some graphical illustration you can follow the link above. 

Here we use the terms from the paper and focus on several important improvements and implementation details. 

The algorithm uses X sorted list of endpoints p[0..2N-1] and called recursive procedure TreeSearch (in the implementation it named FindR). The procedure runs on vertical stripe [l,r] defined by appropriate endpoints p[l] and p[r] and uses three arrays L,Q and R to store segments indexes (we access a segment by its integer index in some array or structure). 

Let's define a _segment set S vertical cardinality_ as the maximal number of the segments crossing some vertical line, and denote as VC(S). For each of the arrays L,Q and R we allocate VC(S)+1 integers at preliminary steps(function AllocMem()). The value of VC(S)+1 is calculated in function  prepare_ends and named LR_len. 

R is used as intermediate storage on Merge stage and there is a more complicated version of the algorithm (Balaban suboptimal with smaller memory usage) without R. L is used to store sorted (according to <<sub>l</sub> - Y order along the vertical line through p[l]) list of segments crossing the vertical line through p[l]. Q is storing staircases of all recurent calls of TreeSearch up to current. 

The TreeSearch procedure looks like :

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
                 //using R as destination, and finally, exchange R and L.
```

You can look at the figure 6 in the article to get a picture how the algorithm works. 

If you compare the procedure above and the procedure TreeSearch p.215 in the article, you can find that now steps 5,10 and 11 are omitted. It is because dealing with intersections of internal (see the article for the definition) segments are solved very different more effective way. Now we don't use _I_ (a set of internal segments for the current staircase), instead we use segments "bubbling up" when inserting the segment into L inside InsDel function. 

The key observation is: when the segment _s_ inserted into L inside InsDel function it can be internal only for currents staircase or staircases above it in the procedure call stack. So the structure named ProgramStackRec is used to keep linked list of necessary data for all the procedure calls above current.  The necessary data contain position of Q delimiting current staircase from staircases above and the index of right bound of the current stripe.  So the segment _s_ is "bubbling up" through the procedure call stack using ProgramStackRec list until it encounter the stripe having right bound index bigger than right endpoint of _s_. That means we have found the first staircase for which _s_ is internal and for all staircases above it _s_ is internal too. Then the segment _s_ continues to "bubble up" but in each step we search its intersection with current staircase using the procedure for the internal segment described in the article.

In the old implementation "bubbling up" part is written this way

```
void FindIntI(uint4 r_index, ProgramStackRec * stack_pos, PSeg seg)
{
 //"bubbling up" the segment seg, r_index is the index of its right endpoint
  while (stack_pos->right_bound <= r_index)
    stack_pos = stack_pos->prev;// go from bottom to top and find first staircase
                                //for which seg is internal.
  int4 l, r, m, QB, QE = stack_pos->Q_pos;
  for (stack_pos = stack_pos->prev; stack_pos; stack_pos = stack_pos->prev)
  // for all staircases above find intersections with seg.
  {
    l = QB = stack_pos->Q_pos;
    r = QE + 1;
    // current staircase stairs have indexes greater than l and smaller than r 
    while ((r - l)>1)// binary search
    {
      m=(r+l)/2;
      if (_Under(Scoll[Q[m]], seg))//checks if stair #m is under seg
        l = m;
      else
        r = m;
    }
    // now l is position of the segment seg in the current staircase
    // defined by QB and QE
    FindInt(QB, QE, l, seg);// find intersections of current staircase with seg
                            // using l
    QE = QB; // move staircase bound to parent staircase
  };
}

```

Now let's take a look to the stripe subdivision stage. In the article and in the description above we divide the stripe on two parts and recursively apply the procedure TreeSearch to each one. Yet another approach implemented. The stripe can be divided on two or four parts or not divided at all before the recursive call. 

First consider rationale to not divide the stripe. If on Split stage we have found a lot of intersection it can be wise to not divide the stripe but try to apply Split function again and hopefully we would find a lot of intersections ones again. The intersections found "pays back" the cost of Split (without subdivision) repeating. If we have found a few intersections without subdivision that means the rest intersections is between non spanning (see the article for spanning definition) segments, and we have to divide the strip to find the rest intersections. This approach gives us a huge speedup in the distributions with great number (O(N<sup>2</sup>)) of intersections, for example Random.

The exact definition of "a lot of" intersections can be different. We found that condition Int(D,L)>|L| + C shows wonderful results, where Int(D,L) - the number of intersecting pairs found on Split stage (it is not necessary to count them exactly, for optimal algorithm we count them roughly), C - some constant. Yet another easy calculable and efficient conditions may exists. 

>In [Optimal algorithm](Optimal-algorithm) implementation we should limit a number of times _T_ we apply 
>Split without dividing the stripe (othrwise we can loose O(Nlog(N)+K) estimation). 

Now consider why we want sometimes to divide the strip on more parts (16 parts!!). It can happen in the case oppose to the Random distribution - Short distribution. In the Short distribution the length of the segments decrease proportional to the number of the segments N. So the number of intersections remains roughly the same (and depending on parameter of the distribution) for all N. Let's consider one millions short segments having, say, 50 intersections. What would be the fastest way to find them? The answer is Simple plane sweep algorithm. Indeed, in this situation any vertical line crosses something around one of the segments. So Simple sweep algorithm really easy and efficient way will find all 50 intersections. Indeed, it is more than twice faster than Suboptimal algorithm dividing the stripe on two parts (but if it would be 10000 intersections Suboptimal wins). 

Why does Suboptimal algorithm loose in this situation? Because all intersections finding happens on deepest levels of recursion, and all recursive calls above just constructs empty staircases and found nothing burning out processor time. So in situation like described above we can speedup the algorithm by reducing recursion depth. For that we divide the stripe on four parts. And dividing the stripe on four parts indeed speedup the algorithm up to 50% on some Short distributions.

But division the stripe on four parts for Short distribution contradicts to not dividing the stripe for Random distribution and may slow down it. We were tried to find the stripe subdivision strategy which speedups the algorithm for both Short and Random distributions.

Our final strategy in New implementation as follows:
1. On the stripe cutting stage, we check if L or Q are empty. If they are, we divide the stripe into 16 parts. 
2. On Split stage we check if Int(D,L)> |L| + cut_margin and set flag dont_split_stripe
3. If the flag is true we don't divide the stripe again on the cutting stage, otherwise cut the stripe on two.

For the Short distribution, the initial stripe cutting is another critical point to speed up the algorithm. At the first recursion step, we can cut the stripe into thousands of substripes. The average vertical cardinality is used to calculate the exact substripes number NS using the following formula:

NS=2*|S|/VC(S)

where VC(S) is the average number of the segments crossing some vertical line (actually nearest power of 2 above NS is used). 
 

