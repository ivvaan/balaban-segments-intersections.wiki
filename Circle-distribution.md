# Circle distribution

> **Branch:** both branches  
> **Level:** overview · [branch differences](Branches)

Every segment meets every other, so `K = N(N−1)/2` — the maximum possible. There is nothing for
a clever algorithm to skip, and the [trivial algorithm](Trivial-algorithm) wins.

## Line segments

The segments are diameters of a circle of radius 1 centred at `(1, 1)`, so all of them pass
through that centre. The generating angle is drawn uniformly from `[1/16, 1/16 + 3π/8]`, and a
segment runs from `(1 − cos α, 1 − sin α)` to `(1 + cos α, 1 + sin α)`.

## Arcs

Every arc has radius `1/2` and its centre on a circle of radius `1/2` about `(0.5, 0.5)`, so
every arc passes through `(0.5, 0.5)` and all of them meet there. Each arc is the lower half of
its circle, spanning almost the full width (`±(0.5 − 1/1024)` about its centre's `x`).

## A pencil of segments, and what it costs each algorithm

`N` segments through a single point looks like the worst degeneracy imaginable, but "degenerate"
is not a property of the input alone — it depends on what the algorithm does with it.

For the **Balaban family** the awkward case is not a common point as such, but a crossing whose
`x` coincides with an endpoint's `x`, because that puts the intersection on a stripe boundary
instead of strictly inside a stripe. This distribution never produces it: the angle range keeps
`|cos α| ≥ 0.324`, so every endpoint sits at `x = 1 ∓ cos α`, at least that far from the common
point at `x = 1`. Inside a stripe a pencil is just a full reversal of the order, which is what
[SearchInStrip](Search-in-strip) is built to discover.

It is, however, the worst case for [SearchInStrip](Search-in-strip) by volume: this is the one
setting where the number of segments handled in a single terminal stripe approaches `N`, which
is why the page on it mentions this distribution.

For an **event-driven sweep** the same input is harder in kind rather than in degree. In
[Bentley & Ottmann](Bentley-Ottmann) every intersection is an event, and here all `N(N−1)/2` of
them are the *same* point, at which the whole active set reverses at once. The driver will run
`-a32 -dc -i1` without complaint, but whether that implementation handles the collapsed event
correctly has not been checked. The distribution exists to measure the Balaban algorithms against
the trivial one; do not read `-a32` numbers on it as a verdict on Bentley & Ottmann.

## See also

- [Trivial algorithm](Trivial-algorithm) — the winner here
- [SearchInStrip](Search-in-strip) — the procedure this distribution stresses
- [Bentley & Ottmann](Bentley-Ottmann)
- [Degenerate cases](Degenerate-cases) — where intersections *on* a stripe boundary are dealt with
- [Fantastic speed for the Random distribution](Fantastic-speed-for-Random-distribution) — the 100 %-intersection case
