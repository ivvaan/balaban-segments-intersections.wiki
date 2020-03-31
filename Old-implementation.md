Old implementation needs a set of function pointers to be passed to intersections finding class and the segments passed as pointers to void (so their internal structure remains hidden). The segments manipulating (handling) functions are as follows:
1) Check if the segment s1 is below s2 on vertical line having X coordinate equal to x
2) Get coordinates of begin and end endpoints of the segment s. **Begin endpoint is the endpoint with smaller x.**
3) Find and register intersections of two segments 
4) Find and register intersections of two segments in the vertical stripe [a,b]
5) Check if two segments have intersection in the vertical stripe [a,b]
6) Get segment's Y value at abscissa x
7) Find, register and return intersections of two segments on the right of vertical line having X coordinate equal to x
8) Register found intersection

Old implementation implements following algorithms:
1. Trivial; uses segments manipulating functions 3
1. Simple plane sweep; uses segments manipulating functions 2,3
1. Balaban sub optimal; uses segments manipulating functions 1,2,4
1. Balaban optimal; uses segments manipulating functions 1,2,4,5 
1. Balaban sub optimal parallel; uses segments manipulating functions 1,2,4
1. Bentley & Ottmann sweep line; uses segments manipulating functions 1,2,7
1. Special faster version of Balaban sub optimal for line segments (unable to find intersection points, only intersecting pairs); uses segments manipulating functions 2,4,6,8
1. Balaban sub optimal with smaller memory ussage; uses segments manipulating functions 1,2,4

Big disadvantage of this implementation is that intersections finding class has access to segments coordinates and another real values. Thus, to implement degenerate case processing it needs to change the algorithms implementations.