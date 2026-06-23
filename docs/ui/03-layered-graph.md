# LayeredGraph — the generic SVG node-graph widget

`LayeredGraph` is a self-contained, data-driven SVG widget that draws nodes in
ordered left-to-right columns ("layers") with directed edges between them. It is
**not** ECharts or any charting library — it is hand-rolled SVG built with
Mithril vnodes, so it can own its own zoom/pan, hit-testing, focus behaviour and
diff styling exactly as a graph view needs. Crucially it knows *nothing* about
processes, oom-adj or bindings: like `DataGrid` is fed `data` + `schema`, this
widget is fed `nodes` / `edges` / `layerLabels` and reports selection back via
callbacks. The Process State adapter
([process_graph.ts](04-process-graph-adapter.md)) is what supplies that generic
model.

**The widget lives in the shared chart library, not the plugin.** Its source is
`ui/src/components/widgets/charts_svg/layered_graph.ts`, alongside its
co-located stylesheet `layered_graph.scss`, following the `charts_svg`
convention (a `ClassComponent` with a `readonly` Attrs interface, fed data in /
callbacks out). It was moved out of the plugin so any plugin can reuse it; its
CSS classes are correspondingly namespaced `pf-lgraph-*` (not the old plugin
`pf-ps-*`).

## The data model (attrs)

Three small interfaces define everything the widget consumes.

A `GraphNode` (`layered_graph.ts:34`) is an `id`, a short `label` (the widget
truncates it and appends the id), a `layer` index into `layerLabels`, a `fill`
colour, an optional `diff` status and an optional `tooltip` body:

```ts
export interface GraphNode {
  readonly id: number;
  readonly label: string;
  readonly layer: number; // column index into layerLabels (the layer)
  readonly fill: string;
  readonly diff?: GraphDiff;
  readonly tooltip?: m.Children;
}
```

A `GraphEdge` (`layered_graph.ts:44`) has a **stable string `id`** (used for
selection/hover identity), `from`/`to` node ids, a `color`, an optional
`dashed`, an optional `diff` of `'added' | 'removed'` (drawn prominently even at
rest), and a tooltip. `GraphDiff` (`layered_graph.ts:32`) is
`'added' | 'removed' | 'changed'`; absent means unchanged and gets no styling.

`LayeredGraphAttrs` (`layered_graph.ts:54`) wires it together: `nodes`, `edges`,
`layerLabels` (column headers left→right), optional `selectedIds` /
`selectedEdgeId`, a caller-supplied `legend`, and the callbacks `onSelect(id,
additive)`, `onEdgeSelect(edgeId)` and `onDeselect()`. The `additive` flag on
`onSelect` is the shift-click signal asking the caller to toggle into a
multi-select.

## Layout: columns, empty-layer skipping, degree-based radius and ordering

Layout is deterministic and recomputed every render — there is no force
simulation. Nodes are bucketed into their `layer` column, clamped to a valid
index (`layered_graph.ts:171`), then **empty layers are dropped** so the drawing
stays compact with no blank gutter columns:

```ts
const activeLayers = cols
  .map((_, i) => i)
  .filter((i) => cols[i].length > 0);
const pos = new Map<number, {x: number; y: number}>();
activeLayers.forEach((b, ci) => {
  cols[b].forEach((id, row) => {
    pos.set(id, {x: left + ci * colW, y: top + row * rowH});
  });
});
```

Columns are `colW = 250` apart; rows are `rowH = 26` tall. **Within each layer,
nodes are ordered by degree descending** (the biggest dots sit at the top of the
column), tie-broken by id for a stable layout (`layered_graph.ts:185`):

```ts
for (const col of cols) {
  col.sort((a, b) => (degree.get(b) ?? 0) - (degree.get(a) ?? 0) || a - b);
}
```

Node **radius is degree-based** too: the widget counts in+out edges per node and
grows the circle so hubs read as big dots the instant the graph opens, before
any edges are drawn (`layered_graph.ts:204`):

```ts
const radiusOf = (id: number) =>
  r + Math.min(8, Math.sqrt(degree.get(id) ?? 0) * 1.7);
```

The `sqrt` curve with an `8px` cap keeps a 50-edge hub from dwarfing everything.
Edges are cubic Béziers whose endpoints start/end *on the node rim* (offset by
`radiusOf`) with control points at the horizontal midpoint, giving smooth
left-to-right flow (`layered_graph.ts:228`).

## Zoom / pan via viewBox

All zoom and pan is implemented by mutating the SVG `viewBox`, never by
transforming children. The widget tracks `vb = {x, y, w, h}` plus a
`userAdjusted` flag. While `userAdjusted` is false it **auto-fits to content on
every render**, matching the viewport aspect ratio so content isn't stretched
(`layered_graph.ts:391`):

```ts
if (this.vw > 0 && this.vh > 0) {
  const ar = this.vw / this.vh;
  if (w / h < ar) h = w / ar;
  else w = h * ar;
}
this.vb = {x: -pad, y: -pad, w: w + pad, h: h + pad};
```

`onWheel` (`layered_graph.ts:100`) zooms toward the cursor: it computes the
fractional cursor position in the viewport and rescales `vb` so that point stays
fixed. Wheel-down zooms *out* (`k = 1.12`). The minimum viewBox width is clamped
to `20px` — deliberately tiny — so dense edge bundles can be spread far apart
for individual clicking:

```ts
const nw = Math.max(20, Math.min(this.vb.w * 8, this.vb.w * k));
```

Panning is pointer-based with a click/drag discriminator. `onDown` records the
start but does **not** capture the pointer; `onMove` only promotes to a drag once
the cursor moves ≥4px (`layered_graph.ts:132`), at which point it captures the
pointer and sets `didDrag`. This is why a plain click still reaches a node or
edge — the drag threshold protects selection. Pan is clamped so at least a `60px`
margin of content stays on screen (`layered_graph.ts:147`). The `didDrag` flag is
also why the SVG's `onclick` (which clears selection on empty-space clicks)
ignores the click that *ends* a pan (`layered_graph.ts:465`). The **"Fit"**
button simply sets `userAdjusted = false`, re-arming auto-fit on the next render
(`layered_graph.ts:427`).

## Edges revealed on focus

At rest the graph is intentionally quiet: edges would cross labels and clutter,
so the wiring is drawn two ways. A **super-faint baseline** draws every edge at
`stroke-opacity: 0.08` so the overall shape is hinted (`layered_graph.ts:290`).
On top, **focus edges** are drawn bold (`opacity 0.95`, width `1.4`) only for the
focused node(s) — the hovered node (transient) or the selected node(s) (pinned),
plus a selected edge keeps its source node's edges visible
(`layered_graph.ts:250`). Non-focused, non-neighbour nodes are dimmed to
`opacity:0.25` (`layered_graph.ts:331`) so the focused subgraph stands out.

Diff edges are the exception to "faint at rest": an `added`/`removed` edge is
drawn at `restOpacity = 0.6`, `restWidth = 1.5` in the baseline layer so a diff
is visible *without* hovering (`layered_graph.ts:295`). Node diff styling is
applied through CSS classes selected by `diffCls` — `.pf-lgraph-diff-added`,
`.pf-lgraph-diff-removed`, `.pf-lgraph-diff-changed` (`layered_graph.ts:319`) —
keeping the theme/colour decision in the co-located `layered_graph.scss`.

## Hit-testing: constant-width clickable bands

The precision trick is the **fat transparent hit path**. Each focus edge `<g>`
holds *two* `<path>` elements with the same `d`: a visible coloured stroke, and
an invisible `stroke: transparent; stroke-width: 12` path underneath
(`layered_graph.ts:267`). The hit path carries `vector-effect:
non-scaling-stroke`, so its `12px` band is **constant in screen pixels at every
zoom level**:

```ts
m('path', {
  'd': d,
  'fill': 'none',
  'stroke': 'transparent',
  'stroke-width': 12,
  'vector-effect': 'non-scaling-stroke',
}),
```

The payoff combines with the `20px` minimum viewBox: when many edges converge on
one hub they overlap at normal zoom, but zooming in spreads them geometrically
while each keeps a `12px` screen-width clickable band — so a deep zoom cleanly
*separates* dense edges for precise selection. The visible strokes also carry
`vector-effect: non-scaling-stroke`, so line weight stays crisp at any zoom; the
faint baseline strokes set `pointer-events: none` and delegate hit-testing to
their fat sibling (`layered_graph.ts:312`).

## Stable layer `<g>` structure (anti-flicker)

The SVG children are split into four sibling `<g>` groups so that node count
never changes when focus edges appear/disappear (`layered_graph.ts:493`). If
nodes and focus-edges shared a parent, the unkeyed node vnodes would shift index
as edges came and went, Mithril would recreate the node under the cursor, and the
`onmouseleave`/`onmouseenter` pair would fire spuriously — hover flicker. Keeping
each concern in its own `<g>` makes the node group's child list stable.

```mermaid
graph TD
  svg["svg.pf-lgraph-svg (viewBox = zoom/pan)"]
  svg --> defs["defs → marker #pf-ng-arrow (arrowhead)"]
  svg --> hdr["g.pf-lgraph-layer-headers → column labels"]
  svg --> base["g.pf-lgraph-layer-base → faint baseline + fat hit paths (all edges)"]
  svg --> foc["g.pf-lgraph-layer-edges → bold focus edges (focused nodes only)"]
  svg --> nodes["g.pf-lgraph-layer-nodes → circles + labels (stable child count)"]
```

The arrowhead is a single reusable `<marker id="pf-ng-arrow">` referenced by
`marker-end` on the visible strokes; `fill: context-stroke` makes the arrow
inherit each edge's colour (`layered_graph.ts:487`).

## Tooltip gotcha

The widget shows a `CursorTooltip`
(`ui/src/widgets/cursor_tooltip.ts`) for the hovered node or edge, but only
after `sawPointer` becomes true. `CursorTooltip` reads a module-level mouse
position that is set on the first document `mousemove`; rendering it under a
stationary cursor (e.g. a `mouseenter` fired before any movement) crashes it, so
the widget gates the tooltip on having actually seen pointer movement over the
graph, and suppresses it mid-drag (`layered_graph.ts:406`).

## Extending

To reuse `LayeredGraph` for a different domain, build your own adapter that emits
`GraphNode[]` / `GraphEdge[]` / `layerLabels[]` and translates the
`onSelect`/`onEdgeSelect` callbacks back into your model — see
[the process graph adapter](04-process-graph-adapter.md) for the canonical
example. Nothing in this file references the process-state schema, so the widget
is a genuine, shareable building block in `components/widgets/charts_svg/`.
