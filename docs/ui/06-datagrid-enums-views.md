# The tabular layer — DataGrid helpers, enum renderers, and `_ps_*` views

Alongside the graph, the explorer shows the raw snapshot as sortable,
filterable tables. Three files make that work: `dumpsys_source.ts` projects the
trace_processor intrinsic tables onto the stable `_ps_*` relations the UI reads;
`grid_helpers.ts` turns a list of column names into a `DataGrid` schema (with
pid links) and wraps a grid in a card; and `enums.ts` translates the raw integer
enum/flag columns into human-readable names without ever destroying the queryable
raw value. This page covers all three.

## `dumpsys_source.ts` — projecting intrinsics onto `_ps_*`

The data behind `dumpsys activity` arrives as a `TracePacket` extension
(`activity_manager_state`, field 1002) decoded by the
[`activity_manager_importer`](../trace-processor/01-overview.md) plugin into
`__intrinsic_android_am_*` tables. `dumpsys_source.ts` is a *thin projection* of
those typed tables onto the `_ps_*` relations the explorer reads, so the same
graph/table/details UX renders with no args-table pivot.

Each `ActivityManagerState` packet is one row in `_ps_snapshot`; its 0-based id
keys the process/service/binding rows. The snapshot view also **declares the
device-state columns the dumpsys snapshot doesn't carry** as `0`/`NULL` so
downstream projections resolve and render empty (`dumpsys_source.ts:42`):

```sql
CREATE PERFETTO VIEW _ps_snapshot AS
 SELECT id, ts, COALESCE(reason, 0) AS oom_adj_reason, 0 AS is_awake, 0 AS unlocking,
   0 AS expanded_notification_shade, 0 AS last_memory_level_normal,
   NULL AS top_process_state, NULL AS home_pid, NULL AS heavy_weight_pid,
   NULL AS previous_pid, NULL AS dozing_ui_pid, NULL AS idle_allowlist_appids
 FROM __intrinsic_android_am_snapshot
```

The process view performs the two **proto→view column renames** the rest of the
stack expects, and declares the per-process device-state fields absent from the
snapshot as `NULL` (`dumpsys_source.ts:53`):

```sql
CREATE PERFETTO VIEW _ps_process AS
 SELECT snapshot_id, pid, uid, name AS process_name, cur_adj,
   adj_tier AS adj_type, persistent, adj_source_pid, cur_proc_state,
   NULL AS cur_sched_group, NULL AS cur_capability,
   NULL AS is_frozen, NULL AS cached_adj
 FROM __intrinsic_android_am_process
```

`adj_tier` becomes `adj_type`; separately the binding view renames the proto's
`foreground` to `flag_foreground_service` (`dumpsys_source.ts:67`). Services
expose `svc_id AS service_id`. Content providers are not in the proto, so the
**provider relations are empty placeholders** built with `WHERE 0`
(`dumpsys_source.ts:74`) — this is the dead path the
[graph adapter's provider query](04-process-graph-adapter.md) joins against:

```sql
CREATE PERFETTO TABLE _ps_provider AS
 SELECT 0 AS snapshot_id, 0 AS provider_id, 0 AS owning_pid, '' AS authority
 WHERE 0
CREATE PERFETTO TABLE _ps_provider_binding AS
 SELECT 0 AS snapshot_id, 0 AS provider_id, 0 AS client_pid WHERE 0
```

`buildProcessState(engine)` (`dumpsys_source.ts:99`) is the activation gate. It
counts `__intrinsic_android_am_snapshot`; on success it runs `INTRINSIC_SQL`,
otherwise it falls back to `ALIAS_SQL`, the **legacy path** that aliases the
older `android_process_state_*` tables (from the `android.process_state` data
source) under the same `_ps_*` names so old traces keep working
(`dumpsys_source.ts:84`). The `try/catch` around the count handles an older
trace_processor where the intrinsic table doesn't exist at all. The function
returns the `_ps_process` row count; `0` means no process-state data and the
plugin should not activate.

### Intrinsic → `_ps_*` → UI column map

| intrinsic column | `_ps_*` view column | UI use |
|---|---|---|
| `__am_snapshot.id` | `_ps_snapshot.id` | snapshot key / timeline nav |
| `__am_snapshot.reason` | `_ps_snapshot.oom_adj_reason` | `OOM_ADJ_REASON` rendered in details |
| `__am_process.name` | `_ps_process.process_name` | node label / grid |
| `__am_process.cur_adj` | `_ps_process.cur_adj` | graph tier (column) |
| `__am_process.adj_tier` | `_ps_process.adj_type` | adj tier string in details |
| `__am_process.adj_source_pid` | `_ps_process.adj_source_pid` | "why alive" pid link |
| `__am_process.cur_proc_state` | `_ps_process.cur_proc_state` | `PROCESS_STATE` name |
| `__am_service.svc_id` | `_ps_service.service_id` | binding join key |
| `__am_service.owning_pid` | `_ps_service.owning_pid` | edge target (host) |
| `__am_binding.foreground` | `_ps_binding.flag_foreground_service` | FG-edge colour / `max()` agg |
| `__am_binding.client_pid` | `_ps_binding.client_pid` | edge source (client) |
| *(none — proto has no provider)* | `_ps_provider*` (empty) | provider edges (gap) |

## `grid_helpers.ts` — schemas and cards

`gridSchema(columns, onPidClick?, renderers?)` (`grid_helpers.ts:27`) builds a
`DataGrid` `SchemaRegistry` with one column per field. Its `cellRenderer`
resolution order is the key design point (`grid_helpers.ts:53`): a
caller-supplied per-column renderer first, then the shared `ENUM_RENDERERS` map,
then a pid-link renderer for pid-like columns, else the raw value. A column is
"pid-like" if it is one of `pid`, `client_pid`, `server_pid`, `owning_pid`,
`source_pid`, `host_pid` (`grid_helpers.ts:40`). Pid cells render as links that
drive selection via `onPidClick`, with `0`/null shown as an em-dash because 0
means "no process" (a global/system event), not a navigable pid:

```ts
(value) =>
  value === null || value === undefined || Number(value) === 0
    ? '—'
    : m('a.pf-ps-link', {onclick: () => onPidClick(Number(value))}, String(value))
```

Caller renderers receive both the value *and* the row, so a diff renderer can
read sibling fields (e.g. a baseline value) — see
[diff mode](07-diff-mode.md).

`gridCard(title, cols, rows, ds, onPid)` (`grid_helpers.ts:73`) wraps a grid in a
labelled card, or shows a "— none —" placeholder when empty. It deliberately uses
the **controlled `columns` prop, not `initialColumns`**: `DataGrid` reads
`initialColumns` only once at init, so a reused instance would keep a previous
card's columns; `columns` makes the grid reflect the current columns every
render. The comment also notes this avoids needing a per-card Mithril `key`,
which would clash with the unkeyed siblings in the panel and crash with "vnodes
must either all/none have keys".

## `enums.ts` — raw ints to names, suffix-free

The data source records AMS enums as raw ints; `enums.ts` maps them to platform
names for display only. The header is explicit: the raw value always stays in the
table (queryable/sortable); these maps only drive what the grids **show**, and
the values mirror the platform exactly (`ProcessStateEnum`, `ProcessList`,
`ActivityManagerInternal`, `ActivityManager`, `ServiceInfo`, `app_enums.proto`).

There are two helper kinds. `scalar(map, v)` (`enums.ts:165`) handles
single-valued enums — `PROCESS_STATE`, `SCHED_GROUP`, `OOM_ADJ_REASON`,
`RESTRICTION_LEVEL`, `STANDBY_BUCKET` — returning the mapped name, or the raw
number stringified if unknown, or `''` for null/empty. `bits(masks, v)`
(`enums.ts:173`) handles bitmasks — `CAPABILITY`, `FGS_TYPE`, `HOSTING_TYPE` —
joining set flag names with `' | '`, returning `'none'` for zero, and crucially
**never silently dropping unknown bits**: any leftover bits are appended as a
single `0xNN` token:

```ts
const known = masks.reduce((acc, [bit]) => acc | bit, 0);
const extra = n & ~known; // bits we don't have a name for
if (extra !== 0) on.push(`0x${extra.toString(16)}`);
return on.join(' | ');
```

Note both helpers now show the **name without the numeric suffix** — the raw int
is gone from the displayed string but stays in the column for sorting/filtering.

`ENUM_RENDERERS` (`enums.ts:215`) is the column-name→renderer map `gridSchema`
consults. It is built by iterating the column-name groups (`PROC_STATE_COLS`,
`SCHED_GROUP_COLS`, `CAPABILITY_COLS`, `FGS_TYPE_COLS`, `HOSTING_COLS`) plus the
singletons `oom_adj_reason`, `restriction_level`, `standby_bucket`. This is why
any grid showing, say, `cur_proc_state` or `cur_capability` renders the friendly
name automatically with no per-call wiring. Finally, plain-string variants
(`procStateName`, `schedGroupName`, `capabilityNames`, `fgsTypeNames`,
`hostingTypeNames`, `oomAdjReasonName`, `enums.ts:231`) are exported for the
curated detail cards that build strings directly rather than going through the
grid's renderer map.

```mermaid
flowchart LR
  intr["__intrinsic_android_am_*"] --> views["dumpsys_source.ts: _ps_* views"]
  views --> grid["grid_helpers.ts: gridSchema/gridCard"]
  grid --> renders["enums.ts: ENUM_RENDERERS (scalar/bits)"]
  renders --> ui["DataGrid cells (names shown, raw int sorted)"]
```
