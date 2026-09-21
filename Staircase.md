# Staircase

> **Branch:** both branches · differences flagged inline  
> **Level:** internals · [branch differences](Branches)

The staircase is the data structure the whole Balaban construction rests on. [`Split`](Split)
builds it, [`Merge`](Merge) dismantles it, `FindIntI` searches the ones left on the
stack, and the `Q` array exists to hold them. This page collects the properties that the other
pages assume.

The paper's word is **staircase**, and one of its elements is a **stair**; the source code and
the figures call the same thing a *ladder*. The two names mean the same thing here — see
[Terminology](Suboptimal-algorithm#terminology).

## What a staircase is

Fix a vertical stripe `[l, r]`. A staircase `D` of that stripe is a set of segments such that

1. every segment of `D` **spans** the stripe — it crosses both the left and the right boundary,
   so it has no endpoint strictly inside;
2. no two segments of `D` intersect **inside** the stripe.

Those two conditions are what make the structure useful, and everything below follows from them:

- Inside the stripe the stairs are **totally ordered** vertically. Two stairs cannot swap places
  without crossing, and crossing is excluded by (2).
- The order is therefore the **same** on the left boundary and on the right boundary: <<sub>l</sub>
  and <<sub>r</sub> agree on `D`. "Stair number 5" is unambiguous anywhere in the stripe.
- Any other segment of the stripe is separated from the staircase by a single number: the stair
  it lies above. That number is what a binary search produces, and what `FindInt` walks away from.

Both conditions are established by `Split`: a segment goes into `D` only if it reaches the right
boundary (`SegR[cur_seg] >= RBoundIdx`) **and** does not intersect the part of `D` already built.

[[/img/staircase.png|alt=A staircase in one stripe, and the five kinds of segment Split sorts out]]

*Every segment crossing the stripe falls into one of these cases, and the case decides both where
the segment goes and which procedure reports its intersections with the staircase. Only the part
inside the stripe is a stair; a new stair is always added on top of `D`, never between existing
ones, because `Split` walks `L` upwards.*

## Why this is cheap to search

To find every intersection between one segment `s` and a staircase `D`:

1. **Locate** `s` in `D` by binary search — `O(log |D|)`.
2. **Walk outwards** from that location and stop at the first stair `s` misses.

Step 2 is correct because the stairs `s` crosses form one contiguous run of stair numbers: between
two crossed stairs no uncrossed stair can hide, again because stairs do not cross each other
inside the stripe. So the walk costs one comparison per reported intersection plus one to notice
the end. That is the output-sensitive `+K` in the complexity bound.

For **line segments** the walk is even shorter: a straight segment can cross the staircase in one
direction only, so once a crossing has been found below the location there is nothing to look for
above. `CommonImpl::FindInt` (**[degenerate_cases]** `CFastIntFinder::FindInt`) implements exactly
this:

```cpp
auto c = l;
while ((c != qb) && segments.FindCurSegIntDownWith(*c)) // intersections below
  --c;
constexpr bool line_seg = (SegmentsColl::get_coll_flag(_Coll_flags::line_segments)
                           == _Coll_flag_state::state_true);
if (line_seg && (c != l))
  return;                                              // straight segment: done
do { ++l; } while ((l != qe) && segments.FindCurSegIntUpWith(*l)); // intersections above
```

Inside [`Split`](Split) the location is not searched for at all — it is already known, because
`Split` walks `L` in <<sub>l</sub> order and builds `D` as it goes.

## How staircases are stored: the `Q` array

All staircases live in one integer array, `Q`, as contiguous ascending runs of segment indices.
A run is described by a `ProgramStackRec`, one per `FindR` frame, linked into a stack:

```cpp
struct ProgramStackRec
{
  uint4 Q_pos;                      // index of the TOP stair of this staircase
  uint4 right_bound;                // right bound of the stripe this staircase spans
  ProgramStackRec* prev = nullptr;  // the parent staircase
};
```

The records are local variables of the recursive calls, so the list of live staircases *is* the
program stack — hence the name. `Q_pos` stores only the top index, because the bottom one is the
parent's `Q_pos`: the stairs of a staircase occupy

```
( parent->Q_pos , own Q_pos ]
```

`FindR` pushes the record right after `Split` returns:

```cpp
Q_pos = ladder_start_index + i_f.Split(segments, i_f.Q + ladder_start_index, interval_right_index);
ProgramStackRec stack_rec(Q_pos, interval_right_index, stack_pos);
```

so the child sees `Q_pos` as *its* `ladder_start_index`, and the runs stack up without any
bookkeeping beyond one integer per level. The layout during a deep call looks like this:

```
Q:  [ x | stairs of staircase 1 | stairs of 2 | stairs of 3 | free ... | position array ]
      ^                       ^             ^             ^                          ^
 bottom_index          rec1.Q_pos    rec2.Q_pos    rec3.Q_pos                 GetQTail()
```

Two details of that picture are worth naming:

- The cell at `bottom_index` (marked `x`) belongs to no staircase. It is where the **bottom
  sentinel** is written, which is also why installing it overwrites a stair of the *previous*
  staircase for every deeper level and why `CSentinel` has to restore it — see
  [Sentinels and guards](Sentinels-and-guards).
- The **tail** of the same array carries `Split`'s position array, filled backwards from
  `GetQTail()`. `Q` is written from both ends so that no second array is needed; the assertion
  `Q_tail > _Q + L_size` is what guarantees the two ends do not meet.

## Why one `VC(S)`-sized array is enough

`len_of_Q = LR_len = VC(S) + 3` for the fast variant — that is the size of *one* staircase's worth
of segments, yet it holds the whole stack. The reason is that the stairs on the stack are
disjoint and all cross the current vertical line:

- `Split` **removes** the stairs it takes from `L`; they are not written to `L'`, so a segment can
  be a stair of at most one live staircase, and never simultaneously a stair and a member of `L`.
- A stair of an ancestor staircase spans the ancestor's stripe, which contains the current one, so
  it crosses every vertical line inside the current stripe.

Hence at any moment `|L| + Σ|staircases on the stack| ≤ VC(S)`, the largest number of segments
crossing a single vertical line, which is measured while the endpoints are sorted.

The optimal variant needs more, because an inherited stair is stored **twice** — once in the
parent, once in the child:

```cpp
len_of_Q = LR_len + LR_len / (inherit_each - 1) + inherit_each + 2;
```

with `inherit_each = 15`, so the overhead is about 7%. `bottom_index = inherit_each + 1` there
instead of `0`, reserving a prefix so that the `[QB, QB + inherit_each]` search range of the very
first staircase is always inside the array.

## Inherited stairs

The [optimal algorithm](Optimal-algorithm)'s staircases are not built from `L` alone: roughly every
`inherit_each`-th stair of the parent staircase is copied into the child. That keeps the
staircases large as the recursion descends, which is what buys `O(N log N + K)`.

The copies are tracked in `father_loc`, an array parallel to `Q`:

| `father_loc[i]` | meaning |
|---|---|
| `undef_loc` (`0`) | no information — the staircase was built by the suboptimal `Split` |
| positive | stair `i` is **inherited**, and the value is its position in the parent staircase |
| negative | stair `i` is **original** (`inherit_each - cur_father_pos`) |

The positive case is what makes the binary search of `FindIntI` cheap: knowing the approximate
position in the parent, the search range in the parent shrinks from the whole staircase to
`inherit_each` cells. See [Optimal algorithm](Optimal-algorithm).

## Searching the staircases on the stack

A segment is **internal** for a staircase when it lies entirely inside that staircase's stripe,
touching neither boundary. Such a segment is neither a stair nor something `Split` ever compared
with the stairs, so its intersections with them have to be looked for separately. The paper keeps
an explicit set `I` for that; this code instead searches the stack, and that search is
"[bubbling up](InsDel-and-bubbling-up)", implemented in `FindIntI`.

A segment enters `L` inside `InsDel`, at an endpoint rank strictly inside the stripe of every
staircase then on the stack, so its **left** end is inside all of them. Whether it is internal for
a particular one therefore depends on its **right** end alone — and that is exactly what the climb
at the top of `FindIntI` tests:

```cpp
while (stack_pos->right_bound <= r_index)
  stack_pos = stack_pos->prev;
```

`right_bound <= r_index` means the segment reaches that stripe's right boundary, so it is not
internal there. The loop stops at the innermost staircase whose stripe ends *after* the segment
does; for that one, and for every staircase above it — their stripes only get wider — the segment
is internal, and each of them gets a binary search followed by `FindInt`. A segment that reaches
past all of them stops the climb at the top record, whose `prev` is null and whose `right_bound`
covers the whole range, and nothing is searched; that is why that record has to be initialised
the way it is.

The staircase `Split` is about to build, for the right half of the stripe, is a different matter:
the newly inserted segment begins exactly **on** that stripe's left boundary, so it is not internal
there either. It is an ordinary member of `L` and `Split` deals with it in the usual way. Bubbling
up is only ever about staircases already on the stack.

One subtlety when reading the loop: it advances `stack_pos` to `prev` *before* the first
iteration, and the record it holds is the **parent** of the staircase being processed — the parent
supplies the lower bound `Qb`, while `Qe` still describes the child:

```cpp
uint4* Qb, * Ql, * Qe = Q + (stack_pos->Q_pos + 1);
for (stack_pos = stack_pos->prev; stack_pos != nullptr; stack_pos = stack_pos->prev) {
  Qb = Ql = Q + stack_pos->Q_pos;
  ...                        // binary search for Ql, then FindInt(segments, Qb, Qe, Ql)
  Qe = Qb + 1;               // move on to the parent staircase
}
```

The binary search uses `UnderCurPoint`, i.e. it locates the inserted **endpoint**, not the whole
segment — which is legitimate precisely because the stair order is the same everywhere in the
stripe.

## Lifetime

| Stage | What happens to the staircase |
|---|---|
| [`Split`](Split) | builds it on top of `Q`, finds its intersections with the new `L'` |
| `FindR` / `MultipleCutting` | pushes the `ProgramStackRec` and recurses; the staircase stays untouched |
| `InsDel` → `FindIntI` | searches it for segments inserted deeper in the recursion |
| [`SearchInStrip`](Search-in-strip) | at the bottom of the recursion, works above the whole stack |
| [`Merge`](Merge) | merges the stairs back into `L` in <<sub>r</sub> order and finds the remaining intersections with segments that began inside the stripe; afterwards the cells are free again |

`Merge` is what makes `Q` reusable: it walks the stairs and the reordered `L` together, so the
staircase disappears exactly when the call that created it returns.

## Branch differences

- `Q_pos` and `Q` are `int4` in `master` and `uint4` in `degenerate_cases`; `undef_loc` and
  `father_loc` stay signed in both, since `father_loc` needs the sign as a tag.
- In `master` `ProgramStackRec`, `FindInt` and `FindIntI` live in `CommonImpl`
  (`new_int_finder.h`); in `degenerate_cases` `CommonImpl` does not exist and all three are
  members of `CFastIntFinder` (`fast_finder.h`).
- `degenerate_cases` adds `ProgramStackRec::isnot_top()`, which `InsDel` uses to skip bubbling up
  altogether at the top level of the recursion.
- `FindIntI` takes the right-endpoint rank in `master` and the **segment number** in
  `degenerate_cases`, looking the rank up itself (`segments.GetSegR(sn)`) — the multi-event
  machinery hands it whole segments, including vertical ones. See
  [Degenerate cases](Degenerate-cases).
- The [Old implementation](Old-implementation) has its own `ProgramStackRec` in
  `intersection_finder.h` and the `opt*`-prefixed variants of the search functions.

## Where the code is

**[master]**

| Concern | Where |
|---|---|
| `ProgramStackRec` | `new_int_finder.h` |
| `Q` allocation, `bottom_index`, first record | `CFastIntFinder::find_intersections` — `fast_finder.h` |
| Search around a location | `CommonImpl::FindInt` — `new_int_finder.h` |
| Search of the stack | `CommonImpl::FindIntI` — `new_int_finder.h` |
| Position array in the tail of `Q` | `CommonImpl::GetQTail` — `new_int_finder.h` |
| `VC(S)`, `LR_len` | `CommonImpl::prepare_ends` — `new_int_finder.h` |
| Inheritance, `father_loc` | `COptimalIntFinder` — `optimal_finder.h` |
| Old implementation | `CIntersectionFinder` — `intersection_finder.h`, `intersection_finder.cpp` |

**[degenerate_cases]**

| Concern | Where |
|---|---|
| `ProgramStackRec`, `GetQTail`, `FindInt`, `FindIntI`, allocation | `CFastIntFinder` — `fast_finder.h` |
| `VC(S)` measurement | `CollectionBase::Prepare` — `collection_base.h` |
| Inheritance, `father_loc` | `COptimalIntFinder` — `optimal_finder.h` |

## See also

- [Split](Split) — where staircases are built
- [Merge](Merge) — where they are given back to `L`
- [InsDel and bubbling up](InsDel-and-bubbling-up) — `FindIntI`, the search of the stack
- [Suboptimal algorithm](Suboptimal-algorithm) — the recursion that owns the stack, and `InsDel`
- [Optimal algorithm](Optimal-algorithm) — staircase inheritance
- [SearchInStrip](Search-in-strip) — the bottom of the recursion
- [Sentinels and guards](Sentinels-and-guards) — the cells around a staircase
- [SetCurSeg functions](SetCurSeg-functions) — the clipping contract the searches rely on
