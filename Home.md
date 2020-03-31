# Welcome to the balaban-segments-intersections wiki!

This project contains implementations of several segments intersection algorithms. The main focus is sub optimal and optimal algorithms from Ivan J. Balaban, An optimal algorithm for finding segments intersections, Proceedings of the eleventh annual symposium on Computational geometry, p.211-219, June 05-07, 1995, Vancouver, British Columbia, Canada. 

There are two implementations [Old](https://github.com/ivvaan/balaban-segments-intersections/wiki/Old-implementation) and [New](https://github.com/ivvaan/balaban-segments-intersections/wiki/New-implementation) one. They differ a way to handle segments i.e. they have different _segments handling functions (**SHF**)_.

The project has following algorithms implemented:
1. Trivial; Old and New implementation
1. Simple plane sweep; Old and New implementation
1. Balaban sub optimal; Old and New implementation
1. Balaban optimal; Old and New implementation
1. Balaban sub optimal parallel; Old and New implementation
1. Bentley & Ottmann sweep line; Old implementation only (no appropriate SHF in New)
1. Special faster version of Balaban sub optimal for line segments (unable to find intersection points, only intersecting pairs); Old implementation only (no appropriate SHF in New)
1. Balaban sub optimal with smaller memory usage; Old and New implementation

Implementation can operate by 3 types of the segments:
1. Line segments represented by endpoints
2. Line segments represented by _a_ and _b_ coefficients for equation _y=ax+b_ and X boundaries _[x1,x2]_
3. Arc segments





