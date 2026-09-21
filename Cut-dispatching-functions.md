# Strip Splitting Dispatch Functions

> **Branch:** both branches · differences flagged inline  
> **Level:** internals · [branch differences](Branches)

**[master]** these four functions are static members of `CommonImpl` (`new_int_finder.h`) and take
the finder as their first argument. **[degenerate_cases]** they are ordinary member functions of
`CFastIntFinder` (`fast_finder.h`); `CommonImpl` no longer exists. The logic below is the same in
both. The [optimal algorithm](Optimal-algorithm) does not use any of them — it has its own
`FindR`, described at the end of this page.

Two vertical-cardinality numbers are measured while the endpoints are sorted, and it matters
which is which:

- **VC(S)** — the *maximum* number of segments crossing any vertical line. It sizes the arrays.
- **avgVC(S)** — the *average* over all `2N` endpoint positions (`avr_segm_on_vline` in the code).
  **Every decision on this page uses avgVC, not VC.**

## Four functions

There are four functions that control strip splitting:
*   `FindR`
*   `FindRNoChecks`
*   `MultipleCutting`
*   `SISFindR`

They call each other recursively, with the exception of `SISFindR`, where the recursion terminates.

```mermaid
graph TD
    Start((Start)) --> FindIntersections
    
    FindIntersections -- avgVC < 35 --> SISFindR
    FindIntersections -- avgVC >= 35 --> MultipleCutting
    
    MultipleCutting -- width < 96 --> SISFindR
    MultipleCutting -- width > 96 --> FindRNoChecks
    
    FindRNoChecks -- Empty L or Q --> MultipleCutting
    FindRNoChecks -- NonEmpty L and Q --> CutDecision{Cut?}
    
    CutDecision -- Don't Cut --> FindRNoChecks
    CutDecision -- Cut in Half --> FindR
    
    FindR -- Width >= 6--> FindRNoChecks
    FindR -- Width < 6 --> SISFindR
```

The central function is `FindRNoChecks`. It determines the current splitting strategy: whether to leave the strip as 
is, split it into two, or split it into 16 parts.

First, it checks if the set of segments $L$ crossing the left border of the strip is empty. 
If it is empty (**Condition A**), this implies that only "inner" segments and segments crossing from the 
right remain. In this case, it makes sense to split the strip into many parts.
If the set is not empty, the `Split` function is called to build a [staircase](Staircase) within the strip. 
This function firstly returns the number of steps in the constructed staircase, and secondly, 
sets the `dont_cut_stripe` flag, indicating that the strip should not be cut. If the number of steps is 
zero (**Condition B**), this means that only "inner" segments, left-crossing segments, and right-crossing 
segments (but no segments crossing both sides simultaneously) remain. Thus, it makes sense to split the 
strip into many parts.

Consequently, if Condition A or B is met, the current strip is cut into 16 strips ($2^{divide\\_pow}$, 
where `divide_pow=4`). To achieve this, the `MultipleCutting` function is called with `divide_pow` passed 
as the last argument.

If neither A nor B are met, then depending on the `dont_cut_stripe` flag, the strip either remains 
unchanged (and `FindRNoChecks` calls itself recursively) or is split in half, with `FindR` called 
recursively for each half.

The `FindR` function calls `FindRNoChecks` back, but first checks the recursion termination 
condition and sets the boundaries of the current strip for the segment collection via `SetCurStripe` 
(since the strip was cut, the boundaries have changed). The recursion termination condition is 
that the current strip is sufficiently narrow: its "width" (**the difference between the ranks [indices] 
of the right and left borders in the sorted coordinate array**) is less than the `min_strip_width` constant, 
which is set to 6. In the original algorithm, strip splitting proceeded recursively down to a "width" of 1 
(i.e., until further splitting was impossible). However, as is often the case, it proved more effective 
in practice to exit recursion slightly earlier. If the exit condition is met, the `SISFindR` function is called.

The recursion termination condition is also checked within `MultipleCutting`. If the strip width is less 
than $min\\_strip\\_width * 2^{divide\\_pow}$ (currently $6 * 16 = 96$), the function also exits recursion by 
calling `SISFindR`. This is because dividing such a narrow strip into 16 parts would result in strips 
that are too thin to be useful. If the exit condition is not met, `MultipleCutting` splits the strip 
into $2^{divide\\_pow}$ sub-strips, setting boundaries for each (via `SetCurStripe`) and processing 
segment start or end events between the strips (via [`InsDel`](InsDel-and-bubbling-up)). Finally, `FindRNoChecks` is called for all sub-strips.

It should be noted that `MultipleCutting` can be called not only from `FindRNoChecks` but also at the 
beginning of the algorithm from the `find_intersections` function. At this stage, if we have a distribution 
of scattered "short" segments, the strip may be cut into significantly more than 16 parts 
(the `divide_pow` value is calculated by `GetDivPow`). The idea is to divide the entire set of segments 
into strips with a width roughly equal to **VC** (Vertical Cardinality — the maximum number of segments 
intersecting any vertical line). This accelerates the algorithm for [Short](Short-distribution) type 
distributions (see [Suboptimal algorithm](Suboptimal-algorithm)). `GetDivPow` also works from
avgVC: it returns 2 for fewer than 64 endpoints, and otherwise the number of halvings needed to
bring `2·l / max(avgVC, 8)` down to zero, never less than 4.

The last function to analyze is `SISFindR`. In certain situations where the VC value is small, this 
function processes the entire input set of segments $S$, and the operation completes. Let us consider 
how it works in this case. Let $|S|=N$. We partition the plane with $2N$ vertical lines into $2N-1$ 
strips of width 1 and apply the [SearchInStrip](Search-in-strip) procedure to each. This procedure 
finds all $k$ intersections in each strip in $O(|L|+k)=O(VC+k)$ time, thus solving the intersection 
problem in $O(N \cdot VC+K)$, where $K$ is the total number of intersections. In comparison, 
Balaban's algorithm finds the same intersections in $O(N \cdot (\ln N+\ln^2 VC)+K)$. Therefore, for 
small VC, calling `SISFindR` may be preferable. Experimentally the break-even point sits at an
**average** vertical cardinality of about 35 — the test in the code is literally
`if (avr_segm_on_vline < 35)`, so a set with a few very crowded vertical lines but a low average
still takes this path. In the general case, `SISFindR` works exactly the same way: 
it splits the remaining strip into sub-strips of width 1, applying `SearchInStrip` to each and 
processing segment start/end events between strips (adding or removing segments from the set $L$).

## The other `FindR`: [Optimal algorithm](Optimal-algorithm), and the [Old implementation](Old-implementation)

Both are closer to the paper and use a single function, `FindR`, which either leaves the strip
alone or divides it into 2 or 4 parts — there is no `MultipleCutting`, no `SISFindR` and no
16-way split. The condition for leaving the strip alone is the `dont_cut_stripe` flag described
above; the choice between 2 and 4 parts is a cheap heuristic on the number of consecutive
recursive calls (`call_numb > 1` cuts in two, otherwise in four), because a strip that has
already been re-split several times holds a large `L`.

Unlike the fast variant, this `FindR` **caps** the number of consecutive repetitions with
`max_call`, and tightens the cap as it descends. See
[Optimal algorithm](Optimal-algorithm#recursion-depth-control).

## See also

- [Suboptimal algorithm](Suboptimal-algorithm) — the algorithm these functions drive
- [Split](Split) — what sets `dont_cut_stripe`
- [SearchInStrip](Search-in-strip) — where `SISFindR` ends up
- [Short distribution](Short-distribution) — the case `MultipleCutting` was added for

