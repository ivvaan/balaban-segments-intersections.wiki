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

````  
     JustCountingRegistrator reg;
     CLine1SegmentCollection<JustCountingRegistrator> collection(..., &reg);
````
Next, you need to initialize appropriate intersection finding object. For example to use Balaban fast algorithm initialization looks this way:

````  
     CFastIntFinder intersection_finder;
````

For CTrivialIntFinder and CSimpleSweepIntFinder intersection finding objects you don't need any preparations by calling find_intersections you done. For CFastIntFinder and others you need to call prepare_ends first.

````  
     intersection_finder.prepare_ends(collection);
     intersection_finder.find_intersections(collection);
````

That's it.

Why is prepare_ends made separate?

Normally you need to write down the intersections found into some data structure (that regisrartor is used for). But you don't know in advance the number of the intersections. So you need dynamically extendable data structure and it can be slow. Another approach is to run intersection finding procedure twice. First run intersection finding procedure just collects data about intersection count, then allocate data structure of exact size you need to fit all the intersections, finally run intersection finding procedure second time to store all the intersections you need. Having prepare_ends separate we may run it (prepare_ends) only once.