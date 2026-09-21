# SVG output

> **Branch:** both branches · differences flagged inline  
> **Level:** overview · [branch differences](Branches)

`-fFILE` writes a self-contained HTML file with the segments and the intersections drawn as an SVG
picture:

```
seg_int -a15 -sL -dr -n200 -fC:/tmp/res.htm
```

It is not only a picture. Because **every selected algorithm is run separately and its
intersections are drawn with its own colour and radius**, the file is a visual cross-check between
algorithms: a pair that all of them found appears as a set of nested rings, and a ring without a
centre — or a centre without its outer rings — is a disagreement, at the exact place where it
happened.

## Using it

The picture is produced by **extra runs**, after the benchmark: `write_SVG` builds a fresh
collection, attaches a storing registrator (`TrueRegistrator`) and runs each selected algorithm
again. So `-f` never changes the times that are reported.

Two limits keep the file openable, both in `utils.h`:

- `max_SVG_items = 5000` — segments. Past that no file is produced. **[master]** the check sits in
  the output path and the file is silently skipped; **[degenerate_cases]** option validation
  reports it and clears the file name: `Too many segments for SVG output, file will not be
  created.`
- `max_SVG_points = 150000` — intersection points **per algorithm**.

## Reading the picture

Segments are `<line>` or `<path>` elements, classed by segment type: `line1` cadetblue, `line2`
darkblue, `edge` black, `arc` teal, and **[degenerate_cases]** `int_line` green.

Intersections are one `<circle>` per registered pair, classed by the algorithm that found it:

| Algorithm | class | radius | fill |
|---|---|---|---|
| [Trivial](Trivial-algorithm) | `triv` | 0.0010 | purple |
| [Simple plane sweep](Simple-plane-sweep) | `ssw` | 0.0016 | sandybrown |
| [Suboptimal / fast](Suboptimal-algorithm) | `fast` | 0.0020 | orange |
| [Optimal](Optimal-algorithm) | `optimal` | 0.0024 | khaki |
| [Suboptimal, parallel](Suboptimal-parallel) | `parallel` | 0.0028 | darkorange |
| [Suboptimal, smaller memory](Suboptimal-with-smaller-memory-usage) **[master]** | `mem_save` | 0.0032 | salmon |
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

## Zooming: one event, two actions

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
rescales the element and the page scrolls around it; the `viewBox` is untouched.

`state` walks from 1 up to 8 and back down, so: **seven double-clicks zoom in**, to
1.25⁷ ≈ 4.8× , the next seven zoom out, and the cycle repeats every fourteen. The two factors are
reciprocal — 1.25 · 0.8 = 1 — so a full cycle returns the picture to its original size.

This is deliberately minimal. Buttons would have meant building two controls for what one event can
carry, which is not worth it for a debugging picture; the cost is that zooming out means clicking
*forward* through the top of the cycle rather than back.

## Stroke width and orientation

Two things changed in `degenerate_cases`, both visible immediately:

**Stroke width.** **[master]** uses `stroke-width: 0.001` — user units, chosen for a picture whose
`viewBox` is roughly the unit square, and therefore thickening in proportion as you zoom.
**[degenerate_cases]** uses

```css
stroke-width: 1px;
vector-effect: non-scaling-stroke;
```

so lines stay hairlines at every zoom level. That matters for the integer collection, whose
`viewBox` is in coordinates multiplied by `crd_scaler` and can span a very large range, where a
fixed 0.001 user units would be invisible.

**Orientation.** **[degenerate_cases]** adds `transform='scale(1, -1)'` to the `<svg>` element, so
`Y` grows upwards as in the mathematical convention. **[master]** draws in screen orientation, `Y`
downwards. Pictures of the same data from the two branches are therefore mirror images of each
other.

## Where the code is

| Concern | Where |
|---|---|
| HTML page, stylesheet, zoom script | `STYLE_temlate` and `to_insert_SVG` — `seg_int.cpp`, both branches |
| Assembling the file | `seg_int.cpp`: the template up to `<!--inserthere-->`, then the SVG body, then `</svg>`, then the remainder of the template |
| Choosing what to draw | `write_SVG` — `test_coll.cpp` |
| The `<svg>` element and the segments | `coll_to_SVG` in each collection; `TLineSegment1/2::write_SVG`, `TArcSegment::write_SVG` — `segments.h`; `CGraphSegmentCollection::coll_to_SVG` writes its edges itself |
| **[degenerate_cases]** integer segments | `TIntegerSegment::write_SVG` — `segments.h` |
| The intersection circles | `PairAndPointRegistrator::write_SVG` — `registrator.h`; **[degenerate_cases]** reached through `CRegistratorFactory::write_SVG`, which forwards to the main registrator |
| Limits | `max_SVG_items`, `max_SVG_points` — `utils.h` |

## Rough edges

Small and harmless, but worth knowing before you trust a colour:

- **[degenerate_cases]** the stylesheet still carries `.mem_save`, although that branch has no
  memory-saving variant.
- **[degenerate_cases]** `-a32` is the [bounding-rectangle algorithm](Rectangles-algorithm), and the
  registrator's `switch` has no case for it, so its points come out as class `algorithm` — which
  has no rule of its own and falls back to gold at radius 0.001, the **same radius** as `.triv`.
  They are still distinguishable by colour, but not by size.
- `TIntegerSegment::write_SVG` takes a `type` argument that appends its value to the class name
  (`int_line1`, `int_line2`, …). Nothing passes a non-zero value and the stylesheet has no rules
  for those names; it is a hook left for debugging.

## See also

- [Command line](Command-line) — `-f` among the other options
- [Intersection registrars](Intersection-registrars) — `TrueRegistrator`, the one that stores points
- [Usage](Usage) — calling the library from your own code
- [Degenerate cases](Degenerate-cases) — the integer pipeline and `crd_scaler`
- [Branches](Branches)
