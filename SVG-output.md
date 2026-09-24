# SVG output

> **Branch:** both branches · differences flagged inline  
> **Level:** overview · [branch differences](Branches)

`-fFILE` writes a self-contained HTML file with the segments and the intersections drawn as an SVG
picture:

```
seg_int -a15 -sL -dr -n200 -fC:/tmp/res.htm
```

It is not only a picture. **Every selected algorithm is run separately and its intersections are
drawn in its own style**, so the file is a visual cross-check between algorithms: a pair that all
of them found appears as a set of nested rings. A ring without a centre, or a centre without its
outer rings, is a disagreement, at the exact place where it happened.

**[degenerate_cases]** The page is also a **player**. Every algorithm's intersections are stored in
the order the algorithm found them, and the page can replay that order point by point. The orders
differ visibly between algorithms, and watching them is the quickest way to see how each one
works. The nested-ring picture is still there, as the player's overview mode.

## Using it

The picture is produced by **extra runs**, after the benchmark: `write_SVG` builds a fresh
collection, attaches a storing registrator (`TrueRegistrator`) and runs each selected algorithm
again. So `-f` never changes the times that are reported.

Two limits keep the file openable, both in `utils.h`:

- `max_SVG_items = 5000` — segments. Past that no file is produced. **[master]** the check sits in
  the output path and the file is silently skipped; **[degenerate_cases]** option validation
  reports it and clears the file name: `Too many segments for SVG output, file will not be
  created.`
- `max_SVG_points = 150000` — intersection points **per algorithm**. **[degenerate_cases]** these
  are the *first* 150 000 in discovery order, so a truncated replay is still a true prefix.

## [degenerate_cases] The player

The page opens in **overview**: all points of all algorithms at once. Any player control leaves
the overview and shows one algorithm, with the points it has found so far in its colour. The last
found point is marked with a large translucent red dot, and the status line reads, for example,
`#1966: 30 × 132 at (0.387655, 0.707782)`: the step number, the two segments, and the point.

| Button (hover for a hint) | Key | Action |
|---|---|---|
| to start | Home | back to the start |
| step back / forward | ← / → | one intersection back / forward |
| play / pause | Space | play / pause |
| to end | End | jump to the end |
| `−` / `+` next to the speed | `[` / `]` | slower / faster: 1, 2, 5, 10 … 100 000 points per second |
| slider, `k / K` | | position in the current algorithm's sequence |
| `«` / `»`, algorithm name | P / N | previous / next algorithm; the replay starts from zero |
| `all algs` | A | toggle the overview |
| `highlight` | H | draw the current pair's two segments in red; off by default, because with a few hundred segments at speed it only flickers |
| `−` / `+` / `fit` | − / + / 0 | zoom out / in / show everything |

Beyond the buttons, the mouse wheel zooms towards the cursor, dragging pans, and a double click
fits the picture back to the window. Zoom and pan work by changing the `viewBox`, and the overview
and the replay share the same view.

The initial speed is chosen so that a whole sequence plays in about 15 seconds; a sequence of
30 000 points starts at 2 000 per second.

### What the orders look like

- [Trivial](Trivial-algorithm) goes **segment by segment**: all intersections of segment 0, then
  those of segment 1 with the later ones, and so on. The dots appear strung along one segment at a
  time, all over the picture.
- [Simple plane sweep](Simple-plane-sweep) moves from left to right over the **left endpoints**.
  When a segment starts, it is checked against every segment active at that moment, and all those
  intersections are reported at once, wherever they lie. The dots appear strung along the new
  segment, often far ahead of the sweep line.
- The Balaban algorithms, [suboptimal](Suboptimal-algorithm) and [optimal](Optimal-algorithm), also
  advance from left to right, as a **front** of filled-in stripes. Some dots run ahead of the front
  along segments that start in the current stripe: when such a segment is inserted, its
  intersections with the ancestor staircases are found straight away (see
  [InsDel and bubbling up](InsDel-and-bubbling-up)).
- [Suboptimal, parallel](Suboptimal-parallel) is shown **stripe by stripe**: each thread
  registers into its own registrator, and `combine_reg_data` concatenates them — the master
  thread's stripe first, then the workers' stripes one after another. Inside a stripe the order is the real
  one; the interleaving in time between threads is not recorded. The status line says so for this
  algorithm.

### Colours

| Algorithm (`-a`) | colour |
|---|---|
| [Trivial](Trivial-algorithm) (1) | purple `#8e44ad` |
| [Simple plane sweep](Simple-plane-sweep) (2) | brown `#6d4c41` |
| [Suboptimal / fast](Suboptimal-algorithm) (4) | orange `#e67e22` |
| [Optimal](Optimal-algorithm) (8) | teal `#16a085` |
| [Suboptimal, parallel](Suboptimal-parallel) (16) | blue `#1f5fbf` |
| [Bounding rectangles](Rectangles-algorithm) (32) | olive `#7f8c00` |

Red is reserved for the current point and the highlighted pair. The segments are all drawn as the
same thin grey-blue hairlines (`vector-effect: non-scaling-stroke`), whatever their type.

### The overview

In the overview every algorithm's points are drawn as dots of a different size, the first
selected algorithm (lowest `-a` bit) smallest, and **the largest are drawn first**, so the
smallest end up on top: a bullseye means agreement. The dot radius is
`0.001 · max(width, height) · (1 + 0.4·j)`, where `j` is the algorithm's position among the
selected ones and the width and height are those of the original `viewBox`. For data in the unit
square that gives radii from 0.001 up, as in the old picture.

The dots are in **data units**, so they grow as you zoom in. At the default scale a dense picture
is a solid carpet; zoom in 10–15× and the rings come apart. In the replay the dots are the other way
round: a fixed 5 pixels at every zoom. The status line of the overview is a legend: each
algorithm's colour, name and number of points, so a disagreement in count is visible without
zooming at all.

### Integer segments

With integer segments (`-si`) only the segments are drawn, and the page says `No intersection
points in this file`. This is by design, not an omission: the integer collection registers
**pairs**, not points, because the intersection point of two integer segments is in general not an
integer point (see [Intersection registrars](Intersection-registrars)). `write_SVG` closes the
`<svg>` right after the segments instead of running the algorithms for nothing. Showing the points
would take a separate step that computes each one from its pair at drawing time.

### How the file is built

```
template up to <!--inserthere-->
<svg viewBox=... transform='scale(1, -1)'> segments </svg>
<script>SI_add(4,'fast',[x,y,s1,s2, x,y,s1,s2, ...]);</script>     one line per algorithm
...
rest of the template
```

`PairAndPointRegistrator::write_SVG` writes the points as a flat JavaScript array, in the order
they sit in the registrator, which is the order they were registered. The name comes from
`alg_names` in `utils.h`. On load the page:

- moves the `scale(1, -1)` flip from the `<svg>` into an inner `<g>`, so that zooming works in
  plain `viewBox` coordinates;
- draws the points as zero-length path segments with round caps (`M x y h0`), grouped into paths
  of 1 000 points. Jumping to the end of a 150 000-point sequence therefore creates 150 paths, not
  150 000 elements.

Segment elements keep their ids — `seg12`, or `arc12` for arcs — which is how the page finds the
two segments of the current pair to highlight.

### The template, `svg_player.html`

The page lives in its own file, `svg_player.html`, next to `seg_int.cpp`. The file is a C++ raw
string literal: it starts with `R"WYX(` and ends with `)WYX"`, so `seg_int.cpp` simply includes it:

```cpp
const char* STYLE_temlate =
#include "svg_player.html"
;
```

The same file **opens in a browser directly**, which is the point: it is how the player is
debugged. With no data in the page it generates a demo: 40 random segments, with their
intersections in two orders. The two delimiters then show up as stray text, and the first thing the
script does is remove them. Three constraints come with this arrangement:

- **size** — MSVC limits one string literal to 16 380 bytes (error C2026). The file is about
  10 KB now; past the limit it would have to be split into several literals;
- **ASCII only** — so that the source encoding MSVC assumes cannot damage it. Symbols are written
  as HTML entities or `\u` escapes;
- the marker `<!--inserthere-->` must occur in the file **exactly once**, in the view container,
  because `WriteSvgHtml` inserts at the first occurrence; so even the comments avoid spelling it
  out.

## [master] The static picture

In `master` the page is a plain picture. Segments are `<line>` or `<path>` elements, classed by
segment type: `line1` cadetblue, `line2` darkblue, `edge` black, `arc` teal. Intersections are one
`<circle>` per registered pair, classed by the algorithm that found it:

| Algorithm | class | radius | fill |
|---|---|---|---|
| [Trivial](Trivial-algorithm) | `triv` | 0.0010 | purple |
| [Simple plane sweep](Simple-plane-sweep) | `ssw` | 0.0016 | sandybrown |
| [Suboptimal / fast](Suboptimal-algorithm) | `fast` | 0.0020 | orange |
| [Optimal](Optimal-algorithm) | `optimal` | 0.0024 | khaki |
| [Suboptimal, parallel](Suboptimal-parallel) | `parallel` | 0.0028 | darkorange |
| [Suboptimal, smaller memory](Suboptimal-with-smaller-memory-usage) | `mem_save` | 0.0032 | salmon |
| anything else | `algorithm` | 0.001 | gold |

The radii grow down the list, and the drawing loop deliberately runs **backwards** through
`alg_list`:

```cpp
for (int4 a = sizeof(alg_list) / sizeof(alg_list[0]) - 1; a > -1; --a)
  if (algs & alg_list[a]) { ... reg.write_SVG(alg, SVG_stream); }
```

so the largest circles are laid down first and the smallest end up on top. That is what makes a
bullseye mean agreement.

Every element also carries an id, which is how you get from a dot back to the data:

- `seg12` — segment number 12;
- `f12_37` — the intersection of segments 12 and 37 as found by the fast algorithm. The letter is
  the algorithm: `t` trivial, `s` simple sweep, `f` fast, `o` optimal, `p` parallel, `m` mem_save,
  `a` other.

So a suspicious point can be identified by clicking it in the browser's inspector, and a suspicious
pair can be found by searching the file for its id.

The lines use `stroke-width: 0.001` in user units, chosen for a picture whose `viewBox` is roughly
the unit square, so they thicken as you zoom. The picture is drawn in screen orientation, `Y`
downwards; **[degenerate_cases]** flips it so that `Y` grows upwards, so pictures of the same data
from the two branches are mirror images of each other.

### Zooming: one event, two actions

There are no buttons. The page has a single handler, on `ondblclick`, and since it has to cover
both zooming in and zooming out, the two share it by **cycling**:

```js
var state=1;
var dir=1;
var zoom=function(){
svg=document.getElementsByTagName('svg')[0];
mul=1.25;
if(dir<0) {mul=0.8;}
var h=parseFloat(svg.getAttribute('height'));
svg.setAttribute('height',h*mul+'%');
var w=parseFloat(svg.getAttribute('width'));
svg.setAttribute('width',w*mul+'%');
state+=dir;
if(state>=8){dir=-1;}
if(state<=1){dir=1;}
}
```

The `<svg>` element's `width` and `height` are percentages starting at `100%`, so each double-click
rescales the element and the page scrolls around it; the `viewBox` is untouched. `state` walks
from 1 up to 8 and back down, so **seven double-clicks zoom in**, to 1.25⁷ ≈ 4.8×, the next seven
zoom out, and the cycle repeats every fourteen. The two factors are reciprocal — 1.25 · 0.8 = 1 —
so a full cycle returns the picture to its original size.

This was deliberately minimal: for a debugging picture, buttons were not worth building. It is what
`degenerate_cases` used too, before the player replaced it.

## Where the code is

| Concern | Where |
|---|---|
| HTML page | **[master]** `STYLE_temlate` in `seg_int.cpp`; **[degenerate_cases]** `svg_player.html`, included into `STYLE_temlate` |
| Assembling the file | `WriteSvgHtml` — `seg_int.cpp`: the template up to `<!--inserthere-->`, then what `write_SVG` produced, then the rest of the template. **[master]** writes `</svg>` here; **[degenerate_cases]** `write_SVG` closes it itself |
| Choosing what to draw | `write_SVG` — `test_coll.cpp` |
| The `<svg>` element and the segments | `coll_to_SVG` in each collection; `TLineSegment1/2::write_SVG`, `TArcSegment::write_SVG` — `segments.h`; `CGraphSegmentCollection::coll_to_SVG` writes its edges itself |
| **[degenerate_cases]** integer segments | `TIntegerSegment::write_SVG` — `segments.h` |
| The intersections | `PairAndPointRegistrator::write_SVG` — `registrator.h`: **[master]** circles, **[degenerate_cases]** the `SI_add(...)` data, reached through `CRegistratorFactory::write_SVG`, which forwards to the main registrator |
| Limits | `max_SVG_items`, `max_SVG_points` — `utils.h` |

## Rough edges

Small and harmless, but worth knowing:

- **[master]** anything the registrator's `switch` does not know comes out as class `algorithm`,
  which falls back to gold at radius 0.001, the same radius as `.triv`.
- **[degenerate_cases]** the segment classes (`line1`, `line2`, `edge`, `arc`, `int_line`) are still
  written, but the player has no rules for them. `TIntegerSegment::write_SVG` also takes a `type`
  argument that appends its value to the class name (`int_line1`, `int_line2`, …). Nothing passes
  a non-zero value; it is a hook left for debugging.
- **[degenerate_cases]** the copy scripts `cl2cpp.bat` / `cpp2cl.bat` move `*.h`, `*.cpp` and `*.md`;
  `svg_player.html` needs a line of its own, or the project will build with a stale page.

## See also

- [Command line](Command-line) — `-f` among the other options
- [Intersection registrars](Intersection-registrars) — `TrueRegistrator`, the one that stores points
- [Suboptimal algorithm](Suboptimal-algorithm) — what the Balaban orders are made of
- [Usage](Usage) — calling the library from your own code
- [Degenerate cases](Degenerate-cases) — the integer pipeline and `crd_scaler`
- [Branches](Branches)
