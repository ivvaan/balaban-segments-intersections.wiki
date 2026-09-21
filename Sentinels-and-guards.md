# Sentinels and guards

> **Branch:** both branches  
> **Level:** internals · [branch differences](Branches)

If the segment collection provides a `get_sentinel(bool is_top)` method, the
[suboptimal algorithm](Suboptimal-algorithm) installs a bottom and a top
[sentinel](https://en.wikipedia.org/wiki/Sentinel_value) around the staircase while intersecting
it with the current segment, so that the innermost loop needs only one exit test instead of two.

`get_sentinel` returns the index of the bottom or the top sentinel inside the collection. A
sentinel must be usable by `FindCurSegIntDownWith` / `FindCurSegIntUpWith` on any staircase, and
must not intersect anything. The clean way to arrange that is a long dummy segment placed below
(or above) everything else, added to the collection on purpose — though some representations can
get away with less.

Installing the bottom sentinel overwrites a stair of the **previous** staircase, so the `CSentinel`
class restores it on scope exit (RAII).

[[/img/sentinels.png|alt=The staircase and the sentinels]]

*The figure labels the staircase “Ladder”, the name used in the source — see
[Terminology](Suboptimal-algorithm#terminology).*

## Which collections actually provide sentinels

`get_sentinel` is optional, and its presence is detected at compile time
(`has_sentinels<SegmentsColl>` in `utils.h`, via SFINAE on `int4 (U::*)(bool)`). The algorithms
then generate different code: with sentinels the `last` argument disappears from the
`FindCurSegInt*` calls and the end-of-staircase test disappears from the loop.

| Collection | `master` | `degenerate_cases` |
|---|---|---|
| `CLine1SegmentCollection` | **no** — `get_sentinel` is present but commented out | yes |
| `CLine2SegmentCollection` | **yes** | yes |
| `CArcSegmentCollection` | no | no |
| `CGraphSegmentCollection` | no | no |
| `CIntegerSegmentCollection` | — | **yes**, always: two horizontal dummy segments at `±(full_int_range + 1)` are appended to every collection |

So in `master` the sentinel path is exercised by `-sl` only. Memory allocation reserves the extra
slots regardless: `LR_len = VC(S) + 3`, and one cell is left in front of `L` and `R`.

## Guards

Guards play the same role as sentinels, but they are not segments — just indices. A guard is used
in both [`Split`](Split) variants (`Split4LineSeg` and `Split4NonLineSeg`) and in
`SearchInStripNonLineSeg` to remove a second loop condition. We place the value Q_size at the end of the current list of the segments, which need to be intersected with the current ladder using FindCurSegIntUpWith. The value plays the guard role, signaling the end of the list. The segments' collection does not need to care about the guards. When allocating the `Q` array, one additional cell must be reserved for the guard.

## See also

- [Staircase](Staircase) — the structure the sentinels are placed around
- [Split](Split) — where both techniques are used
- [SearchInStrip](Search-in-strip)
- [New implementation](New-implementation) — `get_sentinel` in the collection interface
- [Degenerate cases](Degenerate-cases) — where sentinels are always present
