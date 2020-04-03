The algorithm uses endpoints sorted (alone X) list swept from left to right by vertical line. The line associated set contains segments intersecting the line. Initially the line is on the left of all endpoints and the associated set is empty. Moving the line to the right 
* if the line encounter left (begin) endpoint of a segment s, the segment is added to the set and intersections with all the set segments are searched
* if the line encounter right (end) endpoint of a segment s, the segment is deleted from the set

Assuming N segments the algorithm looks like
```
VLineSegmentSet=0
Ends=GetEndpintsXSortedList()
for i in 0..2N-1
  s0=Segment(Ends[i])
  if Ends[i] is left
    SetCurSegment(s0)
    for s in VLineSegmentSet
      FindIntersectionsWithCurSegegment(s)
    add s0 to VLineSegmentSet
  else
    delete s0 from VLineSegmentSet
```