For line segments with random, uniform end distributions, the following fantastic result was obtained:

Balaban's fast algorithm is up to 7 times faster than the trivial one (on my computer, it runs 7.4 times faster with flags `-a5 -sl -dr -rc -i2 -n70000 -e -w`). 

What makes it so incredible? 

On average one of 4.32 pairs intersects (for the uniform ends' distribution). As a result, **the best ever possible algorithm (namely, the algorithm that somehow checks only intersecting pairs) should be at most 4.32 times faster**. 

The observed ~7× speedup is, of course, due to processor caching and branch‑prediction effects; Balaban's fast algorithm is probably more cache‑friendly and predictable. 
The trivial algorithm is still faster for distributions where each segment intersects every other segment.

To check how efficient algorithms are at finding intersections, run the program with the trivial algorithm (odd `-a` flag, e.g., `-a133`) and the `-e` flag. 
Intersection Check Time (ICT) units are used to show how fast algorithms find one intersection compared to the time consumed by trivial algorithm to check (and find if they are intersecting) the intersection of a couple of the segments. 
If the time to find one intersection is lower than 1 ICT, then we have "fantastic" efficiency.