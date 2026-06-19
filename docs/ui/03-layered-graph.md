# LayeredGraph — the generic SVG node-graph widget

`LayeredGraph` is a self-contained, data-driven SVG widget that draws nodes in
ordered left-to-right columns ("layers") with directed edges between them. It is
**not** ECharts or any charting library — it is hand-rolled SVG built with
Mithril vnodes, so it can own its own zoom/pan, hit-testing, focus behaviour and
diff styling exactly as the explorer needs. Crucially it knows *nothing* about
processes, oom-adj or bindings: like `DataGrid` is fed `data` + `schema`, this
widget is fed `nodes` / `edges` / `layerLabels` and reports selection back via
callbacks. The Process State adapter
([process_graph.ts](04-process-graph-adapter.md)) is what supplies that generic
model.

Source: `ui/src/plugins/com.android.ProcessState/layered_graph.ts`.

## The data model (attrs)

Three small interfaces define everything the widget consumes.

A `GraphNode` (`layered_graph.ts:30`) is an `id`, a short `label` (the widget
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

A `GraphEdge` (`layered_graph.ts:40`) has a **stable string `id`** (used for
selection/hover identity), `from`/`to` node ids, a `color`, an optional
`dashed`, an optional `diff` of `'added' | 'removed'` (drawn prominently even at
rest), and a tooltip. `GraphDiff` (`layered_graph.ts:28`) is
`'added' | 'removed' | 'changed'`; absent means unchanged and gets no styling.

`LayeredGraphAttrs` (`layered_graph.ts:50`) wires it together: `nodes`, `edges`,
`layerLabels` (column headers left→right), optional `selectedIds` /
`selectedEdgeId`, a caller-supplied `legend`, and the callbacks `onSelect(id,
additive)`, `onEdgeSelect(edgeId)` and `onDeselect()`. The `additive` flag on
`onSelect` is the shift-click signal asking the caller to toggle into a
multi-select.

## Layout: columns, empty-layer skipping, degree-based radius

Layout is deterministic and recomputed every render — there is no force
simulation. Nodes are bucketed into their `layer` column, clamped to a valid
index (`layered_graph.ts:167`), then **empty layers are dropped** so the drawing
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

Columns are `colW = 250` apart; rows are `rowH = 26` tall. Node **radius is
degree-based**: the widget counts in+out edges per node and grows the circle so
hubs read as big dots the instant the graph opens, before any edges are drawn
(`layered_graph.ts:187`):

```ts
const radiusOf = (id: number) =>
  r + Math.min(8, Math.sqrt(degree.get(id) ?? 0) * 1.7);
```

The `sqrt` curve with an `8px` cap keeps a 50-edge hub from dwarfing everything.
Edges are cubic Béziers whose endpoints start/end *on the node rim* (offset by
`radiusOf`) with control points at the horizontal midpoint, giving smooth
left-to-right flow (`layered_graph.ts:216`).

## Zoom / pan via viewBox

All zoom and pan is implemented by mutating the SVG `viewBox`, never by
transforming children. The widget tracks `vb = {x, y, w, h}` plus a
`userAdjusted` flag. While `userAdjusted` is false it **auto-fits to content on
every render**, matching the viewport aspect ratio so content isn't stretched
(`layered_graph.ts:377`):

```ts
if (this.vw > 0 && this.vh > 0) {
  const ar = this.vw / this.vh;
  if (w / h < ar) h = w / ar;
  else w = h * ar;
}
this.vb = {x: -pad, y: -pad, w: w + pad, h: h + pad};
```

`onWheel` (`layered_graph.ts:96`) zooms toward the cursor: it computes the
fractional cursor position in the viewport and rescales `vb` so that point stays
fixed. Wheel-down zooms *out* (`k = 1.12`). The minimum viewBox width is clamped
to `20px` — deliberately tiny — so dense edge bundles can be spread far apart
for individual clicking:

```ts
const nw = Math.max(20, Math.min(this.vb.w * 8, this.vb.w * k));
```

Panning is pointer-based with a click/drag discriminator. `onDown` records the
start but does **not** capture the pointer; `onMove` only promotes to a drag once
the cursor moves ≥4px (`layered_graph.ts:133`), at which point it captures the
pointer and sets `didDrag`. This is why a plain click still reaches a node or
edge — the drag threshold protects selection. Pan is clamped so at least a `60px`
margin of content stays on screen (`layered_graph.ts:143`). The `didDrag` flag is
also why the SVG's `onclick` (which clears selection on empty-space clicks)
ignores the click that *ends* a pan (`layered_graph.ts:451`). The **"Fit"**
button simply sets `userAdjusted = false`, re-arming auto-fit on the next render
(`layered_graph.ts:415`).

## Edges revealed on focus

At rest the graph is intentionally quiet: edges would cross labels and clutter,
so the wiring is drawn two ways. A **super-faint baseline** draws every edge at
`stroke-opacity: 0.08` so the overall shape is hinted (`layered_graph.ts:278`).
On top, **focus edges** are drawn bold (`opacity 0.95`, width `1.4`) only for the
focused node(s) — the hovered node (transient) or the selected node(s) (pinned),
plus a selected edge keeps its source node's edges visible
(`layered_graph.ts:207`). Non-focused, non-neighbour nodes are dimmed to
`opacity:0.25` (`layered_graph.ts:319`) so the focused subgraph stands out.

Diff edges are the exception to "faint at rest": an `added`/`removed` edge is
drawn at `restOpacity = 0.6`, `restWidth = 1.5` in the baseline layer so a diff
is visible *without* hovering (`layered_graph.ts:283`). Node diff styling is
applied through CSS classes selected by `diffCls` — `.pf-ps-diff-added`,
`.pf-ps-diff-removed`, `.pf-ps-diff-changed` (`layered_graph.ts:307`) — keeping
the theme/colour decision in the stylesheet.

## Hit-testing: constant-width clickable bands

The precision trick is the **fat transparent hit path**. Each edge `<g>` holds
*two* `<path>` elements with the same `d`: a visible coloured stroke, and an
invisible `stroke: transparent; stroke-width: 12` path underneath
(`layered_graph.ts:248`). The hit path carries `vector-effect:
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
*separates* dense edges for precise selection. The faint baseline strokes set
`pointer-events: none` and delegate hit-testing to their fat sibling
(`layered_graph.ts:300`).

## Stable layer `<g>` structure (anti-flicker)

The SVG children are split into four sibling `<g>` groups so that node count
never changes when focus edges appear/disappear (`layered_graph.ts:479`). If
nodes and focus-edges shared a parent, the unkeyed node vnodes would shift index
as edges came and went, Mithril would recreate the node under the cursor, and the
`onmouseleave`/`onmouseenter` pair would fire spuriously — hover flicker. Keeping
each concern in its own `<g>` makes the node group's child list stable.

```mermaid
graph TD
  svg["svg.pf-ps-svg (viewBox = zoom/pan)"]
  svg --> defs["defs → marker #pf-ng-arrow (arrowhead)"]
  svg --> hdr["g.pf-ps-layer-headers → column labels"]
  svg --> base["g.pf-ps-layer-base → faint baseline + fat hit paths (all edges)"]
  svg --> foc["g.pf-ps-layer-edges → bold focus edges (focused nodes only)"]
  svg --> nodes["g.pf-ps-layer-nodes → circles + labels (stable child count)"]
```

The arrowhead is a single reusable `<marker id="pf-ng-arrow">` referenced by
`marker-end` on the visible strokes; `fill: context-stroke` makes the arrow
inherit each edge's colour (`layered_graph.ts:461`).

## Tooltip gotcha

The widget shows a [`CursorTooltip`](../../../ui/src/widgets/cursor_tooltip.ts)
for the hovered node or edge, but only after `sawPointer` becomes true.
`CursorTooltip` reads a module-level mouse position that is set on the first
document `mousemove`; rendering it under a stationary cursor (e.g. a `mouseenter`
fired before any movement) crashes it, so the widget gates the tooltip on having
actually seen pointer movement over the graph, and suppresses it mid-drag
(`layered_graph.ts:392`).

## Extending

To reuse `LayeredGraph` for a different domain, build your own adapter that emits
`GraphNode[]` / `GraphEdge[]` / `layerLabels[]` and translates the
`onSelect`/`onEdgeSelect` callbacks back into your model — see
[the process graph adapter](04-process-graph-adapter.md) for the canonical
example. Nothing in this file references the AMS schema, so the widget is a
genuine building block.
