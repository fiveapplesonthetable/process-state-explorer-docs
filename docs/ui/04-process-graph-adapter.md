# ProcessGraph — the process-state-to-graph adapter

`ProcessGraph` is the adapter that turns a process-state snapshot (processes
plus their service and content-provider bindings) into the generic model that
[`LayeredGraph`](03-layered-graph.md) renders. It is the **only** place in the UI
that knows about processes, oom-adj importance tiers, and bindings: it loads
binding edges via SQL, diffs them against a baseline, maps everything to
`GraphNode` / `GraphEdge`, and translates the graph's id-based selection
callbacks back into process pids and edge descriptors. Everything below it is
domain-agnostic; everything above it ([the controller](02-controller.md) and
[panel](05-page-and-panel.md)) speaks pids and `EdgeSel`, not SVG.

Source: `ui/src/plugins/com.android.ProcessState/process_graph.ts`. It imports
`LayeredGraph` (and the `GraphNode` / `GraphEdge` types) from the shared chart
library at `ui/src/components/widgets/charts_svg/layered_graph.ts`
(`process_graph.ts:19`), not from inside the plugin.

## Importance tiers → columns

The columns are oom-adj importance buckets, lowest adj (most important) on the
left. The `BUCKETS` array *is* the layout config the graph is driven by — each
entry pairs a column label, a Tableau-10 colour, and the inclusive upper bound on
`oom_score` (`process_graph.ts:81`):

```ts
const BUCKETS: ReadonlyArray<Bucket> = [
  {label: 'persistent', color: '#e15759', maxAdj: -1},
  {label: 'foreground & visible', color: '#59a14f', maxAdj: 100},
  {label: 'perceptible', color: '#4e79a7', maxAdj: 200},
  {label: 'service', color: '#b07aa1', maxAdj: 250},
  {label: 'background', color: '#f28e2b', maxAdj: 899},
  {label: 'cached', color: '#bab0ac', maxAdj: Infinity},
];
function tier(adj: number): number {
  const i = BUCKETS.findIndex((b) => adj <= b.maxAdj);
  return i < 0 ? BUCKETS.length - 1 : i;
}
```

`tier()` is keyed on the numeric **`oom_score`** column and finds the first
bucket whose `maxAdj` the score falls under; the trailing `cached` bucket has
`maxAdj: Infinity` so it is a guaranteed catch-all (the `i < 0` fallback is
defensive). `BUCKET_LABELS` is the `layerLabels` array passed straight to
`LayeredGraph`. For background on what these tiers mean see
[process importance](../02-process-importance-background.md).

## Loading binding edges

Edges are loaded asynchronously from the `_ps_*` views built by
[relations.ts](06-datagrid-enums-views.md). `loadEdgesFor` runs two queries
against a given snapshot id. Service bindings join `_ps_service_binding` to
`_ps_service` within the same snapshot and aggregate the multiple underlying
ConnectionRecords into one client→host edge, carrying the max foreground flag, a
count, and the distinct service names (`process_graph.ts:118`):

```sql
SELECT b.client_pid AS f, s.owning_pid AS t,
       max(b.foreground) AS fg, count(*) AS cnt,
       group_concat(DISTINCT s.name) AS names
FROM _ps_service_binding b
JOIN _ps_service s
  ON s.snapshot_id = b.snapshot_id AND s.service_id = b.service_id
WHERE b.snapshot_id = ${snap} AND b.client_pid != s.owning_pid
GROUP BY b.client_pid, s.owning_pid
```

The `client_pid != owning_pid` filter drops self-bindings (a process bound to its
own service), which would otherwise draw a degenerate edge. The provider query is
structurally identical, joining `_ps_provider_binding` to `_ps_provider` on
`provider_id` and grouping by `authority` (`process_graph.ts:139`):

```sql
SELECT pb.client_pid AS f, p.owning_pid AS t, count(*) AS cnt,
       group_concat(DISTINCT p.authority) AS names
FROM _ps_provider_binding pb
JOIN _ps_provider p
  ON p.snapshot_id = pb.snapshot_id AND p.provider_id = pb.provider_id
WHERE pb.snapshot_id = ${snap} AND pb.client_pid != p.owning_pid
GROUP BY pb.client_pid, p.owning_pid
```

Unlike before, **the provider query returns real rows**: providers and provider
bindings are now carried end to end (proto → importer → `_ps_provider*` views)
and populated from the one-shot `dumpsys activity` path. Provider edges have no
foreground concept, so they are stored with `fg: false`.

## Diffing edges

`load()` (`process_graph.ts:161`) keys off `bindingsQuery` (the current snapshot)
and `diffBaseline`. With no baseline it just stores the current edges. In diff
mode it loads both snapshots, builds key sets, and merges: current-only edges are
tagged `'added'`, edges present in both are left unchanged, and baseline-only
edges are appended tagged `'removed'`:

```ts
const merged: Edge[] = cur.map((e) => ({
  ...e,
  diff: baseKeys.has(edgeKey(e.from, e.to, e.kind))
    ? undefined
    : ('added' as DiffStatus),
}));
for (const e of base) {
  if (!curKeys.has(edgeKey(e.from, e.to, e.kind))) {
    merged.push({...e, diff: 'removed'});
  }
}
```

The identity key is `${from}->${to}:${kind}` (`edgeKey`, `process_graph.ts:70`).
`loadedKey` (`${bindingsQuery}:${diffBaseline}`) guards re-loading so the
queries run only when the snapshot or baseline actually changes
(`process_graph.ts:210`), then `m.redraw()` repaints once results land.

## Mapping to the generic model

`view()` builds the `GraphNode[]` from `attrs.processes`. The display label is
the basename of the process name (`.replace(/^.*\//, '')`), the layer is
`tier(oom_score)`, and crucially the **fill is neutral grey in diff mode** so the
green/amber/red diff rings pop instead of competing with tier colours
(`process_graph.ts:221`):

```ts
fill: attrs.diffBaseline !== undefined ? DIFF_NEUTRAL : BUCKETS[t].color,
diff: attrs.diffNodes?.get(pid),
```

The adapter expects `attrs.processes` to already include baseline-only (removed)
processes so they have a column position — that is the controller's job. Edges
map to `GraphEdge` with colour and dash chosen by precedence: diff colour wins
(`DIFF_ADDED` green / `DIFF_REMOVED` red), else provider blue, else FG red, else
service grey; edges are dashed for providers *and* for removed edges
(`process_graph.ts:235`):

```ts
color:
  e.diff === 'added' ? DIFF_ADDED
  : e.diff === 'removed' ? DIFF_REMOVED
  : e.kind === 'provider' ? EDGE_PROVIDER
  : e.fg ? EDGE_FG
  : EDGE_SERVICE,
dashed: e.kind === 'provider' || e.diff === 'removed',
```

| edge condition | colour | style |
|---|---|---|
| `diff === 'added'` | `#43a047` green | solid |
| `diff === 'removed'` | `#e53935` red | dashed |
| provider | `#4e79a7` blue | dashed |
| foreground service (`fg`) | `#e15759` red | solid |
| plain service | `#bab0ac` grey | solid |

## Selection round-trip: EdgeSel and sameEdge

The graph reports an edge selection as its string id; the adapter resolves that
back to a rich `EdgeSel` for the rest of the UI (`process_graph.ts:25`):

```ts
export interface EdgeSel {
  readonly from: number;
  readonly to: number;
  readonly kind: 'service' | 'provider';
  readonly count: number;
  readonly names: string;
  readonly fg: boolean;
}
export function sameEdge(a: EdgeSel, b: EdgeSel): boolean {
  return a.from === b.from && a.to === b.to && a.kind === b.kind;
}
```

`sameEdge` compares only the identity triple (from/to/kind) — count/names/fg are
payload — so the controller can toggle the same edge off on re-click. In
`onEdgeSelect` the adapter looks up the edge by `edgeKey` and hands the full
descriptor up via `attrs.onEdgeSelect` (`process_graph.ts:286`). The selected
edge is passed *down* to `LayeredGraph` by recomputing the same key from the
`EdgeSel` (`process_graph.ts:277`).

## Legend and tooltips

The legend is caller content the adapter builds inline and hands to the graph;
the widget renders it next to the Fit button. In diff mode it shows
added/changed/removed swatches (the `pf-lgraph-diff-*` classes); otherwise it
builds the service / foreground / provider swatches inline with explicit colours
(`process_graph.ts:259`):

```ts
[
  m('span', {style: `color:${EDGE_SERVICE}`}, '── service'),
  m('span', {style: `color:${EDGE_FG}`}, '── foreground'),
  m('span', {style: `color:${EDGE_PROVIDER}`}, '╌╌ provider'),
]
```

Tooltips surface only what the graph can't show on its own: a node tooltip is the
full process name plus pid; an edge tooltip names the binding kind
(foreground-service vs service vs content-provider) and the `from → to` process
names (`process_graph.ts:190`). Everything else lives in the detail tables that
open on click — see [the page and panel](05-page-and-panel.md).

```mermaid
flowchart LR
  snap["snapshot id (bindingsQuery)"] --> q["loadEdgesFor: _ps_service_binding+_ps_service / _ps_provider_binding+_ps_provider"]
  q --> diff["diff vs baseline → added/removed/unchanged"]
  procs["attrs.processes"] --> nodes["GraphNode[] (tier(oom_score)→layer, grey in diff)"]
  diff --> edges["GraphEdge[] (colour/dash by kind/fg/diff)"]
  nodes --> lg["LayeredGraph (charts_svg)"]
  edges --> lg
  lg -- "onSelect/onEdgeSelect" --> up["pid / EdgeSel to controller"]
```
