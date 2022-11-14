To get segment intersections you need to create a combination of segments' collection and a registrator. For that the purpose you can use ready collections
 
* CArcSegmentCollection
* CLine1SegmentCollection
* CLine2SegmentCollection
* CGraphSegmentCollection

and registrators

* JustCountingRegistrator
* PerSegmCountingRegistrator
* PairAndPointRegistrator

and freely combine them together.

Registrator needs to write back to your strictures information about intersections found.

You can also implement you own registrator and collection classes according to you needs or implement just collection class with build in registration abilities. Finally you get your collection, for example


`    
     JustCountingRegistrator reg;
     CLine1SegmentCollection<Counter> coll(..., &reg);
`
