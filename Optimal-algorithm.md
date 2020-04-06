The implementation based on the original paper [Ivan J. Balaban, An optimal algorithm for finding segments intersections, Proceedings of the eleventh annual symposium on Computational geometry, p.211-219, June 05-07, 1995, Vancouver, British Columbia, Canada](https://dl.acm.org/doi/pdf/10.1145/220279.220302)

For optimal algorithm we use all improvements described for [suboptimal](Suboptimal-algorithm): segments "bubbling up" to find internal intersections, the stripe subdivision strategy to speedup implementation. As for the latter, to get O(NLog(N)+K) algorithm we make the maximal number of repetitive recursive call without dividing the stripe limited by constant value of 32. 

In the paper Spliting procedure (for optimal algorithm) unnecessary complicated. Condition 3 p.216 actually redundant. In the implementations we get rid of this condition, besides to speedup the procedure we inherit not each fourth segment of father staircase but one segment per 16 (defined by inherit_each constant).
The optimal Split procedure constructs the current staircase and segments array new L using father staircase F and segments array L. It consists of folowing steps:
1. Initialization
* set first (to be exact first+inherit_offset) F stair as _candidate to inherit_ ; 
* set empty segment as the _last stair_ of constructed staircase D;
* set first segment of L as _current segment_
2. Repeat untill reach F and L ends 
* while _candidate to inherit_ is "left below" _current segment_ add _candidate to inherit_ to D, thus making _candidate to inherit_ _last stair_; move _candidate to inherit_ 16 stairs forward.
* if _current segment_ has an endpoint inside current stripe or intersects _last stair_ or _candidate to inherit_ add it to new L; move _current segment_ to next L segment.
* otherwise add add _current segment_ to D, thus making _current segment_ _last stair_; move _current segment_ to next L segment.

Segment s1 is "left below" s2 if s1 below s2 on the left vertical bound of the current stripe.

Other change to speedup the optimal algorithm is to use the suboptimal procedures if father staircase is "small" i.e. has the number of stairs less than big_staircase_threshold=128.  

To show the sutuations where optimal algorithm can beat suboptimal a special distribution named Mixed was added. Mixed distribution depends on real parameter p and consist of mixture of "long" almost X parallel segments (1/3 of all segments) and "short" segments (2/3 of all segments), so it is a mixture of Long and Short distribution in a ratio of 1 to 2.

"Long" segments are constucted following way:
1. A set of segments with uniformly distributed endpoints is generated (all distribution are or some rectangular area)
2. The heights of the segments are multiplied by p/N, where N is the number of the segments.
   
"Short" segments are constucted following way:
1. A set of segments with uniformly distributed endpoints is generated (all distribution are or some rectangular area)
2. The lengths of the segments are multiplied by p/N, where N is the number of the segments. 

For the Mixed distribution optimal algorithm can be faster when suboptimal for several dosens of thousands segments. It also beat Bentley & Ottmann if p is great enough (more when 0.1).

Yet Mixed distribution is very artificial and it is hardly reasonable to use the optimal algorithm for practical purposes.  