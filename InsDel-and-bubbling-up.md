# InsDel and bubbling up

> **Branch:** both branches · differences flagged inline  
> **Level:** internals · [branch differences](Branches)

`InsDel` is the procedure that carries the active list `L` across one stripe boundary: it removes
the segments that end there, inserts the ones that start there, and keeps `L` in vertical order. It
is also where the intersections of a newly started segment with the [staircases](Staircase) already
on the stack are found — the mechanism this wiki calls **bubbling up**, and the implementation's
replacement for the paper's explicit set `I` of internal segments.

## Where it is called from

Every place the recursion crosses a boundary without cutting a new staircase:

| Caller | Boundary | `stack_pos` |
|---|---|---|
| `FindRNoChecks` | `middle`, between the two recursive halves | the record just pushed for **this** call's staircase |
| `MultipleCutting` | each internal boundary of the `2^divide_pow` sub-stripes | the **caller's** record — no staircase is built here |
| `SISFindR` | every endpoint of the terminal range | the **caller's** record, likewise |

So `stack_pos` is always the record of the innermost **live** staircase, which is not necessarily
one created in the same frame. **[degenerate_cases]** `find_intersections` additionally calls
`InsDel` at rank `0` and at the last rank, because with multi-events the very first and very last
boundaries can themselves carry segments and intersections.

## Maintaining `L`

`L` is a plain array kept in vertical order, so both halves of `InsDel` are a linear shift.

**Delete.** The segment ends at this boundary. The loop walks down from the top of `L`, carrying
the hole with it until it reaches the segment:

```cpp
auto last = L + (--L_size);
for (auto cur = *last; cur != sn;)
  std::swap(*--last, cur);
```

**Insert.** An insertion-sort step, again from the top, stopping when an entry is finally below the
new segment's begin point:

```cpp
auto i = L_size++;
for (auto _L = L - 1; (i != 0) && (!segments.UnderCurPoint(_L[i])); --i)
  L_[i] = _L[i];
L_[i] = sn;
```

Both cost the number of entries above the affected position. That is the deliberate trade behind
the array: a search tree would make each event `O(log)` instead, but [`Split`](Split)'s sequential
pass over `L`, the merge in [`Merge`](Merge) and the binary searches into `Q` all rely on `L` and
`Q` being flat arrays of indices, and at the vertical cardinalities this code is written for a
contiguous shift is cheap and predictable.

## The current point does double duty

Before inserting, the collection is told which point it is dealing with, by
`SetCurSegAndPoint` — named `SetCurSeg4Bubble` in **[degenerate_cases]** — which sets the current
segment *and* the current point, the begin point of the segment being inserted (see
[SetCurSeg functions](SetCurSeg-functions)). That one point is then used twice: by `FindIntI`, to
locate the segment in each ancestor staircase, and by the insertion loop above, through the same
`UnderCurPoint` predicate.

That is why `CFastIntFinder::InsDel` has an apparently odd `else`:

```cpp
if (stack_pos->prev) {                      // [degenerate_cases] stack_pos->isnot_top()
  segments.SetCurSegAndPoint(sn);
  FindIntI(segments, SegR[sn], stack_pos);  // get internal intersections
}
else {
  segments.SetCurPoint(sn);                 // no bubbling up, but the insertion still needs the point
}
```

At the top of the recursion there is no ancestor staircase to search, so the whole bubbling-up
step is skipped — but the point is still needed, and `SetCurPoint` (`SetCurPointAtBeg` in
**[degenerate_cases]**) sets it alone. `COptimalIntFinder::InsDel` has no such branch: it always
calls `SetCurSegAndPoint` and `FindIntI`, and at the top level `FindIntI`'s loop simply runs zero
times. Harmless, and one call cheaper in the fast variant.

The fast variant also runs `FindIntI` **before** the insertion, while the optimal variant and the
[Old implementation](Old-implementation) run it after. The order does not matter: `FindIntI`
searches `Q`, not `L`.

## Bubbling up

> **Which way is "up".** Throughout this wiki *up* means **towards the root of the recursion** —
> towards the outer, older calls and the staircases they own. In the code that direction is
> `stack_pos->prev`. This is the same sense as the everyday "the exception propagates up the call
> stack", and it matches a recursion tree drawn with its root at the top. It is the opposite of a
> memory-layout diagram in which the newest frame sits on top; that picture is not used here.

A segment is **internal** for a staircase when it lies entirely inside that staircase's stripe,
touching neither boundary. Such a segment is neither a stair nor anything `Split` could have
compared with the stairs, so its intersections with them have to be looked for separately. The
paper builds an explicit set `I` for this and threads it through `TreeSearch`; the implementation
searches the recursion stack instead, and steps 5, 10 and 11 of `TreeSearch` (p. 215) disappear.

A segment inserted by `InsDel` has its left end strictly inside the stripe of every staircase then
on the stack, so whether it is internal for a particular one depends on its right end alone.

[[/img/bubbling-up.png|alt=Nested stripes, the stack of staircases, and which of them the new segment is internal for]]

*The stripes of the live calls are nested, so their staircases form a stack, and `Q` holds them as
one contiguous run per staircase — in the same colours here. Each `prev` step moves outwards to the
parent call: a wider stripe, an older staircase. The climb decides where the search starts.*

The whole search is:

```cpp
template <class SegmentsColl>
void FindIntI(SegmentsColl& segments, uint4 r_index, ProgramStackRec* stack_pos) const
{
  while (stack_pos->right_bound <= r_index)
    stack_pos = stack_pos->prev;      // climb to the innermost staircase it does not reach past
  int4  m, len;
  int4 *Qb, *Ql, *Qe = Q + (stack_pos->Q_pos + 1);
  for (stack_pos = stack_pos->prev; stack_pos != nullptr; stack_pos = stack_pos->prev) {
    Qb = Ql = Q + stack_pos->Q_pos;
    len = Qe - Qb;
    while (len > 1)                   // binary search by the current point
    {
      m = len / 2;
      if (segments.UnderCurPoint(Ql[m]))
        Ql += m;
      len -= m;
    }
    FindInt(segments, Qb, Qe, Ql);    // search up and down from that location
    Qe = Qb + 1;                      // move on to the parent staircase
  };
};
```

The climb stops at the innermost staircase whose stripe ends after the segment does; for that one
and for every staircase above it the segment is internal, and each gets a binary search followed by
`FindInt`. A segment that reaches past all of them stops the climb at the top record, whose `prev`
is null, and nothing is searched. The `Q` bookkeeping — why `Qb` comes from the *parent* record and
what `Qe = Qb + 1` does — is described under [Staircase](Staircase#searching-the-staircases-on-the-stack).

### Why it is worth it

There is no set `I` to build, store, pass down the recursion or merge back up. The staircases a new
segment can be internal for are exactly the live ones, the live ones are exactly the records on the
program stack, and `InsDel` is called at the moment the segment appears — so the information is
already in hand at the only moment it is needed.

### Where the second logarithm comes from

Bubbling up is the one place in the algorithm that pays for a location search: [`Split`](Split)
knows its location from the order it walks `L` in, and [`Merge`](Merge) gets it from the merge. It
is therefore also the place the `log²` in **O(N log² N + K)** comes from, and the derivation is
short:

- every segment is inserted exactly once, so it bubbles exactly once;
- the recursion is O(log N) deep, so it can be internal for O(log N) staircases;
- each of those costs a binary search, O(log N).

Multiplying gives O(N log² N) for bubbling up — and every other part of the suboptimal algorithm
fits within O(N log N + K), so this single search is the whole difference between the two bounds.

The bound is **attained**, on the [Mixed distribution](Mixed-distribution): the long, nearly
x-parallel segments keep the staircases large while the crowd of short ones does the bubbling, and
the binary searches really are logarithmic.

For most distributions bubbling up also comes out at O(N log N) in practice — either there are few
staircases above the insertion point, or only a few of the ones there are large. Reaching
O(N log² N) takes the mixture of long and short segments **and** few intersections; with many
intersections the suboptimal variant wins anyway, because its cost per reported intersection is
much lower.

### Why the optimal algorithm does not pay it

Inheritance puts every ancestor's location within `inherit_each` cells of the position recorded in
`father_loc`, so each ancestor search is O(1) — the range is a constant `inherit_each` stairs wide,
and even a linear scan over it would preserve the bound. Bubbling up therefore costs O(N log N)
there, which is what brings the whole algorithm down to **O(N log N + K)**. See
[Optimal algorithm](Optimal-algorithm).

## Variants

### Memory-saving (`master` only)

`CMemSaveIntFinder::InsDel` is two mirror-image bodies chosen by the `from_begin` flag, since `L`
is filled from one end or the other. In the `from_begin` branch delete walks *down* from the top;
in the other it walks *up* from the bottom, and the insertion loop is reversed with it. There is
one special case: deleting from a list of fewer than two segments empties it and resets
`from_begin = true`. See
[Suboptimal algorithm with smaller memory usage](Suboptimal-with-smaller-memory-usage).

### Intersecting pairs only (`master` only)

`no_ipInsDel` maintains the cached right-boundary `Y` values along with the list, so that the
comparisons in `Merge` and `SearchInStrip` need no geometric predicate. See
[Intersecting pairs only](Intersecting-pairs-only-algorithm).

### Integer segments (`degenerate_cases` only)

This is the one place where the two branches differ in structure rather than in detail. `InsDel`
becomes a thin static helper, and the maintenance of `L` moves **into the collection**:

```cpp
static void InsDel(IntersectionFinder& self, SegmentsColl& segments, uint4 end_rank,
                   ProgramStackRec* stack_pos) {
  segments.InsDel(self.L_size, self.L, end_rank);
  if (stack_pos->isnot_top()) {
    for (auto p = segments.GetEndsListFirst(end_rank); p; p = segments.GetEndsListNext(p)) {
      auto sn = SegmentsColl::get_segm(*p);
      segments.SetCurSeg4Bubble(sn);
      self.FindIntI(segments, sn, stack_pos);
    }
  }
}
```

Two things follow from this shape:

- one boundary can start **several** segments at once, so bubbling up becomes a loop over the
  boundary's new first-endpoints rather than a single call. That is what `GetEndsListFirst` /
  `GetEndsListNext` are for;
- everything geometric about the boundary — removals, the reordering of segments that meet on it,
  vertical segments, and the registration of every intersection lying exactly on it — happens
  inside `segments.InsDel`, in `DelStep`, `ReorderStep`, `AllIntCurLine` and `InsStep`. This is the
  **"what happens at the boundary stays at the boundary"** rule that the whole branch is built
  around, and it is what lets `Split` and `Merge` run with the line-segment optimization enabled.
  [Degenerate cases](Degenerate-cases) describes those steps.

The collection also keeps the plain, non-degenerate version — `CollectionBase::InsDel`, used by the
floating-point collections, and `CIntegerSegmentCollection::InsDelOrdinary` for a boundary carrying
a single endpoint.

## The contract, for a collection of your own

**[degenerate_cases]** Once `InsDel` lives in the collection, the algorithm has no other way of
learning what happened on a boundary: it calls three methods and believes the result. Anyone
writing a collection that handles degeneracies has to satisfy all three, so here is what each side
owes the other. [Degenerate cases](Degenerate-cases) describes the worked implementation; this is
the specification it satisfies.

### `void InsDel(uint4& L_size, uint4* L, uint4 end_rank)`

**What you may assume on entry:**

- `L[0 .. L_size)` is the active set, in your own vertical order immediately to the **left** of the
  boundary at `end_rank`.
- The current stripe's **right** boundary has already been set to `end_rank`, so `E` is that
  boundary's `X`. The **left** boundary is *not* reliable — the value still stored there may belong
  to some other stripe. The finder maintains this by an invariant worth knowing about: `FindR`,
  `FindRNoChecks` and `SISFindR` each return with the right boundary equal to their own
  `interval_right_rank`, which is exactly the rank the next `InsDel` is called at.
- `L` has room for the `max_segm_on_vline` your own `Prepare` reported, plus a little headroom the
  finder allocates for [sentinels and guards](Sentinels-and-guards).

**What you must deliver on return:**

- Every segment whose right end is at this boundary is gone from `L`; every segment that becomes
  active here is in it.
- `L[0 .. L_size)` is ordered by the vertical order immediately to the **right** of the boundary,
  under the same tie-break your `LBelow` / `RBelow` use. The algorithm treats this as the `L` of the
  next stripe and never re-checks it.
- **Every intersection lying exactly on this boundary has been found and registered, exactly
  once.** Nothing on the line may be left over for `Split`, [`Merge`](Merge) or `FindIntI`. This is
  the whole of *what happens at the boundary stays at the boundary*, and it is what lets those
  procedures keep `line_segments == state_true`.
- `L_size` has not exceeded `max_segm_on_vline` at any point — which is why removals come before
  insertions.

Intersections strictly *inside* a stripe are none of your business; they belong to the algorithm.

### `uint4* GetEndsListFirst(uint4 end_rank)` and `uint4* GetEndsListNext(uint4*)`

These are called immediately after your `InsDel` returns, and only when the call is not at the top
of the recursion. Together they enumerate the segments that **begin** at this boundary: each call
returns a pointer from which `get_segm(*p)` yields a segment number, and `nullptr` ends the walk.

- Include **vertical** segments, even though they never enter `L`. A vertical lives entirely on
  this line, so the only chance to find its crossings with the ancestor staircases is here.
- Each segment at most once — a repeat becomes a duplicated intersection report.
- Order does not matter, and the enumeration has to survive your own `InsDel`, since the finder
  walks it afterwards.

For each segment the finder then calls `SetCurSeg4Bubble(sn)` and `FindIntI`, which climbs using
`GetSegR(sn)` and locates the segment in each ancestor staircase with `UnderCurPoint`. So those
three have to agree with one another: the rank `GetSegR` reports, the segment `SetCurSeg4Bubble`
installs and the point `UnderCurPoint` compares against are all describing the same thing.

### If your coordinates have no ties

`CollectionBase::InsDel` is the whole job in that case: remove the segment if the endpoint is a
last one, otherwise insertion-sort it in by its begin point; `GetEndsListFirst` returns the single
entry when the endpoint is a first one, and `GetEndsListNext` always returns `nullptr`. Inherit it
and stop there.

### If they do

The order `CIntegerSegmentCollection` uses is the one to copy, because each step depends on the
previous one having run:

1. remove the segments whose right end is on this line;
2. reverse each run of segments that meet at a common point on the line, and register those pairs —
   they exchange vertical order as the sweep passes through, and the reversal is what leaves `L`
   correct to the right;
3. register every remaining incidence on the line: endpoints lying on passing segments, vertical
   against vertical, vertical against passing segments;
4. insert the segments that begin here, in the order they will have to the right of the line.

`DelStep`, `ReorderStep`, `AllIntCurLine` and `InsStep` are those four steps; see
[Degenerate cases](Degenerate-cases#the-steps) for what each one does in detail.

## Signatures, per implementation

The argument conventions are not uniform, which is worth knowing before reading a call site:

| | takes | `FindIntI` takes |
|---|---|---|
| **[master]** `CFastIntFinder`, `CMemSaveIntFinder` | the `ENDS` **value** (`i_f.ENDS[middle]`) | the right endpoint rank |
| **[master]** `COptimalIntFinder`, Old implementation | the **index** into `ENDS` | the right endpoint rank |
| **[degenerate_cases]** all | the endpoint **rank** | the **segment number**, looking the rank up itself |

## Where the code is

**[master]**

| Class | Method | File |
|---|---|---|
| `CFastIntFinder` | `InsDel()` | `fast_finder.h` |
| `COptimalIntFinder` | `InsDel()`, `FindIntI()`, `FindInt()` | `optimal_finder.h` |
| `CMemSaveIntFinder` | `InsDel()` | `mem_save_finder.h` |
| `CommonImpl` | `FindIntI()`, `FindInt()`, `ProgramStackRec` | `new_int_finder.h` |
| `CIntersectionFinder` | `InsDel()`, `msInsDel()`, `optInsDel()`, `no_ipInsDel()`, `FindIntI()`, `optFindIntI()` | `intersection_finder.cpp` |

**[degenerate_cases]**

| Class | Method | File |
|---|---|---|
| `CFastIntFinder` | `InsDel()` (static), `FindIntI()`, `FindInt()`, `ProgramStackRec` | `fast_finder.h` |
| `COptimalIntFinder` | `FindIntI()`, `FindInt()` | `optimal_finder.h` |
| `CollectionBase` | `InsDel()`, `GetEndsListFirst/Next()` | `collection_base.h` |
| `CIntegerSegmentCollection` | `InsDel()`, `InsDelOrdinary()`, `DelStep()`, `ReorderStep()`, `AllIntCurLine()`, `InsStep()`, `EndInresect()` | `int_lines_coll.h` |

## See also

- [Staircase](Staircase) — the stack `FindIntI` walks, and the `Q` ranges it uses
- [Split](Split) · [Merge](Merge) — the other two places a staircase is searched
- [Suboptimal algorithm](Suboptimal-algorithm) — `FindR` and the differences from the paper
- [SetCurSeg functions](SetCurSeg-functions) — the clipping contract, including the current point
- [Optimal algorithm](Optimal-algorithm) — `father_loc` and the narrowed binary search
- [Degenerate cases](Degenerate-cases) — the boundary machinery in `segments.InsDel`
