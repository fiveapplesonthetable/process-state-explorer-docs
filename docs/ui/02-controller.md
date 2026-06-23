# The controller

`ProcessStateController`
(`ui/src/plugins/com.android.ProcessState/process_state_controller.ts`) is the
single source of truth for the explorer. Created once per trace
([see architecture](01-architecture.md)) and shared by the timeline details
panel, it holds all selection and view state, owns the SQL that loads a snapshot
and a selected process, and drives redraws. The view never queries the engine
itself; it reads the controller's fields and calls its methods. This page
enumerates that state, walks the key methods, and explains the two patterns that
keep async loading correct: the `loadToken` stale-guard and the
explicit-`m.redraw()` flow.

## State fields

The fields divide into four groups (declared at
`process_state_controller.ts:47`).

**Shared view state / selection:**

| Field | Type | Meaning |
| --- | --- | --- |
| `snapshots` | `ReadonlyArray<SnapshotInfo>` | The snapshot index `{id, ts, reason}`, loaded once, ordered by `ts`. `reason` is an `OomChangeReasonEnum` name string (undefined for a one-shot dumpsys snapshot). |
| `snapshotId` | `number?` | The current snapshot. `undefined` until the first load. |
| `selectedPid` | `number?` | The selected process node, if any. |
| `selectedEdge` | `EdgeSel?` | The selected binding edge, if any. |
| `diffOn` | `boolean` | Whether diff mode is active. |
| `baselineId` | `number?` | The snapshot diffed against. |
| `baselineFollowsPrev` | `boolean` | `true` (default): baseline auto-tracks the previous snapshot; `false`: pinned. |
| `tab` | `'current' \| 'procs'` | Which bottom tab the panel shows. |

**Loaded data for the current snapshot:** `processes` (the rows of
`_ps_process` for `snapshotId`) and `procCols` (its column names);
`graphProcesses` (the union of current rows plus baseline-only "removed" rows in
diff mode — what the graph and list actually draw); `procDs`
(`InMemoryDataSource` for the process-list grid); and `diffNodes`
(`Map<pid, DiffStatus>`).

**Selected-process detail:** `stateRows`/`stateDs` (the state card),
`hostedSvc`/`hostedSvcCols`/`hostedSvcDs`, `hostedProv`/…, and the binding
summaries `outAll`/`outDs` (outgoing), `inAll`/`inDs` (incoming), `selfAll`/
`selfDs` (self-bindings). Each `*Ds` is an `InMemoryDataSource` wrapping the
matching row array so the [DataGrid](06-datagrid-enums-views.md) can page/sort
without re-querying.

**Selected-edge detail:** `edgeRows`/`edgeDs` (the one binding-summary row) and
`edgeNames`/`edgeNamesDs` (the per-service/authority name list).

Two private fields drive the loading discipline: `loadToken` (a monotonic
counter) and `snapshotsLoaded` (so the snapshot list query runs only once).

## The `loadToken` stale-async guard

Every method that issues `await engine.query(...)` and then writes results back
risks a race: the user moves to snapshot B while snapshot A's queries are still
in flight; A's results must not overwrite B's. The fix is a token captured
before the awaits and re-checked after each one:

```ts
async setSnapshot(id: number) {
  this.snapshotId = id;
  // ... reset selection ...
  const token = ++this.loadToken;
  const q = await this.trace.engine.query(`... WHERE snapshot_id = ${id} ...`);
  if (token !== this.loadToken) return;   // a newer load superseded us
  this.procCols = q.columns();
  this.processes = this.rowsOf(q);
  // ...
}
```

`setSnapshot` bumps the token; any in-flight `setSnapshot` / `refreshDiff` /
`loadSelected` from an earlier snapshot sees `token !== this.loadToken` after
its `await` and bails before mutating state. `loadSelected` reads (does **not**
bump) the current token at entry and re-checks it once, after all of its
queries resolve.

## The redraw flow

Mithril only auto-redraws after DOM event handlers, not after an async callback.
So mutations that finish in a promise must redraw explicitly. Synchronous
mutators (`setTab`, `deselect`, `selectEdge`) call `m.redraw()` directly; async
ones either redraw at the end of the awaited method (`setSnapshot` ends with
`m.redraw()`) or in the `.then` of the caller, e.g.
`this.loadSelected(pid).then(() => m.redraw()).catch(...)` in `select`. The
pattern is consistent: do the IO, then force one redraw.

## Methods

**`ensureLoaded(id?)`** — the entry point the panel calls on init/select. On
first call it loads the snapshot index (`SELECT id, ts, reason FROM _ps_snapshot
ORDER BY ts`) into `snapshots` and sets `snapshotsLoaded`; each `reason` is
stored as the resolved name string (or `undefined` when NULL). Then it resolves
the target: the passed `id`, else the current `snapshotId`, else the latest
snapshot. It calls `setSnapshot` only if the target differs from the current
one, or if `processes` is empty (the first load). This makes `ensureLoaded`
idempotent — the panel's `load()` can call it repeatedly without double-loading.

**`goToSnapshot(id)`** — moves to a snapshot **and** highlights its slice on the
timeline so the panel and the timeline selection stay in sync. It calls
`setSnapshot(id)` (fire-and-forget with a `.catch`) and then
`selection.selectTrackEvent(SNAPSHOT_TRACK_URI, id)`. Because `setSnapshot`
updates `snapshotId` synchronously before its first await, the
`selectTrackEvent` re-enters `load()` / `ensureLoaded()` as a no-op (the target
already equals `snapshotId`), so there is no reload loop. This is what the
panel's prev/next chevrons call.

**`setSnapshot(id)`** — the workhorse. Sets `snapshotId`, clears selection and
selected-process data, bumps the token, loads `_ps_process WHERE snapshot_id =
id ORDER BY oom_score` (so the list defaults to most-important first). Then the
**baseline-follow logic**: if `baselineFollowsPrev` (or the pin happens to equal
the new snapshot), it resets `baselineId = prevSnapshotId(id)` — the auto
baseline tracks the new current snapshot's predecessor. Finally `refreshDiff` +
`m.redraw()`.

**`prevSnapshotId(id)`** — finds `id` in the time-ordered `snapshots` and
returns the previous one's id, or `undefined` at the start.

**`reasonOf(id)`** — looks the snapshot up in `snapshots` and returns its
`reason` name string (or `undefined`).

**`select(pid)` / `selectEdge(e)` / `deselect()`** — selection toggles.
`select` deselects if you click the already-selected pid (and resets `tab` to
`procs`), else sets `selectedPid`, switches `tab` to `current`, and runs
`loadSelected`. `selectEdge` toggles via `sameEdge` and builds the edge cards
synchronously. `deselect` clears everything back to the process list.

**`setTab(tab)`** — sets `tab`, redraws.

**`toggleDiff()` / `followPrevBaseline()` / `setBaseline(id)` /
`refreshDiff(token)`** — the diff controls; covered in detail in
[diff mode](07-diff-mode.md). In short, `toggleDiff` flips `diffOn` and resets
the auto baseline; `followPrevBaseline` returns to auto; `setBaseline` pins a
snapshot; all three end by calling `refreshDiff(this.loadToken)` then redrawing.

**`loadSelected(pid)`** — loads everything about one process (see SQL below).

**`buildStateCard(pid)` / `buildEdge(e)` / `nameOf(pid)` / `sourceName(v)` /
`bindRows(...)` / `selfRows(...)` / `rowsOf(q)`** — small builders. `rowsOf`
materializes a query result into plain `Row[]` (iterating every column).
`nameOf` looks up a pid in `graphProcesses` and strips any package path prefix
(`replace(/^.*\//, '')`). `buildStateCard` assembles the property/value rows of
the state card **straight from the process row's string columns** — `oom adj`
from `oom_score`, `proc state` from `proc_state`, `capabilities` from
`capabilities`, `persistent` as `yes`/`no` — with no enum conversion, because
the importer already resolved those to display strings. Its last row is the
**adj source**: `sourceName(adj_source_pid)` returns `"name (pid)"` when the pid
is known, the bare pid otherwise, or `—` for `0`/null — `adj_source_pid` is the
process whose binding most recently raised this one's oom-adj (e.g. a client
binding into it).

Note there are **no enum imports** in the controller. All enum/flag columns
(`proc_state`, `capabilities`, `reason`) arrive as resolved name strings from
the [`process_state_importer`](../trace-processor/01-overview.md), so the
controller treats them as opaque display strings.

## How the selection SQL builds the cards

`loadSelected` fires a batch of queries against the `_ps_*` views, all keyed by
the current `snapshotId` and the selected `pid`. The shape is symmetric across
services and content providers — and **both now return real rows** (providers
are populated end to end from the one-shot dumpsys path):

- **Outgoing bindings** — `_ps_service_binding` joined to `_ps_service`, `WHERE
  b.client_pid = pid AND s.owning_pid != pid`, grouped by `(owning_pid,
  service_id)`, selecting the host pid (`server_pid`), service `name`, a
  `MAX(b.foreground) AS fg` flag, and `COUNT(*) AS n`. The provider variant joins
  `_ps_provider_binding`/`_ps_provider` on `provider_id`, selecting `authority`.
- **Incoming bindings** — the mirror: `WHERE s.owning_pid = pid AND b.client_pid
  != pid`, grouped by client. Provider mirror identical.
- **Self bindings** — `WHERE b.client_pid = pid AND owning_pid = pid` (a process
  binding its own service/provider).
- **Hosted services / providers** — `SELECT * FROM _ps_service` / `_ps_provider
  WHERE owning_pid = pid`.

The summary rows are normalized by `bindRows` / `selfRows` into uniform
`{pid, kind, name, fg, n}` (or `{kind, name, fg, n}` for self) grid rows, where
`kind` distinguishes `'service'` from `'provider'` and `fg` is `'fg'` or `''`
(providers have no foreground flag, so always `''`). The state card itself reads
scalar fields straight off the process row found in `graphProcesses`. The edge
cards (`buildEdge`) are built purely from the `EdgeSel` payload the graph hands
up — `from`/`to`/`count`/`fg` plus the comma-separated `names` split into one
row per service/authority — so clicking an edge needs no query at all.
