Old implementation needs a set of function pointers to be passed to intersections finding class and the segments passed as pointers to void (so their internal structure remains hidden). The segments manipulating (handling) functions (SHF) are as follows:
1. Check if the segment s1 is below s2 on vertical line having X coordinate equal to x
1. Check if a segment s is below a point p
1. Get coordinates of begin and end endpoints of the segment s. **Begin endpoint is the endpoint with smaller x.**
1. Find and register intersections of two segments 
1. Find and register intersections of two segments in the vertical stripe [a,b]
1. Check if two segments have intersection in the vertical stripe [a,b]
1. Get segment's Y value at abscissa x
1. Find, register and return intersections of two segments on the right of vertical line having X coordinate equal to x
1. Register found intersection

Old implementation implements following algorithms:
1. Trivial; uses segments manipulating functions (SHF) 4
1. Simple plane sweep; uses SHF 3,4
1. Balaban sub optimal; uses SHF 1,2,3,5
1. Balaban optimal; uses SHF 1,2,3,5,6 
1. Balaban sub optimal parallel; uses SHF 1,2,3,5
1. Bentley & Ottmann sweep line; uses SHF 1,3,8
1. Special faster version of Balaban sub optimal for line segments (unable to find intersection points, only intersecting pairs); uses SHF 2,3,5,7,9
1. Balaban sub optimal with smaller memory usage; uses SHF 1,2,3,5

Big disadvantage of this implementation is that intersections finding class has access to segments coordinates and another real values. Thus, to implement degenerate case processing it needs to change the algorithms implementations.