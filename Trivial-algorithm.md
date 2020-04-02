Trivial algorithm just checks intersections of all pairs. Assuming N segments it looks like
```
for i in 0..N-1
  SetCurSegment(i)
    for j in i+1..N-1
       FindIntersectionsWithCurSegegment(j)
```
