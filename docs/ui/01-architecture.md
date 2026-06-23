# UI plugin architecture

This page covers the shape of the Process State Explorer's Perfetto UI plugin:
how it registers itself at trace load, the single-controller design that keeps
the explorer's state in one place, and the snapshot timeline track that anchors
selection. The plugin lives entirely under
`ui/src/plugins/com.android.ProcessState/`. It reads the `_ps_*` SQL views
projected by [`relations.ts`](../trace-processor/01-overview.md), not the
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
    // ... register the single snapshot track ...
  }
}
```

`onTraceLoad` is `async` and receives a `Trace` (`ctx`), which is the handle to
everything the plugin touches: the SQL `engine`, the `tracks` registry, the
`defaultWorkspace`, and `selection` helpers used later by the controller. There
is **no page route and no sidebar item** — the explorer is panel-only.

### The activation gate

The very first line is a gate. `buildProcessState(ctx.engine)`
(`ui/src/plugins/com.android.ProcessState/relations.ts:57`) creates the
`_ps_*` views and returns the number of process rows available. If that is `0`
— no `ProcessStateSnapshot` data in the trace, or a trace_processor without the
`process_state_importer` plugin — `onTraceLoad` returns immediately and
**nothing is registered**: no track, no workspace node. The plugin is invisible
on traces it can't serve. Because the views are created as a side effect of the
gate, by the time we get past it the `_ps_snapshot` / `_ps_process` /
`_ps_service` / `_ps_service_binding` / `_ps_provider` / `_ps_provider_binding`
relations already exist for every later query.

### What `onTraceLoad` registers

Past the gate, `onTraceLoad` does just two things
(`ui/src/plugins/com.android.ProcessState/index.ts:38`):

1. **Constructs the one controller.** `new ProcessStateController(ctx)` — a
   single instance, captured in a local and handed to the track below.
2. **Registers the timeline track and a workspace node.** The track URI is the
   exported constant `SNAPSHOT_TRACK_URI = '/process_state_snapshots'`. The
   renderer comes from `createProcessStateTrack(ctx, uri, controller)` — passed
   the same controller. A `TrackNode` is then added to `ctx.defaultWorkspace`
   with `sortOrder: -50` so the "Process state" track floats near the top of the
   timeline.

There is no `pages.registerPage`, no `/process_state` route, and no
`sidebar.addMenuItem` call — those were removed when the explorer became
panel-only.

## The single-controller architecture

The defining design choice is that there is exactly **one**
`ProcessStateController` per trace, and the single UI surface — the timeline
details panel — is a thin renderer over it:

- the **timeline details panel** (`ProcessStateDetailsPanel`, opened when you
  click a slice on the snapshot track) *is* the whole explorer.

Selection (`selectedPid`, `selectedEdge`), the current `snapshotId`, the diff
state and all loaded SQL rows live on the controller, not on the view. The
payoff is continuity: clicking a snapshot slice, pressing the next/prev
chevrons, or clicking a node all flow through controller methods (`select`,
`setSnapshot`, `goToSnapshot`, `toggleDiff`, …) that mutate the shared object and
call `m.redraw()`. There is no duplicated state and no module-level global to
keep in sync. See [the controller deep-dive](02-controller.md) for the state
fields and methods.

```mermaid
flowchart TD
  subgraph SQL["trace_processor (Wasm)"]
    AM["__intrinsic_android_process_state_* tables"]
    PS["_ps_* views (relations.ts)"]
    AM --> PS
  end

  CTRL["ProcessStateController<br/>(one per trace: selection, snapshotId,<br/>diff state, loaded rows + DataSources)"]
  PS -->|"engine.query"| CTRL

  TRACK["snapshot timeline track<br/>(/process_state_snapshots)"]
  PANEL["ProcessStateDetailsPanel<br/>(the whole explorer: graph + tabs + diff)"]

  TRACK -->|"select slice opens"| PANEL
  CTRL --> PANEL
  PANEL -->|"select / selectEdge / goToSnapshot"| CTRL
```

## The snapshot timeline track

The timeline track is built by `createProcessStateTrack`
(`ui/src/plugins/com.android.ProcessState/process_state_track.ts:30`). It is a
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
  UPPER(COALESCE(s.reason, 'snapshot')) || ' (' ||
    (SELECT count(*) FROM _ps_process p WHERE p.snapshot_id = s.id)
    || ')' AS name
FROM _ps_snapshot s
```

Several details matter for anyone extending this:

- **Slice id == snapshot id.** `s.id AS id` makes the slice's event id identical
  to the `_ps_snapshot.id`. That equivalence is load-bearing: the panel's
  `load(sel)` calls `c.ensureLoaded(sel.eventId)` treating the event id as a
  snapshot id, and the controller's `goToSnapshot(id)` calls
  `selection.selectTrackEvent(SNAPSHOT_TRACK_URI, id)` to highlight the matching
  slice. Selection round-trips both ways with no lookup table.
- **Duration via `LEAD()` / `trace_bounds`.** Each slice spans from its capture
  time to the next snapshot's; `LEAD(s.ts) OVER (ORDER BY s.ts) - s.ts` gives
  that gap, and `IFNULL` extends the last snapshot to `end_ts FROM
  trace_bounds`. So every slice is a selectable region representing "this graph
  state was current here", and there are no gaps between snapshots.
- **Slice name = `UPPER(<reason>) (<process count>)`.** `s.reason` already
  arrives as a resolved `OomChangeReasonEnum` name string from the importer (no
  enum mapping in the UI). `COALESCE(s.reason, 'snapshot')` reads a NULL reason —
  a one-shot `dumpsys activity` capture has no triggering reason — as `snapshot`,
  upper-cased to `SNAPSHOT`. The process count comes from a correlated subquery
  over `_ps_process`.
- **One reused panel instance.** `createProcessStateTrack` constructs a single
  `ProcessStateDetailsPanel(controller)` and returns it from
  `detailsPanel: () => panel`. Reusing one instance lets Mithril patch the panel
  DOM in place across slice selections rather than tearing it down, and the
  panel reads the shared controller so its selection persists across snapshots.
- **Colour.** `colorizer: (row) => materialColorScheme(row.name)` colours each
  slice deterministically by its name, so snapshots with the same reason share a
  colour on the timeline.

Selecting a slice opens the [details panel](05-page-and-panel.md), which is the
entire explorer; the next/prev chevrons re-select adjacent slices to keep the
timeline highlight in sync. The graph is drawn by the
[LayeredGraph](03-layered-graph.md) widget via the
[ProcessGraph adapter](04-process-graph-adapter.md).
