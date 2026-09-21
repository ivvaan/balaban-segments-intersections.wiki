# Merge

> **Branch:** both branches · differences flagged inline  
> **Level:** internals · [branch differences](Branches)

`Merge` is the inverse of [`Split`](Split) and the last stage of a `FindR` call. It runs at the
**right** boundary of the stripe, gives the [staircase](Staircase) back to the active list, and
collects the one class of intersections that neither `Split` nor the
[bubbling up](InsDel-and-bubbling-up) in `InsDel` could have seen.

It is a short procedure, and almost everything interesting about it is *why* its single `if` is
where it is.

## What it is given, what it produces

`FindRNoChecks` calls it as

```cpp
i_f.Merge(segments, interval_left_index, ladder_start_index, Q_pos);
```

so `LBoundIdx` is the rank of the stripe's left boundary, and `[QB, QE] = [ladder_start_index,
Q_pos]` delimits this call's staircase in `Q` — its stairs are `Q[QB+1 .. QE]`, see
[Staircase](Staircase).

On entry:

- the array currently pointed to by `L` holds the active list as the recursive calls left it —
  ordered by <<sub>r</sub>, the vertical order on the **right** boundary. This is what the paper
  calls `R`, which is why the first thing `Merge` does is rename it: `_R = L`, `_L = R`;
- `Q[QB+1 .. QE]` holds the stairs, also in <<sub>r</sub> order. Nothing had to be done to put
  them in that order: stairs cannot cross inside the stripe, so <<sub>l</sub> and <<sub>r</sub>
  agree on them.

On exit `L` is the union of the two, in <<sub>r</sub> order — which is the <<sub>l</sub> order of
the caller's next stripe — and every intersection inside the stripe involving a stair has been
reported.

## The merge

Two sorted sequences, one output, `segments.RBelow(a, b)` as the comparison; the loser of each
comparison is appended to `_L`. Two tails follow, one for each input. At the end the pointers are
swapped:

```cpp
L = _L; R = _R;
L_size = new_size;
```

That swap is the only reason the `R` array exists at all — it is scratch space for
[`Split`](Split)'s second phase and the destination of this merge. The
[memory-saving variant](Suboptimal-with-smaller-memory-usage) does without it by filling the free
end of `L` instead, which is what all its mirror-image code is for.

## Which intersections belong to `Merge`

The whole intersection-finding part of the procedure sits behind one test:

```cpp
if (SegL[cur_seg] > LBoundIdx)   // [degenerate_cases] segments.GetSegL(cur_seg) > LBoundIdx
```

`SegL[cur_seg] > LBoundIdx` means the segment's left endpoint lies **strictly inside** the stripe:
it was not in `L` when `Split` built the staircase, so `Split` never compared it with the stairs.
Segments with `SegL == LBoundIdx` were already there and are skipped.

That single test is what makes the three searches add up to a partition of the staircase's
intersections:

| The other segment | Where its intersections with the staircase are found |
|---|---|
| in `L` at the left boundary (`SegL ≤ LBoundIdx`) | [`Split`](Split), while the staircase is being built |
| entered inside the stripe **and** ended inside it | `InsDel` → `FindIntI` ([bubbling up](InsDel-and-bubbling-up)) |
| entered inside the stripe and reaches the right boundary | **`Merge`** |
| another stair | nowhere — stairs do not intersect inside the stripe, by construction |

No pair is missed and none is reported twice, and the reason is worth spelling out, because
neither procedure checks up on the other:

- a segment that both begins and ends inside the stripe is *internal* for this staircase, so
  `FindIntI` searched it here — and `InsDel` **deleted** it from `L` at its right endpoint, so it
  is no longer there when `Merge` runs;
- a segment that reaches the right boundary is *not* internal for this staircase, so `FindIntI`
  climbed past it and searched only the ancestors — and this segment is still in `L`, so `Merge`
  picks it up.

## The location comes for free

Every  intersection's search in the Balaban algorithm needs a starting position in the staircase, and each of the
three places gets it differently: [`Split`](Split) knows it because it walks `L` in <<sub>l</sub>
order while building the staircase; `FindIntI` has to pay a binary search; and `Merge` gets it from
the merge itself. When `cur_seg` wins a comparison, `cur_stair` is by definition the first stair
above it at the right boundary, so the search can start immediately:

```cpp
auto c = segments.FindCurSegIntUpWith(cur_stair, top_Q);    // stairs above
constexpr bool non_line_seg = (SegmentsColl::get_coll_flag(_Coll_flags::line_segments)
                               != _Coll_flag_state::state_true);
if (non_line_seg || (c == cur_stair))
  segments.FindCurSegIntDownWith(cur_stair - 1, bot_Q);     // stairs below
```

For a **line segment** only one of the two directions can find anything. The stairs it crosses are
exactly those separating its position at its left endpoint from its position at the right boundary,
and both of those positions are gaps in one totally ordered staircase — so the crossed stairs form
one run entirely above `cur_stair`, or entirely below it. Hence: search up, and if that found
something, the downward search can be skipped. (`FindInt`, used by the other variants, tries
*down* first. For line segments the order does not matter, since at most one direction is
non-empty; for curves both are searched anyway.)

In the tail loop — the staircase exhausted, the remaining segments all leaving above the top stair
— only the downward search is left, anchored at `last_Q = top_Q - 1`.

`bot_Q` and `top_Q` are the [sentinel](Sentinels-and-guards) cells. Note what the bottom one is:
`Q[QB]` is the **top stair of the parent staircase**, so `CSentinel` has to put it back on scope
exit.

## Clipping

`Merge` calls `SetCurSegCutEnd`, the only place that does. It cuts the segment at the **right**
stripe boundary and nothing else: the left end is already inside the stripe and is its own bound
for the search. This is also why `Merge` is allowed to run with the left stripe boundary set
incorrectly — see [SetCurSeg functions](SetCurSeg-functions).

## Variants

### Optimal

`COptimalIntFinder::Merge` differs in two related ways, both consequences of stair inheritance.

**Inherited stairs are not returned to `L`:**

```cpp
else
  if (is_original(father_loc[++cur_stair]))
    _L[new_size++] = Q[cur_stair];
```

An inherited stair is still a stair of the **parent** staircase, which is still alive; putting it
into `L` would duplicate it. So the merged `L` is shorter than `|L| + |D|`, and the stair is
consumed twice — once here, once when the parent's own `Merge` runs.

**An inherited stair is tested but not registered.** The optimal `FindInt` walks the staircase with
two different calls:

```cpp
if (is_original(father_loc[c]))
  { if (!segments.FindCurSegIntDownWith(Q[c])) break; }   // original: find AND report
else
  if (!segments.IsIntersectsCurSegDown(Q[c])) break;      // inherited: only test
```

The walk still has to know whether it crossed an inherited stair, otherwise it would stop too
early — but reporting the pair here would duplicate the report the parent staircase makes for the
same stair. So the inherited stair is tested silently.

The optimal `Merge` also indexes `Q` with integers rather than pointers and uses no sentinels; its
tail loop calls `FindInt(segments, QB, QE, QE)`, i.e. locates the segment above the whole
staircase.

### Memory-saving (`master` only)

`CMemSaveIntFinder::Merge` is two mirror-image bodies selected by the `from_begin` flag: it either
walks `_R` forwards and writes forwards from the start of `L`, or walks backwards and writes
backwards from the end, flipping the flag each time. The two tails are mirrored with it — the
`from_begin` branch ends with an *upward* loop over the stairs where the other ends with a
*downward* one. See
[Suboptimal algorithm with smaller memory usage](Suboptimal-with-smaller-memory-usage).

### Intersecting pairs only (`master` only)

`no_ipMerge` replaces the geometric comparison with a cached one:

```cpp
if (cur_R_pos->y < no_ipQ[cur_stair + 1].y)
```

The y-coordinates at the right boundary were computed once and stored with the segment, so the
merge costs no predicate calls at all. See
[Intersecting pairs only](Intersecting-pairs-only-algorithm).

## Cost

One pass over `|L| + |D|` elements, plus per segment that began inside the stripe: one
`SetCurSegCutEnd`, one comparison to notice the end of the run, and one comparison per reported
intersection. No binary search and no search for a location — which is exactly why the paper puts
this work at the right boundary of the stripe and not somewhere more obvious.

## Where the code is

**[master]**

| Class | Method | File | Notes |
|---|---|---|---|
| `CFastIntFinder` | `Merge()` | `fast_finder.h` | pointer-based, sentinels, up-then-down |
| `COptimalIntFinder` | `Merge()`, `FindInt()` | `optimal_finder.h` | skips inherited stairs; tests them without reporting |
| `CMemSaveIntFinder` | `Merge()` | `mem_save_finder.h` | alternating buffer, no `R` |
| `CIntersectionFinder` | `Merge()`, `msMerge()`, `optMerge()`, `no_ipMerge()` | `intersection_finder.cpp` | [Old implementation](Old-implementation) |
| `CommonImpl` | `FindInt()` | `new_int_finder.h` | the up-and-down walk the non-fast variants use |

**[degenerate_cases]**

| Class | Method | File | Notes |
|---|---|---|---|
| `CFastIntFinder` | `Merge()`, `FindInt()` | `fast_finder.h` | `CommonImpl` no longer exists |
| `COptimalIntFinder` | `Merge()`, `FindInt()` | `optimal_finder.h` | |

Apart from `SegL[s]` becoming `segments.GetSegL(s)` and `int4` becoming `uint4`, the procedure is
the same in both branches. There is no memory-saving variant and no Old implementation in
`degenerate_cases`.

## See also

- [Split](Split) — the procedure this undoes
- [Staircase](Staircase) — why the stairs are already in <<sub>r</sub> order
- [InsDel and bubbling up](InsDel-and-bubbling-up) — the sibling procedure, and the other half of the accounting
- [Suboptimal algorithm](Suboptimal-algorithm) — `FindR` and the differences from the paper
- [SetCurSeg functions](SetCurSeg-functions) — why only the right boundary has to be correct here
- [Sentinels and guards](Sentinels-and-guards)
- [Optimal algorithm](Optimal-algorithm) · [Suboptimal, smaller memory](Suboptimal-with-smaller-memory-usage) · [Intersecting pairs only](Intersecting-pairs-only-algorithm)
