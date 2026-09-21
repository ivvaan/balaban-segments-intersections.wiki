# Current segment setup functions

> **Branch:** both branches · the contract is the same; `degenerate_cases` adds more `SetCurSeg*` variants  
> **Level:** internals · [branch differences](Branches)

**IMPORTANT**
The current contract of the `SegmentsColl` interface assumes that the functions `IsCurSegIntDownWith`, `FindCurSegIntDownWith`, `IsCurSegIntUpWith`, and `FindCurSegIntUpWith` do not rely **directly** on the current stripe boundaries set by `SetCurStripe`.
Specifically, at the moment the `Merge` function is called, it is guaranteed that only the right boundary is set correctly (the left one will likely be set **incorrectly**), while during the execution of `FindIntI`, both boundaries will be **incorrect**.

The current segment setup functions `SetCurSegAndPoint` — named `SetCurSeg4Bubble` in **[degenerate_cases]** — together with `SetCurSegCutEnd` and `SetCurSegCutBE`, serve as intermediaries between the stripe setup function `SetCurStripe(left, right)` and the intersection finding functions `[Is|Find]CurSegInt[Up|Down]With`.
They are responsible for correctly conveying information about which stripe the intersection search should be performed in. The transmission principle is very simple: when the `SetCurSeg...` functions are called, the current segment inside `SegmentsColl` is clipped (cut) to fit the required boundaries. Subsequent intersection searches with the clipped segment (without any further regard for the stripe) guarantee that intersections will be found strictly within the required area.

Let's examine what these functions do in detail:

## `SetCurSegAndPoint` — `SetCurSeg4Bubble` in `degenerate_cases`
This function is called **before** calling `FindIntI`. It signals the segment collection (`SegmentsColl`) that the stage of finding intersections for "internal" segments (those lying entirely inside the stripe) is about to begin. This means that any intersection found is automatically considered an intersection within the target stripe. The segment is used as is.
The stripe set by `SetCurStripe` lies to the left of the current segment and is ignored (the intersection search will be **conducted** in the ancestors of this stripe, higher up the call tree).
The function also sets the current point, which will be used to determine the segment's position in the ancestor [staircases](Staircase). **[degenerate_cases]** the companion that sets only the point, `SetCurPoint`, is called `SetCurPointAtBeg` there — it says which point it takes. In this implementation of the `SegmentsColl` interface, the begin point of the current segment is taken as the current point; however, there are no restrictions against choosing the end point if it is more convenient for some reason. For non-linear segments, any point on the current segment can be chosen as the current point.

## `SetCurSegCutEnd`
This function is called **during** the execution of the `Merge` function. It is important to note that it is called __only__ for "short" segments — segments that start within the stripe and extend beyond its right boundary.
At the moment of the call, it is guaranteed that the right stripe boundary set by `SetCurStripe` is correct. The set left boundary is irrelevant because the left end of the segment lies within the target stripe, and this end point itself defines the boundary for the intersection search.
The function clips the right part of the segment at the right boundary and sets the clipped segment as the current one.

## `SetCurSegCutBE`
This function is called from the `Split` and `SearchInStrip` functions. It is applied to segments crossing the left boundary of the stripe: both for "short" segments and for those spanning the stripe (crossing it completely).
At the moment of the call, it is guaranteed that both stripe boundaries set by `SetCurStripe` are correct.
The function clips the segment to the stripe boundaries and sets the clipped segment as the current one.

## See also

- [Split](Split) — `SetCurSegCutBE`
- [Merge](Merge) — `SetCurSegCutEnd`, and why the left boundary may be wrong there
- [InsDel and bubbling up](InsDel-and-bubbling-up) — `SetCurSegAndPoint` / `SetCurSeg4Bubble`, and why the point is set even at the top level
- [SearchInStrip](Search-in-strip) · [New implementation](New-implementation) — the rest of the collection interface
