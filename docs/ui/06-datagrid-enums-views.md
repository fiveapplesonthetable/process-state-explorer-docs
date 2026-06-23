# The tabular layer — DataGrid helpers and the `_ps_*` views

Alongside the graph, the explorer shows the raw snapshot as sortable,
filterable tables. Two files make that work: `relations.ts` projects the
trace_processor intrinsic tables onto the stable `_ps_*` relations the UI reads,
and `grid_helpers.ts` turns a list of column names into a `DataGrid` schema (with
pid links) and wraps a grid in a card.

**There is no `enums.ts` any more.** The old UI carried hand-maintained enum/flag
maps and an `ENUM_RENDERERS` table to turn raw integer columns into names. That
file was **deleted**: the [`process_state_importer`](../trace-processor/01-overview.md)
now resolves every enum to its name *in the importer* (via the generated
`ProcessStateEnum_Name` / `ProcessCapabilityEnum_Name` / `OomChangeReasonEnum_Name`
helpers), so `proc_state`, `capabilities` and the snapshot `reason` arrive as
display strings. The UI keeps no enum maps and does no enum rendering.

## `relations.ts` — projecting intrinsics onto `_ps_*`

The data behind `dumpsys activity` arrives as a `TracePacket` extension
(`process_state_snapshot`, field 1002) decoded by the
[`process_state_importer`](../trace-processor/01-overview.md) plugin into the six
`__intrinsic_android_process_state_*` tables. `relations.ts` is a *thin
projection* of those typed tables onto the `_ps_*` relations the explorer reads,
so the graph/table/details UX renders with no args-table pivot. It is a plain
rename projection with **no enum logic of its own** — the enum fields are already
resolved name strings.

Each `ProcessStateSnapshot` packet is one row in `_ps_snapshot`; its id keys the
process/service/binding/provider rows. The snapshot view selects `id`, `ts` and
the already-resolved `reason` string (`relations.ts:26`):

```sql
CREATE PERFETTO VIEW _ps_snapshot AS
 SELECT id, ts, reason
 FROM __intrinsic_android_process_state_snapshot
```

The process view passes the importer's columns through directly — no renames
beyond the table source (`relations.ts:30`):

```sql
CREATE PERFETTO VIEW _ps_process AS
 SELECT snapshot_id, pid, uid, name, oom_score, proc_state, capabilities,
        persistent, adj_source_pid
 FROM __intrinsic_android_process_state_process
```

`oom_score` (the numeric oom-adj), `proc_state` (a `ProcessStateEnum` *name* like
`BOUND_FOREGROUND_SERVICE`) and `capabilities` (a `ProcessCapabilityEnum` *name*
mask like `FOREGROUND_CAMERA | FOREGROUND_MICROPHONE`) are exactly the columns the
graph, list and state card read. Services expose `svc_id AS service_id` and the
new `name` column; the service-binding view exposes `foreground`
(`relations.ts:35`). **All backward-compatibility is gone** — there is no longer
any legacy `android_process_state_*` alias path, no `WHERE 0` placeholder views,
and no device-state columns declared as `0`/`NULL`.

Providers and provider bindings are **real, populated relations** now
(`relations.ts:43`):

```sql
CREATE PERFETTO VIEW _ps_provider AS
 SELECT snapshot_id, provider_id, owning_pid, authority
 FROM __intrinsic_android_process_state_provider

CREATE PERFETTO VIEW _ps_provider_binding AS
 SELECT snapshot_id, provider_id, client_pid, stable
 FROM __intrinsic_android_process_state_provider_binding
```

`buildProcessState(engine)` (`relations.ts:57`) is the activation gate. It runs
the `SETUP_SQL` views inside a `try/catch`; if the intrinsic tables don't exist
(a trace_processor without the `process_state_importer` plugin), it returns `0`
and the plugin stays inactive. On success it counts `_ps_process` and returns
that row count; `0` means no process-state data and the plugin should not
activate.

### Intrinsic → `_ps_*` → UI column map

| intrinsic column | `_ps_*` view column | UI use |
|---|---|---|
| `…_snapshot.id` | `_ps_snapshot.id` | snapshot key / timeline nav |
| `…_snapshot.reason` | `_ps_snapshot.reason` | `OomChangeReasonEnum` name in title / slice |
| `…_process.name` | `_ps_process.name` | node label / grid |
| `…_process.oom_score` | `_ps_process.oom_score` | graph tier (column) + state card |
| `…_process.proc_state` | `_ps_process.proc_state` | `ProcessStateEnum` name (string) |
| `…_process.capabilities` | `_ps_process.capabilities` | `ProcessCapabilityEnum` name mask (string) |
| `…_process.adj_source_pid` | `_ps_process.adj_source_pid` | "why alive" pid link |
| `…_service.svc_id` | `_ps_service.service_id` | binding join key |
| `…_service.owning_pid` | `_ps_service.owning_pid` | edge target (host) |
| `…_service.name` | `_ps_service.name` | edge name / grid |
| `…_service_binding.foreground` | `_ps_service_binding.foreground` | FG-edge colour / `max()` agg |
| `…_service_binding.client_pid` | `_ps_service_binding.client_pid` | edge source (client) |
| `…_provider.authority` | `_ps_provider.authority` | provider edge name |
| `…_provider.owning_pid` | `_ps_provider.owning_pid` | provider edge target |
| `…_provider_binding.client_pid` | `_ps_provider_binding.client_pid` | provider edge source |
| `…_provider_binding.stable` | `_ps_provider_binding.stable` | provider-binding column |

(`…` abbreviates `__intrinsic_android_process_state`.)

## `grid_helpers.ts` — schemas and cards

`gridSchema(columns, onPidClick?, renderers?)` (`grid_helpers.ts:26`) builds a
`DataGrid` `SchemaRegistry` with one column per field. Its `cellRenderer`
resolution order is the key design point (`grid_helpers.ts:52`): a
caller-supplied per-column renderer first (e.g. the diff
[`deltaRenderer`](05-page-and-panel.md)), then a pid-link renderer for pid-like
columns, else the raw value. **There is no `ENUM_RENDERERS` step** — enum columns
already arrive as resolved name strings from the importer, so there is nothing to
map. A column is "pid-like" if it is one of `pid`, `client_pid`, `server_pid`,
`owning_pid`, `source_pid`, `host_pid` (`grid_helpers.ts:39`). Pid cells render
as links that drive selection via `onPidClick`, with `0`/null shown as an em-dash
because 0 means "no process" (a global/system event), not a navigable pid:

```ts
(value) =>
  value === null || value === undefined || Number(value) === 0
    ? '—'
    : m('a.pf-ps-link', {onclick: () => onPidClick(Number(value))}, String(value))
```

Caller renderers receive both the value *and* the row, so a renderer can read
sibling fields if needed — though the diff renderer doesn't, since the delta is
encoded in the cell value itself.

`gridCard(title, cols, rows, ds, onPid)` (`grid_helpers.ts:71`) wraps a grid in a
labelled card, or shows a "— none —" placeholder when empty. It deliberately uses
the **controlled `columns` prop, not `initialColumns`**: `DataGrid` reads
`initialColumns` only once at init, so a reused instance would keep a previous
card's columns; `columns` makes the grid reflect the current columns every
render. The comment also notes this avoids needing a per-card Mithril `key`,
which would clash with the unkeyed siblings in the panel and crash with "vnodes
must either all/none have keys".

```mermaid
flowchart LR
  intr["__intrinsic_android_process_state_*<br/>(enum fields already resolved to names)"] --> views["relations.ts: _ps_* views"]
  views --> grid["grid_helpers.ts: gridSchema/gridCard"]
  grid --> ui["DataGrid cells (display strings; pid links; optional delta)"]
```
