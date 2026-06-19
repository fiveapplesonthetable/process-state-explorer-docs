# UI plugin architecture

This page covers the shape of the Process State Explorer's Perfetto UI plugin:
how it registers itself at trace load, the single-controller design that keeps
two surfaces (a light timeline details panel and a full page) in sync, and the
snapshot timeline track that anchors selection. The plugin lives entirely under
`ui/src/plugins/com.android.ProcessState/`. It reads the `_ps_*` SQL views
projected by [`dumpsys_source.ts`](../trace-processor/01-overview.md), not the
intrinsic tables directly.

## The plugin shape

A Perfetto UI plugin is a class implementing `PerfettoPlugin`, declared as the
default export of `index.ts`. The whole plugin is essentially one method,
`onTraceLoad`, that runs once per loaded trace:

```ts
export default class implements PerfettoPlugin {
  static readonly id = PLUGIN_ID; // 'com.android.ProcessState'

  async onTraceLoad(ctx: Trace): Promise<void> {
    if ((await buildProcessState(ctx.engine)) === 0) return;
    // ... register the page, the track and the sidebar item ...
  }
}
```

`onTraceLoad` is `async` and receives a `Trace` (`ctx`), which is the handle to
everything the plugin touches: the SQL `engine`, the `pages` route registry, the
`tracks` registry, the `defaultWorkspace`, the `sidebar`, and `selection` /
`navigate` helpers used later by the controller.

### The activation gate

The very first line is a gate. `buildProcessState(ctx.engine)`
(`ui/src/plugins/com.android.ProcessState/dumpsys_source.ts:99`) creates the
`_ps_*` views and returns the number of process rows available. If that is `0`
— no ActivityManager snapshot and no legacy `android_process_state_*` tables —
`onTraceLoad` returns immediately and **nothing is registered**: no route, no
track, no sidebar entry. The plugin is invisible on traces it can't serve.
Because the views are created as a side effect of the gate, by the time we get
past line 40 the `_ps_snapshot` / `_ps_process` / `_ps_service` / `_ps_binding`
relations already exist for every later query.

### What `onTraceLoad` registers

Past the gate, `onTraceLoad` does four things
(`ui/src/plugins/com.android.ProcessState/index.ts:42`):

1. **Constructs the one controller.** `new ProcessStateController(ctx)` — a
   single instance, captured in a local and shared with both surfaces below.
2. **Registers the page route** `/process_state` via `ctx.pages.registerPage`.
   Its `render(subpage)` returns `m(ProcessStatePage, {controller, subpage})`,
   so the full page is a Mithril component handed the shared controller and the
   optional sub-path (a snapshot id; see the panel's "Open full explorer"
   button).
3. **Registers the timeline track and a workspace node.** The track URI is the
   exported constant `SNAPSHOT_TRACK_URI = '/process_state_snapshots'`. The
   renderer comes from `createProcessStateTrack(ctx, uri, controller)` — again
   passed the same controller. A `TrackNode` is then added to
   `ctx.defaultWorkspace` with `sortOrder: -50` so the "Process state" track
   floats near the top of the timeline.
4. **Adds a sidebar menu item** in the `current_trace` section
   (`text: 'Process state explorer'`, `icon: 'account_tree'`,
   `href: '#!/process_state'`) so the full page is reachable without first
   finding the track.

## The single-controller architecture

The defining design choice is that there is exactly **one**
`ProcessStateController` per trace, and **both** UI surfaces are thin renderers
over it:

- the **timeline details panel** (`ProcessStateDetailsPanel`, opened when you
  click a slice on the snapshot track), and
- the **full page** (`ProcessStatePage`, at `#!/process_state`).

Selection (`selectedPid`, `selectedEdge`), the current `snapshotId`, the diff
state and all loaded SQL rows live on the controller, not on either view. The
payoff is continuity: a node you click in the lightweight timeline panel is
already selected when you press "Open full explorer", because both views read
the same `c.selectedPid`. There is no duplicated state and no module-level
global to keep in sync — the views call controller methods (`select`,
`setSnapshot`, `toggleDiff`, …) that mutate the shared object and call
`m.redraw()`. See [the controller deep-dive](02-controller.md) for the state
fields and methods.

```mermaid
flowchart TD
  subgraph SQL["trace_processor (Wasm)"]
    AM["__intrinsic_android_am_* tables"]
    PS["_ps_* views (dumpsys_source.ts)"]
    AM --> PS
  end

  CTRL["ProcessStateController<br/>(one per trace: selection, snapshotId,<br/>diff state, loaded rows + DataSources)"]
  PS -->|"engine.query"| CTRL

  TRACK["snapshot timeline track<br/>(/process_state_snapshots)"]
  PANEL["ProcessStateDetailsPanel<br/>(light: graph + state card)"]
  ROUTE["page route /process_state"]
  PAGE["ProcessStatePage<br/>(full: scrubber + list + diff)"]

  TRACK -->|"select slice opens"| PANEL
  ROUTE --> PAGE
  CTRL --> PANEL
  CTRL --> PAGE
  PANEL -->|"select / selectEdge"| CTRL
  PAGE -->|"setSnapshot / toggleDiff / select"| CTRL
```

## The snapshot timeline track

The timeline track is built by `createProcessStateTrack`
(`ui/src/plugins/com.android.ProcessState/process_state_track.ts:40`). It is a
standard `SliceTrack.create(...)` fed a `SourceDataset` — one SQL query, one
slice per snapshot:

```sql
SELECT
  s.id AS id,
  s.ts AS ts,
  IFNULL(
    LEAD(s.ts) OVER (ORDER BY s.ts) - s.ts,
    (SELECT end_ts FROM trace_bounds) - s.ts) AS dur,
  0 AS depth,
  UPPER(${REASON_CASE}) || ' (' ||
    (SELECT count(*) FROM _ps_process p WHERE p.snapshot_id = s.id)
    || ')' AS name
FROM _ps_snapshot s
```

Several details matter for anyone extending this:

- **Slice id == snapshot id.** `s.id AS id` makes the slice's event id identical
  to the `_ps_snapshot.id`. That equivalence is load-bearing: the panel's
  `load(sel)` calls `c.ensureLoaded(sel.eventId)` treating the event id as a
  snapshot id, and the page's `backToTimeline()` calls
  `selection.selectTrackEvent(SNAPSHOT_TRACK_URI, this.snapshotId, …)` to
  highlight the matching slice. Selection round-trips both ways with no lookup
  table.
- **Duration via `LEAD()` / `trace_bounds`.** Each slice spans from its capture
  time to the next snapshot's; `LEAD(s.ts) OVER (ORDER BY s.ts) - s.ts` gives
  that gap, and `IFNULL` extends the last snapshot to `end_ts FROM
  trace_bounds`. So every slice is a selectable region representing "this graph
  state was current here", and there are no gaps between snapshots.
- **Slice name = `UPPER(<reason>) (<process count>)`.** `REASON_CASE` is a SQL
  `CASE` generated from the single `OOM_ADJ_REASON` enum in `enums.ts` (so the
  enum isn't copied), mapping `oom_adj_reason` to a label — with reason `0`
  (NONE) read as `snapshot` because a one-shot `dumpsys activity` capture has no
  triggering reason. The process count comes from a correlated subquery over
  `_ps_process`.
- **One reused panel instance.** `createProcessStateTrack` constructs a single
  `ProcessStateDetailsPanel(controller)` and returns it from
  `detailsPanel: () => panel`. Reusing one instance lets Mithril patch the panel
  DOM in place across slice selections rather than tearing it down, and the
  panel reads the shared controller so it always matches the full page.
- **Colour.** `colorizer: (row) => materialColorScheme(row.name)` colours each
  slice deterministically by its name, so snapshots with the same reason share a
  colour on the timeline.

Selecting a slice opens the [details panel](05-page-and-panel.md); from there
"Open full explorer" deep-links into the [full page](05-page-and-panel.md). Both
draw the same [LayeredGraph](03-layered-graph.md) via the
[ProcessGraph adapter](04-process-graph-adapter.md).
