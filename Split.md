# Split

> **Branch:** both branches · differences flagged inline  
> **Level:** internals · [branch differences](Branches)

The `Split` function detects the majority of intersections and consumes the largest portion of CPU time. For this reason, in the new implementation for the fast Balaban algorithm, it has been heavily optimized—especially for the case of straight-line segments. This may make the code difficult to perceive and somewhat convoluted.

We begin with the variant described in the paper. **[master]** The `Split` of the memory-saving
variant (`mem_save_finder.h`, see [Suboptimal algorithm with smaller memory usage](Suboptimal-with-smaller-memory-usage))
and the `Split` of the [Old implementation](Old-implementation) (`intersection_finder.cpp`) stay close to it;
the heavily optimized version is `CFastIntFinder::Split4LineSeg`.

[[/img/staircase.png|alt=A staircase in one stripe, and the five kinds of segment Split sorts out]]

*What `Split` does with each segment of `L`, and which procedure is left to report its
intersections with the staircase. See [Staircase](Staircase).*

## Prerequisites

*   **Current Array $L$:** Contains segments intersecting the left side of the current stripe.
*   **Ordering:** This array is ordered by ascent relative to $<_l$ (y-coordinate on the left).
*   **Array $Q$:** Contains the set of already built Staircases and a pointer to the position before the first free element in it (see [Staircase](Staircase)).

## Objectives

I.  **Split $L$ into:**
- A new set of Staircase $D$, placing its steps into $Q$ starting from the free position.
- A new array $L'$ while preserving order (the latter is easy if segments are processed in the order already existing in $L$).

II.  **Find intersections** between $D$ and $L'$.

III.  **Estimate intersections ($K$):** Determine (approximately) the number of intersections $K$ found by the `Split` procedure to decide whether to split the stripe.
- *Note:* This stage is linked only to the decision of splitting the stripe; actual intersection finding occurs precisely and is derived from the algorithm via registration!

## Algorithm Overview (Two-Phase Structure)

For high efficiency, it proved beneficial to partially mix stages I and II. Specifically, `Split` consists of 
two large loops:
- Phase 1: **First Loop:** Performs the splitting and finds all intersections "down the stairs".
- Phase 2: **Second Loop:** Finds intersections "up the stairs".

[[/img/split-phases.png|alt=The two loops of Split: down the stairs while D grows, then up the stairs]]

*`Split` walks `L` upwards, in the vertical order at the left boundary, so when a segment is
processed the staircase holds exactly the segments below it that already qualified — and the only
way to meet them is to dip down through them. Stairs added later lie above the segment and are
invisible to the first loop, which is why the second one exists.*

Before starting the loops, we set $K=0$.

### Phase 1, First Loop: Down the Stairs

The first loop moves through the ordered array $L$, maintaining a partially built Staircase $D$ 
(the part lying below the current segment relative to $<_l$) and a partially created $L'$ which is 
written over $L$ (since $|L'| \le |L|$, writing in place does not corrupt the current segment).

For each processed segment of array $L$ (let's call it `cur_seg`), the following manipulations are performed:

1.  **Set Current:** The segment is set as current for the `SegmentsColl` collection.
2.  **Find "Down" Intersections:** Intersections of `cur_seg` with the constructed part of Staircase $D$ are found. This uses either:
    *   `SegmentsColl.FindCurSegIntDownWith(step)` (or `IntersectionsInCurStripe(step, cur_seg)` in the old implementation), 
which finds intersections with a specific `step` and is called in a loop until steps run out or a step is found 
that the current segment does not intersect.
    *   `SegmentsColl.FindCurSegIntDownWith(*first, *last)`, which takes a range from the first to the 
last step of the built part of $D$. `SegmentsColl` handles the loop over steps, allowing for better 
optimization based on the internal representation knowledge.
3.  **Update Counter:** In any case, we identify the first step of $D$ that `cur_seg` *does not* intersect. By subtracting its index from the index of the topmost step, we get the number of found intersections $k$ and add it to $K$.
4.  **Process Intersecting Segments ($k \neq 0$):**
    *   The `cur_seg` is placed into $L'$.
    *   **Non-Straight Segments:** Must be processed in the second large loop to find intersections 
with the currently unbuilt part of Staircase $D$. To do this, record the current size of $D$ into a _position array_. This size represents the step number (minus one) from which the search "upwards" must start in the second loop. The position array is stored in the "tail" of $Q$ to save memory (though a separate array could simplify the algorithm). Depending on the implementation, it might also be added to an array of segments requiring further processing ($R$).
    *   **Straight Segments:** Do not require further processing in the second loop as they cannot intersect the not-yet-built part of the stairs. 
	Two solutions exist:
        *   Place segments requiring processing in a separate array (so `cur_seg` is done, no need to place it there).
        *   Mark segments *not* requiring processing. This is done in `mem_save_finder.h` for example, where `INT_MAX` is written to the corresponding `cur_seg` slot in the _position array_.
    *   After processing `cur_seg`, proceed to the next segment (Step 1).

**If $k = 0$ (No intersections down):**

5.  **"Long" Segment:** If `cur_seg` does not contain endpoints within the current stripe, add it as the next step to Staircase $D$ and proceed to the next segment (Step 1).
6.  **"Short" Segment:** If you are reading this line, ~~you are the resistance~~ it means the segment `cur_seg` contains a right endpoint in the current stripe and does not intersect with the current Staircase $D$.
    *   It is placed in $L'$.
    *   Its position is recorded in the _position array_.
    *   Depending on implementation, it is placed in the list of segments requiring processing ($R$).
    *   Proceed to the next segment (Step 1).

### Phase 2, Second Loop: Up the Stairs

After the phase 1, we have a fully built Staircase $D$ and array $L'$, and intersections "down the stairs" ($D$ vs $L'$) are found. Now we need to find intersections "up the stairs".

**Setup:**
1.  We have the _position array_ for $L'$ segments requiring processing. These positions currently point to the step *below* the first step where processing should start. We can shift the $D$ start pointer by one position to fix this with a single operation!
2.  **Handling Processing List:**
    *   In implementations with array $R$ (`CFastIntFinder::Split`, `CIntersectionFinder::Split`), $R$ contains segments from $L'$ requiring processing.
    *   In implementations without $R$ (`CMemSaveIntFinder::Split`, `CIntersectionFinder::msSplit`), all segments in $L'$ are scanned, but those with `INT_MAX` in the position list are skipped.

**Execution:**
The second loop iterates through all segments requiring processing:
1.  Set the segment as current `cur_seg` for `SegmentsColl`.
2.  Retrieve `loc` from the _position array_ —its starting position in $D$ for the upward search.
3.  Call `SegmentsColl.FindCurSegIntUpWith(loc)` loop until steps run out or a non-intersecting step is found. Alternatively, a single call to `SegmentsColl.FindCurSegIntUpWith(*loc, *last)` handles the loop internally.

*Note:* Updating the counter $K$ in the second loop is optional. It slightly affects overall speed but unpredictably (sometimes faster, sometimes slower), leaving the average speed unchanged.

## Stripe Cutting Decision

Finally, we decide whether to cut the current stripe or not by setting the `dont_cut_stripe` flag.

*   **Criterion:** If $K > |L'|$ + `cut_margin`, set `dont_cut_stripe = true`.
*   **Logic:** `cut_margin` is a small number (experimentally, 24 works well). If we don't cut the stripe and run `Split` again, we incur costs proportional to $|L'|$ (due to the first loop over $L'$). The "revenue" is the found intersections. We estimate the revenue using $K$ (found this time). Thus, we avoid cutting if expected revenue covers expected costs with some margin.
*   *Reminder:* $K$ (and $k$) is a fast estimate needed only for this decision; real intersections are found precisely by functions like `FindCurSegInt...`.

## Micro-Optimizations

These optimizations complicate the code in recent versions (`CFastIntFinder`).

### 1. Straight vs. Non-Straight Splitting
The `Split` procedure is divided into two variants: for straight and non-straight segments.
*   **Justification:** For non-straight segments, *all* segments in $L'$ require processing in the second phase because, by curving, they can intersect both the upper and lower parts of the stairs. Therefore, no separate list or marking is needed, simplifying and slightly speeding up the procedure.

### 2. Processing Initial Short Segments (now implemented Straight only)
A phase for processing "short" segments at the beginning of $L$ is introduced.
*   While Staircase $D$ is empty, a short segment doesn't need checking; it just needs to be placed in $L'$. Since $L'$ overwrites $L$, this means simply leaving it in place. If $L$ starts with short segments, they are processed in a very simple loop with just 2-3 operations until the first long segment is met.

### 3. [Sentinels](Sentinels-and-guards)  (Loop Optimization)
Inside the first phase ("down"), there is a sub-loop over the steps of the staircace. In the segment distributions with quadratic intersections, this runs frequently. It checks two exit conditions: lack of intersection and end of stairs.
*   **Optimization:** We can eliminate the "end of stairs" check using **Sentinels** (see [Wikipedia: Sentinel value](https://en.wikipedia.org/wiki/Sentinel_value)).
*   `SegmentsColl` *can* (but is not required to) have a `get_sentinel` method returning indices of bottom and top sentinel segments.
*   If available, `Split` installs bottom and top sentinels for Staircase $D$.
*   `SegmentsColl` functions (`FindCurSegInt...`) can then omit the `last` argument and the "end of stairs" check.
*   **RAII:** Installing the bottom sentinel replaces a step of the previous stairs. The `CSentinel` class (RAII principle) ensures the step is restored upon exiting the loop.
*   Memory allocation accounts for $O(1)$ extra slots for sentinels.

### 4. [Guards](Sentinels-and-guards) (Termination Optimization)
Some segments identified in the "down" loop as needing "up" processing might actually lie entirely above the last step of Staircase $D$.
*   When processing "up", if we encounter such a segment, we should exit the loop immediately (since all remaining ones will be even higher).
*   **Optimization:** We check two values: is the segment above the last step, and are there segments left to process?
*   By applying the same concept, we install a **Guard**.
*   **Guard vs. Sentinel:** A Sentinel is a pseudo-segment from `SegmentsColl`. A **Guard** is simply the index of the top step of Staircase $D$ and is not tied to `SegmentsColl`.
*   We place the Guard at the end of the _position array_. This guarantees loop interruption, allowing us to check only the first condition (segment position relative to the top step).

## Where the code is

**[master]**

| Class | Method | File | Notes |
|---|---|---|---|
| `CFastIntFinder` | `Split()` | `fast_finder.h` | dispatches on `get_coll_flag(_Coll_flags::line_segments)` |
| `CFastIntFinder` | `Split4LineSeg()` | `fast_finder.h` | line segments; leading-short-segment fast path, no second-loop `K` update |
| `CFastIntFinder` | `Split4NonLineSeg()` | `fast_finder.h` | arcs and other curves; every segment of `L'` needs the second loop |
| `CMemSaveIntFinder` | `Split()` | `mem_save_finder.h` | no `R` array; marks "nothing to do" with `INT_MAX` (line segments only) |
| `COptimalIntFinder` | `Split()` | `optimal_finder.h` | staircase inheritance, see [Optimal algorithm](Optimal-algorithm) |
| `CommonImpl` | `FindInt()` | `new_int_finder.h` | down-then-up search around one location in a staircase |
| `CIntersectionFinder` | `Split()`, `msSplit()`, `optSplit()`, `no_ipSplit()` | `intersection_finder.cpp` | [Old implementation](Old-implementation) |

**[degenerate_cases]**

| Class | Method | File | Notes |
|---|---|---|---|
| `CFastIntFinder` | `Split()`, `Split4LineSeg()`, `Split4NonLineSeg()`, `FindInt()` | `fast_finder.h` | `CommonImpl` no longer exists; `FindInt` moved here |
| `COptimalIntFinder` | `Split()` | `optimal_finder.h` | |

There is no memory-saving variant and no Old implementation in `degenerate_cases`.

## Summary

`Split` is where the Balaban algorithm earns its advantage:

- **Two-phase structure** — one pass down the staircase while building it, one pass up once it is complete.
- **Data layout** — the positions needed by the second pass are kept in the unused tail of `Q`, so no extra array is allocated.
- **Micro-optimizations** — [sentinels and guards](Sentinels-and-guards), a fast path for short
  segments at the start of `L`, and separate variants for line and non-line segments.
- **An adaptive decision** — the intersection estimate `K` decides whether the stripe is worth cutting.

These are also why the code is hard to read; the sections above exist to map the code back onto the idea.

## See also

- [Merge](Merge) — the inverse procedure, at the other end of the stripe
- [InsDel and bubbling up](InsDel-and-bubbling-up) — the third place a staircase is searched
- [Staircase](Staircase) — what `Split` produces, and how `Q` is laid out
- [Suboptimal algorithm](Suboptimal-algorithm) — the procedure that calls `Split`
- [SearchInStrip](Search-in-strip) — what happens when the stripe is no longer cut
- [Cut-dispatching functions](Cut-dispatching-functions) — how `dont_cut_stripe` is acted upon
- [Sentinels and guards](Sentinels-and-guards)
- [Optimal algorithm](Optimal-algorithm) — `Split` with staircase inheritance
