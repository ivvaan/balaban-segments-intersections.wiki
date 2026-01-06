
# Strip Splitting Dispatch Functions

## [New implementation](New-implementation)
There are four functions that control strip splitting:
*   `FindR`
*   `FindRNoChecks`
*   `MultipleCutting`
*   `SISFindR`

They call each other recursively, with the exception of `SISFindR`, where the recursion terminates.

The central function is `FindRNoChecks`. It determines the current splitting strategy: whether to leave the strip as 
is, split it into two, or split it into 16 parts.

First, it checks if the set of segments $L$ crossing the left border of the strip is empty. 
If it is empty (**Condition A**), this implies that only "inner" segments and segments crossing from the 
right remain. In this case, it makes sense to split the strip into many parts.
If the set is not empty, the `Split` function is called to build a "staircase" within the strip. 
This function firstly returns the number of steps in the constructed staircase, and secondly, 
sets the `dont_cut_stripe` flag, indicating that the strip should not be cut. If the number of steps is 
zero (**Condition B**), this means that only "inner" segments, left-crossing segments, and right-crossing 
segments (but no segments crossing both sides simultaneously) remain. Thus, it makes sense to split the 
strip into many parts.

Consequently, if Condition A or B is met, the current strip is cut into 16 strips ($2^{divide\_pow}$, 
where $divide\_pow=4$). To achieve this, the `MultipleCutting` function is called with `divide_pow` passed 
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
than `min_strip_width * 2^divide_pow` (currently $6 * 16 = 96$), the function also exits recursion by 
calling `SISFindR`. This is because dividing such a narrow strip into 16 parts would result in strips 
that are too thin to be useful. If the exit condition is not met, `MultipleCutting` splits the strip 
into $2^{divide\_pow}$ sub-strips, setting boundaries for each (via `SetCurStripe`) and processing 
segment start or end events between the strips (via `InsDel`). Finally, `FindRNoChecks` is called for all sub-strips.

It should be noted that `MultipleCutting` can be called not only from `FindRNoChecks` but also at the 
beginning of the algorithm from the `find_intersections` function. At this stage, if we have a distribution 
of scattered "short" segments, the strip may be cut into significantly more than 16 parts 
(the `divide_pow` value is calculated by `GetDivPow`). The idea is to divide the entire set of segments 
into strips with a width roughly equal to **VC** (Vertical Cardinality — the maximum number of segments 
intersecting any vertical line). This accelerates the algorithm for [Short](Short-distribution) type 
distributions (see [Suboptimal algorithm](Suboptimal-algorithm)).

The last function to analyze is `SISFindR`. In certain situations where the VC value is small, this 
function processes the entire input set of segments $S$, and the operation completes. Let us consider 
how it works in this case. Let $|S|=N$. We partition the plane with $2N$ vertical lines into $2N-1$ 
strips of width 1 and apply the [SearchInStrip](Search-In-Strip) procedure to each. This procedure 
finds all $k$ intersections in each strip in $O(|L|+k)=O(VC+k)$ time, thus solving the intersection 
problem in $O(N \cdot VC+K)$, where $K$ is the total number of intersections. In comparison, 
Balaban's algorithm finds the same intersections in $O(N \cdot (\ln N+\ln^2 VC)+K)$. Therefore, for 
small VC, calling `SISFindR` may be preferable. Indeed, it was found that 
for $VC<35$, `SISFindR` runs faster. In the general case, `SISFindR` works exactly the same way: 
it splits the remaining strip into sub-strips of width 1, applying `SearchInStrip` to each and 
processing segment start/end events between strips (adding or removing segments from the set $L$).

## [Old implementation](Old-implementation) and [Optimal algorithm](Optimal-algorithm)

This implementation is less optimized and significantly closer to the method described in the original paper.
Strip division is managed by a single function, `FindR`. It either does not divide the strip or divides it 
into 2 or 4 parts. The condition for not dividing the strip is the same as described above. The decision whether 
to divide into 2 or 4 parts is made based on quickly calculated heuristic criteria, including the number of 
recursive calls.

```mermaid
graph TD
stateDiagram-v2
    Start((Start)) --> FindIntersections
    
    FindIntersections -- VC < 35 --> SISFindR
    FindIntersections -- VC >= 35 --> MultipleCutting
    
    MultipleCutting -- width < limit --> SISFindR
    MultipleCutting -- width > limit --> FindRNoChecks
    
    state FindRNoChecks{
        [*] --> Cut16Check{Is L or Q empty?}
        Cut16Check -- Yes --> MultipleCutting
        Cut16Check -- No --> CutDecision{Cut?}
        CutDecision -- Don't Cut --> FindRNoChecks
        CutDecision -- Cut in Half --> FindR
    }
    FindR -- Width >= min_strip_width--> FindRNoChecks
    FindR -- Width < min_strip_width --> SISFindR
```