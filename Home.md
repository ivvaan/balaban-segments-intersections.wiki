# Welcome to the balaban-segments-intersections wiki!

This project contains implementations of several segments intersection algorithms. The main focus is suboptimal and optimal algorithms from Ivan J. Balaban, An optimal algorithm for finding segments intersections, Proceedings of the eleventh annual symposium on Computational geometry, p.211-219, June 05-07, 1995, Vancouver, British Columbia, Canada. 

There are two implementations [Old](https://github.com/ivvaan/balaban-segments-intersections/wiki/Old-implementation) and [New](https://github.com/ivvaan/balaban-segments-intersections/wiki/New-implementation) one. They differ a way to handle segments i.e. they have different _segments handling functions (**SHF**)_.

The project has the following algorithms implemented:
1. [Trivial](Trivial-algorithm); Old and New implementation
1. [[Simple plane sweep]]; Old and New implementation
1. [Balaban suboptimal](Suboptimal-algorithm); Old and New implementation
1. [Balaban optimal](Optimal-algorithm); Old and New implementation
1. [Balaban suboptimal parallel](Suboptimal-parallel); Old and New implementation
1. [Bentley & Ottmann sweep line](Bentley-&-Ottmann); Old implementation only (no appropriate SHF in New)
1. [Special faster version of Balaban suboptimal for line segments](Intersecting-pairs-only-algorithm) (unable to find intersection points, only intersecting pairs); Old implementation only (no appropriate SHF in New)
1. [Balaban suboptimal with smaller memory usage](Suboptimal-with-smaller-memory-usage); Old and New implementation

The algorithms deal with a line segments' set more effective way than with а nonline segments' set. A mixed set is considered as а nonline segments' set. **If а segments' set contains even one nonline segment, the set must be processed as а nonline segments' set (SegmentsColl::is_line_segments = false).** 

The implementations can operate by 3 types of the segments:
1. Line segments represented by endpoints
1. Line segments represented by _a_ and _b_ coefficients for equation _y=ax+b_, and X interval _[x1,x2]_
1. Arc segments
1. Graph(Cycle). Segments are edges of the graph. The graph is a cycle.

There are several types of segments distributions for testing:
1. [Random](Random-distribution)
1. [Long](Long-distribution)
1. [Short](Short-distribution)
1. [Mixed](Mixed-distribution)
1. [Param](Param-distribution)
1. [Circle](Circle-distribution)


All the distributions are applicable to line segments. For arc segments only Random, Short and Param distributions are applicable. Besides, Graph(Cycle) distribution works only in New implementation.

Three intersections registration methods are implemented:
1. Trivial counting of all the intersections
1. Per segment intersection counting
1. Pushing indexes of intersecting segments and intersection point into std::vector

In the earlier versions the execution results was only the number of the intersections. Now, if per segment intersection counting used, you can get only one number as a result, and you can choose between total number of the intersections or maximal number of intersections found per segment. Yet, if per segment intersection counting used, inside the program you get a structure containing all N per segment intersections' values. 





