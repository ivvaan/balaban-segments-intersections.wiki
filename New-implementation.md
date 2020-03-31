New implementation uses template base approach to supply segments handling functions (SHF). Thus, the SHF has compile time linkage and duck typing. As a result, they called faster. To use new implementation it needs to implement Segment Collection interface. This interface provide an abstraction of segments array with N segments. So segments are enumerated 0..N-1 and accessed by number. Segment's ends also have enumeration and also accessed by number. You can imagine that segment i has endpoints 2i and 2i+1, although more complex schemes may be used. It is important that from segment number it is possible to get endpoints numbers and from endpoint number it is possible to define is it begin or end endpoint and to define the segment number.  
Other SHF (all values below started from # is integer numbers):
1. Set current vertical stripe by left #p1 and right #p2 endpoints [#p1,#p2]
1. Check if the segment #s1 is below #s2 on vertical line having passing through  left endpoint #p1 of the vertical stripe [#p1,#p2] defined by two endpoints 
1. Check if the segment #s1 is below #s2 on vertical line having passing through  right endpoint #p2 of the vertical stripe [#p1,#p2] defined by two endpoints 
1. Set endpoint #p as current
1. Get sorted (along "X coordinate") array of all endpoints numbers.
1. Find and register intersections of two segments #s1 and #s2 
1. Find and register intersections of two segments #s1 and #s2 if we knew for advance that they lies on some vertical line 
1. Find and register intersections of two segments #s1 and #s2 in the vertical stripe [#p1,#p2] defined by two endpoints
1. Check if two segments #s1 and #s2 have intersection in the vertical stripe [#p1,#p2] defined by two endpoints

New implementation implements following algorithms:
1. Trivial; uses segments handling functions (SHF) 4
1. Simple plane sweep; uses SHF 3,5
1. Balaban sub optimal; uses SHF 1,2,3,6
1. Balaban optimal; uses SHF 1,2,3,6,7 
1. Balaban sub optimal parallel; uses SHF 1,2,3,6
1. Balaban sub optimal with smaller memory usage; uses SHF 1,2,3,6

This algorithm's implementations manipulates only by integer numbers of segments and endpoints so it can successfully process degenerate cases IF SHF CORRECTLY IMPLEMENTS DEGENERATE CASE SITUATIONS.

Once again: we have the algorithm's implementation and SHF implementation and to handle degenerate cases we need to change SHF only i.e. implementation of Segment Collection interface.