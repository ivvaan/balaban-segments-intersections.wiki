# Welcome to the balaban-segments-intersections wiki!

This project contains implementations of several segments intersection algorithms. The main focus is suboptimal and optimal algorithms from Ivan J. Balaban, An optimal algorithm for finding segments intersections, Proceedings of the eleventh annual symposium on Computational geometry, p.211-219, June 05-07, 1995, Vancouver, British Columbia, Canada. 

There are two implementations [Old](https://github.com/ivvaan/balaban-segments-intersections/wiki/Old-implementation) and [New](https://github.com/ivvaan/balaban-segments-intersections/wiki/New-implementation) one. They differ a way to handle segments i.e. they have different _segments handling functions (**SHF**)_.

The project has following algorithms implemented:
1. Trivial; Old and New implementation
1. Simple plane sweep; Old and New implementation
1. [Balaban suboptimal](https://github.com/ivvaan/balaban-segments-intersections/wiki/Suboptimal-algorithm); Old and New implementation
1. [Balaban optimal](https://./Optimal-algorithm); Old and New implementation
1. Balaban suboptimal parallel; Old and New implementation
1. Bentley & Ottmann sweep line; Old implementation only (no appropriate SHF in New)
1. Special faster version of Balaban suboptimal for line segments (unable to find intersection points, only intersecting pairs); Old implementation only (no appropriate SHF in New)
1. Balaban suboptimal with smaller memory usage; Old and New implementation

The implementations can operate by 3 types of the segments:
1. Line segments represented by endpoints
1. Line segments represented by _a_ and _b_ coefficients for equation _y=ax+b_, and X interval _[x1,x2]_
1. Arc segments

There are several types of segments distributions for testing:
1. Random
1. Long
1. Mixed
1. Short
1. Param
1. Circle
1. Сycle

All distributions are applicable to line segments. For arc segments only Random, Short and Param distributions are applicable. Besides Cycle distribution works only in New implementation.





