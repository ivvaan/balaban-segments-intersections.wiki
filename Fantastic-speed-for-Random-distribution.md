# Fantastic Performance: Beating the Theoretical Limit

> **Branch:** `master` only · the effect itself is not branch-specific, but the command lines below use `master`-only flags  
> **Level:** overview · [branch differences](Branches)

## The incredible result

For **line segments with uniformly random endpoint distributions**, the Balaban fast algorithm achieves something remarkable:

**7.4 times faster than the trivial algorithm** (on typical hardware, using flags `-a5 -sl -dr -rC -i2 -n70000 -e`).

This is not just fast—it's *theoretically impossible* ... or is it?

## Why this seems impossible

### The theoretical ceiling

For uniformly random segment endpoints:
- **On average, only 1 in 4.32 segment pairs intersects**
- Therefore, a **super algorithm that magically knew which pairs intersect** could be **at most 4.32 times faster** than checking all pairs

**The simple calculation**:
Maximum theoretical speedup = (Total pairs checked) / (Intersecting pairs found) = 4.32 pairs per 1 intersection ≤ 4.32x faster than trivial


### The paradox

Yet Balaban's fast algorithm achieves **~7x speedup**, significantly exceeding this theoretical maximum.

## Why Balaban's algorithm breaks the ceiling

The answer is not in the algorithm's logic but in **how a modern processor executes it**. The
usual suspects are cache locality and branch prediction, and it is tempting to credit both. One
of them can be tested.

### What was measured

A simple cache-friendly version of the trivial algorithm was written, finding intersections in
blocks so that the segment data stays resident while it is being used. **It was not appreciably
faster.**

That is a useful negative result. If poor cache behaviour were what holds the trivial algorithm
back, blocking it should have recovered a large part of the gap, and it did not. So the cache
explanation loses most of its force: whatever the trivial algorithm is spending its time on, it
is not mainly waiting for memory.

### What is left

By elimination, the **branch predictor** is the likely culprit — though this is inference from
the experiment above rather than a direct measurement, and no misprediction counters were
collected.

The reasoning is straightforward. The trivial algorithm tests pairs in an order unrelated to
geometry, so the outcome of each intersection test is essentially a coin flip the predictor
cannot learn: roughly one pair in 4.32 intersects, scattered at random. Every mispredicted branch
costs a pipeline flush, and there are `N(N−1)/2` of these tests.

Balaban's algorithm asks a different question in a different order. Inside a stripe it walks a
[staircase](Staircase) from a known position outwards and stops at the first miss, so a run of hits followed
by one miss is the normal shape of the loop — and that is exactly the shape a predictor learns
well. The work is also structured so that most pairs are never tested at all, which removes the
unpredictable branches rather than merely predicting them better.

Cache behaviour and instruction-level parallelism presumably still contribute something; the
point of the experiment is that they are not the whole story, and probably not the largest part
of it.

## The key insight

The ceiling of 4.32 is real, but it bounds the wrong quantity. It counts *operations* — how many
pair tests you can avoid — and says nothing about what one test costs. Once the computation is
organised so that the tests it does perform are ones the processor can execute at full speed,
while the ones it skips were the expensive unpredictable kind, the bound stops applying.

This is a clean example of complexity theory and real-world performance measuring different
things. Neither is wrong; they are just not the same axis.

## Validating it: the ICT metric

### Intersection Check Time

To verify this fantastic behavior, run the program with the `-e` flag and include the trivial algorithm:
```
seg_int -a133 -sl -dr -rC -i2 -n70000 -e
```
**Parameters**:
- `-a133` = 1 + 4 + 128: [trivial](Trivial-algorithm), [fast](Suboptimal-algorithm) and [memory-saving](Suboptimal-with-smaller-memory-usage). The last one exists only in `master`
- `-e`: report results in Intersection Check Time (ICT) units. Plain `-e` derives the ICT from the trivial algorithm's own run, which is why `-a` must include `1`; `-e2.5` would instead take 2.5 ns as a given
- `-rC`: registration - just count, but using full scale intersection finding function 
without [Intersecting pairs only](Intersecting-pairs-only-algorithm) optimizations
- `-sl -dr -i2 -n70000`: `y = a·x + b` line segments, [Random distribution](Random-distribution), [New implementation](New-implementation) (`-i2` is a `master`-only flag), 70 000 segments

### Reading the numbers

**ICT = Time to find one intersection / (Time per check by trivial algorithm)**

| ICT Value | Meaning |
|-----------|---------|
| **ICT < 1.0** | 🎉 **"Fantastic" efficiency** — finding intersections faster than checking somehow given a list of intersecting pairs |
| ICT = 1.0 | Still "Fantastic" (equivalent to  checking somehow given a list of intersecting pairs ) |
| ICT > 1.0 | Baseline: Less efficient than checking somehow given a list of intersecting pairs |

### Expected output

```
alg=fast 'no R'; inters. numb=    569882450; exec time=1.97797;
alg=fast; inters. numb=    569882450; exec time=1.78674;
alg=trivial; inters. numb=    569882450; exec time=13.27964;

trivial alg made    2449965000 intersection checks
one intersection check takes  5.420 ns, let's use intersection check time (ICT) as a time unit

trivial finds one intersection in  4.299 ICT
fast finds one intersection in  0.578 ICT
fast 'no R' finds one intersection in  0.640 ICT
```


**Values below 1.0 ICT prove the algorithm is faster at finding intersections than the trivial approach is at merely checking intersection existence.**

## A caveat: 100 % intersections break the magic

This fantastic speedup applies even to very dense intersection distributions. 
Namely, it works up to 90% or even more of all the pairs intersects but not 100%.

When every segment intersects every other segment (e.g., `-dc` flag for circular distribution):

- All algorithms must check all pairs anyway
- Trivial algorithm becomes competitive
- Balaban's algorithms lose their advantage (although only a few percent). 


**Why?** When `K = N²/2` there is nothing to skip, and nothing left to mispredict either: every
test succeeds, so the branch is perfectly predictable for the trivial algorithm too. Both
advantages disappear at once, and what remains is Balaban's bookkeeping overhead — which is why
it ends up slightly *behind*.
### Test

100% intersections
```
seg_int -a133 -sl -dc -rC -i2 -n70000 -e
```
**Parameters**:
- `-a133` = 1 + 4 + 128: [trivial](Trivial-algorithm), [fast](Suboptimal-algorithm) and [memory-saving](Suboptimal-with-smaller-memory-usage). The last one exists only in `master`
- `-e`: report results in Intersection Check Time (ICT) units. Plain `-e` derives the ICT from the trivial algorithm's own run, which is why `-a` must include `1`; `-e2.5` would instead take 2.5 ns as a given
- `-rC`: registration - just count, but using full scale intersection finding function 
without [Intersecting pairs only](Intersecting-pairs-only-algorithm) optimizations
- `-sl -dc -i2 -n70000`: Line segments, [circle distribution](Circle-distribution), new implementation, 70,000 segments

#### Expected output

```
alg=fast 'no R'; inters. numb=   2449965000; exec time=6.03657;
alg=fast; inters. numb=   2449965000; exec time=5.97669;
alg=trivial; inters. numb=   2449965000; exec time=4.37374;

trivial alg made    2449965000 intersection checks
one intersection check takes  1.785 ns, let's use intersection check time (ICT) as a time unit

trivial finds one intersection in  1.000 ICT
fast finds one intersection in  1.366 ICT
fast 'no R' finds one intersection in  1.380 ICT
```

Around 90% intersections (intersection percentage = 1 / # ICT for trivial)
```
seg_int -a133 -sl -dp -p15 -rc -i2 -n70000 -e
```
**Parameters**:
- `-a133` = 1 + 4 + 128: [trivial](Trivial-algorithm), [fast](Suboptimal-algorithm) and [memory-saving](Suboptimal-with-smaller-memory-usage). The last one exists only in `master`
- `-e`: report results in Intersection Check Time (ICT) units. Plain `-e` derives the ICT from the trivial algorithm's own run, which is why `-a` must include `1`; `-e2.5` would instead take 2.5 ns as a given
- `-rC`: registration - just count, but using full scale intersection finding function 
without [Intersecting pairs only](Intersecting-pairs-only-algorithm) optimizations
- `-sl -dp -p15 -i2 -n70000`: Line segments, [parameter p=15 distribution](Param-distribution), new implementation, 70,000 segments

#### Expected output

```
alg=fast 'no R'; inters. numb=   2213963511; exec time=5.21218;
alg=fast; inters. numb=   2213963511; exec time=5.00109;
alg=trivial; inters. numb=   2213963511; exec time=5.64868;

trivial alg made    2449965000 intersection checks
one intersection check takes  2.306 ns, let's use intersection check time (ICT) as a time unit

trivial finds one intersection in  1.107 ICT
fast finds one intersection in  0.980 ICT
fast 'no R' finds one intersection in  1.021 ICT
```

## Summary

**The "impossible" speedup is real, but it's not about beating mathematics—it's about processor physics.**

Balaban's fast algorithm reaches 7–9× over the trivial one on random distributions, past a bound
that counts only intersections. A blocked, cache-friendly trivial algorithm does not close that
gap, which points at the branch predictor rather than the memory hierarchy as the thing being
won. And the effect vanishes exactly where it should: when every pair intersects, there is
nothing left to skip or to mispredict.

This result beautifully demonstrates that **a smart algorithm combined with modern hardware can achieve performance that naive theoretical analysis predicts as impossible**.

## See also

- [Trivial algorithm](Trivial-algorithm) — the baseline and the source of the ICT unit
- [Random distribution](Random-distribution) — where the 4.32 comes from
- [Circle distribution](Circle-distribution) — the 100 %-intersection case that breaks the effect
- [Param distribution](Param-distribution) — the ~90 % case
- [Suboptimal algorithm](Suboptimal-algorithm) · [Command line](Command-line)
