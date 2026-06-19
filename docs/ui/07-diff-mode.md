# Diff mode

Diff mode answers "what changed between two snapshots?" — it highlights
processes that were added, removed, or had a key field change, and edges that
appeared or disappeared. This page traces it end to end: how the
[controller](02-controller.md) computes the diff and rewrites cells in place, how
removed processes become graph "ghosts", how the graph diffs edges, the neutral
node coloring, the two baseline modes, and the humanization of enum deltas.

## Turning it on

The **Diff** button on the page bar calls `toggleDiff()`
(`process_state_controller.ts:213`), which flips `diffOn`. When diff is enabled
and the baseline is in follow mode, it resets `baselineId =
prevSnapshotId(snapshotId)` so the default comparison is against the immediately
preceding snapshot. Both surfaces gate diff on having at least two snapshots
(`n >= 2`), and the page only passes diff props to the graph while `c.diffOn` is
true.

## Computing the diff: `refreshDiff`

`refreshDiff(token)` (`process_state_controller.ts:260`) is the heart of it. With
diff off (or no baseline) it short-circuits: `diffNodes` is emptied,
`graphProcesses` aliases `processes`, and `procDs` wraps the plain rows. With
diff on it queries the baseline snapshot's processes
(`_ps_process WHERE snapshot_id = baselineId`), re-checks the
[`loadToken`](02-controller.md), and indexes both snapshots by pid:

```ts
const baseByPid = new Map(base.map((r) => [Number(r['pid']), r]));
const curByPid  = new Map(this.processes.map((r) => [Number(r['pid']), r]));
```

It then builds two things in one pass over the current processes plus one pass
over the baseline:

- **`diffNodes: Map<pid, DiffStatus>`** — a pid is `'added'` if absent from the
  baseline, `'changed'` if any `DIFF_COLS` field differs, and `'removed'` if it
  was in the baseline but not the current snapshot.
- **`listRows`** — the rows the process-list grid renders.

`DIFF_COLS = ['cur_adj', 'adj_type', 'cur_proc_state']`
(`process_state_controller.ts:36`) are the fields a diff watches.

### Cells rewritten in place

The process list always shows the **current** snapshot. To surface a change
without a side-channel diff map, `refreshDiff` rewrites the changed cell's *value*
to an `"old → new"` string:

```ts
const out: Row = {...r};
let changed = false;
for (const col of DIFF_COLS) {
  if (String(b[col] ?? '') !== String(r[col] ?? '')) {
    out[col] = this.deltaText(col, b[col], r[col]);
    changed = true;
  }
}
if (changed) nodes.set(pid, 'changed');
listRows.push(out);
```

Encoding the delta in the cell value (rather than tracking it externally) is
deliberate: the DataGrid projects only the visible columns and may sort/page the
rows, so a parallel `(rowId, col) → delta` map would be fragile. A value of
`"500 → 200"` travels with its row through any projection. The matching
[`deltaRenderer`](05-page-and-panel.md) on the page detects the `" → "` marker
and paints the cell amber; everything else renders normally. `procDs` is rebuilt
from `listRows` so the grid picks up the rewritten cells.

### Ghost (removed) processes

A removed process is not in the current snapshot, so it has no list row — it
appears only in the graph. `refreshDiff` collects the baseline-only rows into
`removed` and sets:

```ts
this.graphProcesses = [...this.processes, ...removed];
```

`graphProcesses` (current + removed) is what the graph and all `nameOf` /
`buildStateCard` lookups read, so a removed pid still has a node to draw and a
name to show, while the **process list** (built from `listRows`, current only)
never lists ghosts. This is why the panel/page consistently look the selected
process up in `graphProcesses`, not `processes`.

```mermaid
flowchart LR
  CUR["current processes"] --> RD{refreshDiff}
  BASE["baseline processes<br/>(WHERE snapshot_id = baselineId)"] --> RD
  RD -->|"added / changed / removed"| DN["diffNodes (per-pid)"]
  RD -->|"changed cell → 'old → new'"| LR2["listRows → procDs (grid)"]
  RD -->|"current + removed"| GP["graphProcesses (graph)"]
  DN --> GRAPH["ProcessGraph (rings + edge diff)"]
  GP --> GRAPH
```

## The graph side: edge diff and neutral nodes

The page passes the graph `diffNodes` and `diffBaseline` (the baseline snapshot
id) when diffing (`page.ts:127`). The [`ProcessGraph`](04-process-graph-adapter.md)
adapter (`process_graph.ts`) uses `diffNodes` to draw a colored ring per node —
green for `added`, red for `removed`, amber for `changed` — and, given
`diffBaseline`, loads the baseline's edges too so it can mark each `Edge` with a
`diff` of `'added'` / `'removed'` (green/red), with `DIFF_ADDED = '#43a047'` and
`DIFF_REMOVED = '#e53935'`. `processes` is expected to already include the
removed nodes (that is exactly what `graphProcesses` provides) so removed
processes have a position to draw their ghost at.

A small but important visual choice: in diff mode every node fill is the neutral
grey `DIFF_NEUTRAL = '#c4c4c4'` (`process_graph.ts:102`). Normally nodes are
colored by oom-adj tier (e.g. persistent is red). If those tier colors stayed,
a red "persistent" node would clash with a red "removed" ring. Neutralizing the
fills lets the green/amber/red diff rings — and the green/red diff edges — stand
out as the only colored signal.

## Baseline modes

There are two ways to choose what "before" means, controlled by
`baselineFollowsPrev`:

- **Follow-previous (auto, default).** `baselineFollowsPrev = true`. As you
  scrub, `setSnapshot` resets `baselineId = prevSnapshotId(id)` every time, so
  the diff always answers "what did *this* event change relative to the one just
  before it." This is the natural reading of a snapshot whose `reason` names an
  oom-adj recompute. `followPrevBaseline()` returns to this mode and recomputes
  the baseline from the current snapshot.
- **Pinned.** `setBaseline(id)` sets `baselineFollowsPrev = false` and pins
  `baselineId = id`, giving a cumulative "since snapshot X" diff that stays fixed
  as you scrub forward. The baseline `Select` on the page bar exposes both: a
  `vs previous (auto)` option plus one pinned option per other snapshot.

The follow logic lives in `setSnapshot` (`process_state_controller.ts:144`):

```ts
if (this.baselineFollowsPrev || this.baselineId === id) {
  this.baselineId = this.prevSnapshotId(id);
}
```

The `|| this.baselineId === id` clause is a guard: a pinned baseline must never
equal the current snapshot (which would diff a snapshot against itself), so if
you scrub onto the pinned snapshot the baseline drops to its predecessor for that
step. Each of `toggleDiff`, `followPrevBaseline`, and `setBaseline` ends by
calling `refreshDiff(this.loadToken)` and then redrawing.

## Humanizing the delta

`deltaText(col, oldV, newV)` (`process_state_controller.ts:315`) formats the
`"old → new"` string with human-readable names instead of raw numbers. For
`cur_proc_state` it runs each side through `procStateName` (the enum-name lookup
from `enums.ts`); for the other diffed columns it stringifies, mapping
null/undefined to the empty string. So a process-state change shows as
`"PROCESS_STATE_TOP → PROCESS_STATE_SERVICE"`, never `"2 → 11"`.

The same humanization principle covers the state card: `sourceName(v)`
(`process_state_controller.ts:499`) turns an `adj_source_pid` into `"name
(pid)"`, the bare pid when the name is unknown, or `—` for `0`/null — so the
"why is this process alive" pointer reads as a process, not a number. Both rely
on `graphProcesses`, so even a removed process's name resolves while you're
inspecting a diff. For the enum tables behind `procStateName` and friends, see
[DataGrid, enums and views](06-datagrid-enums-views.md).
