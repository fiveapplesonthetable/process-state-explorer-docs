# trace_processor importer: the intrinsic tables

This page is the reference for the four intrinsic tables the importer owns,
defined in
`src/trace_processor/plugins/activity_manager_importer/tables.py`. These tables
are the on-disk shape of an ActivityManager process/service graph: one snapshot
header plus the processes (nodes), services, and bindings (edges) belonging to
it. The [overview](01-overview.md) explains how they are owned and registered;
[parsing](03-parsing.md) explains how their rows get filled.

## The snapshot model

The four tables form a star around `__intrinsic_android_am_snapshot`. Each
snapshot row is a point-in-time capture of the whole graph. Every process,
service, and binding row carries a `snapshot_id` foreign key pointing back to
its snapshot's row id. So a single trace can contain many snapshots over time,
and you reconstruct the graph at a given moment by filtering all three child
tables on one `snapshot_id`.

```mermaid
erDiagram
  AM_SNAPSHOT ||--o{ AM_PROCESS : "snapshot_id"
  AM_SNAPSHOT ||--o{ AM_SERVICE : "snapshot_id"
  AM_SNAPSHOT ||--o{ AM_BINDING : "snapshot_id"
  AM_SERVICE  ||--o{ AM_BINDING : "svc_id = service_id (same snapshot)"

  AM_SNAPSHOT { int64 ts; int32 reason }
  AM_PROCESS  { uint32 snapshot_id; int32 pid; int32 uid; string name }
  AM_SERVICE  { uint32 snapshot_id; int32 svc_id; int32 owning_pid }
  AM_BINDING  { uint32 snapshot_id; int32 client_pid; int32 service_id }
```

A binding's `service_id` references a service's `svc_id` **within the same
snapshot**. `svc_id` is not a global identity — it is per-snapshot, so you must
join on both `snapshot_id` and `svc_id = service_id` to resolve a binding's
target service. This matters because the two parsing paths mint `svc_id`
differently (see [parsing](03-parsing.md)): the one-shot path keeps the
producer's per-packet `Service.id`, while the event-reconstruction path
allocates synthetic ids starting at 10000.

### Nullability

Columns declared with `CppOptional(...)` in `tables.py` are NULLable. A
non-optional column (e.g. `CppInt32()`, `CppString()`) is always present.
This is load-bearing because the producer's `ProtoOutputStream` omits
zero-valued singleton fields on the wire — an absent field decodes as 0 — so the
parser decides per field whether "absent" should be stored as 0 or as NULL. The
column tables below mark each NULLable column explicitly.

## `__intrinsic_android_am_snapshot`

One row per snapshot. `tables.py:28`.

| Column | C++ type | NULLable | Meaning |
| --- | --- | --- | --- |
| `id` | row id | no | Implicit table row id; referenced by the child tables' `snapshot_id`. |
| `ts` | `CppInt64` | no | Timestamp of the snapshot. Read access is `POST_FINALIZATION` (`tables.py:35`). |
| `reason` | `CppInt32` | yes | `OomChangeReasonEnum` that triggered this snapshot when reconstructed from the oom-adj event stream; unset (stored as 0) for a one-shot `dumpsys` snapshot. |

The `reason` column is only meaningful on the track-event reconstruction path;
the one-shot path sets `current_reason_ = 0` (`activity_manager_module.cc:202`)
because a `dumpsys` capture has no oom-adj pass behind it.

## `__intrinsic_android_am_process`

The graph's nodes: processes present in a snapshot. `tables.py:53`.

| Column | C++ type | NULLable | Meaning |
| --- | --- | --- | --- |
| `snapshot_id` | `CppUint32` | no | The `__intrinsic_android_am_snapshot` row id this process belongs to. |
| `pid` | `CppInt32` | no | Process id. |
| `uid` | `CppInt32` | no | Process uid. |
| `name` | `CppString` | no | Process name. |
| `cur_adj` | `CppInt32` | yes | Current `oom_adj` score. |
| `adj_tier` | `CppString` | yes | Short oom-adj tier label, e.g. `"fg"`, `"svc"`, `"cch"`. |
| `persistent` | `CppInt32` | yes | 1 if a persistent process. |
| `adj_source_pid` | `CppInt32` | yes | Pid of the process keeping this one alive (oom-adj source); 0 if none. |
| `cur_proc_state` | `CppInt32` | yes | Current ActivityManager process state (`PROCESS_STATE_*`). |

Note the `cur_adj` gotcha. Although the column is `CppOptional` (so the *schema*
permits NULL), the one-shot parser fills it **unconditionally**
(`activity_manager_module.cc:219`), because oom_adj 0 is `FOREGROUND_APP_ADJ` — a
real, meaningful value — and the producer always writes it. Since
`ProtoOutputStream` drops a 0-valued singleton on the wire, an absent `cur_adj`
unambiguously means adj 0, so the parser stores 0 rather than leaving it NULL.
The comment at `activity_manager_module.cc:215`–`218` spells this out. By
contrast, `adj_tier`, `persistent`, `adj_source_pid`, and `cur_proc_state` are
filled only when their proto fields are explicitly present (`p.has_*()` guards),
so they genuinely become NULL when absent. The column name is `adj_tier` here;
the UI view renames it to `adj_type`.

## `__intrinsic_android_am_service`

Services present in a snapshot, referenced by bindings. `tables.py:86`.

| Column | C++ type | NULLable | Meaning |
| --- | --- | --- | --- |
| `snapshot_id` | `CppUint32` | no | The snapshot row id this service belongs to. |
| `svc_id` | `CppInt32` | no | Per-snapshot service id, referenced by `__intrinsic_android_am_binding.service_id`. |
| `owning_pid` | `CppInt32` | yes | Pid of the process hosting the service. |
| `short_name` | `CppString` | yes | Short service name. |

`svc_id` is per-snapshot, not a stable global key. On the one-shot path it is the
producer's `Service.id` from the packet (`activity_manager_module.cc:238`); on
the reconstruction path it is a synthetic id interned by `(uid, component)` so
repeated binds to the same service reuse one id
(`activity_manager_module.cc:154`–`166`).

## `__intrinsic_android_am_binding`

The graph's edges: client → service bindings in a snapshot. `tables.py:108`.

| Column | C++ type | NULLable | Meaning |
| --- | --- | --- | --- |
| `snapshot_id` | `CppUint32` | no | The snapshot row id this binding belongs to. |
| `client_pid` | `CppInt32` | no | Pid of the binding client. |
| `service_id` | `CppInt32` | no | The bound `__intrinsic_android_am_service.svc_id` in the *same* snapshot. |
| `foreground` | `CppInt32` | yes | 1 if bound with `BIND_FOREGROUND_SERVICE`. |

`service_id` joins to `service.svc_id` scoped to the matching `snapshot_id`.
`foreground` mirrors the proto `Binding.foreground` /
`AndroidServiceStateChangedEvent.flag_foreground_service`; the UI exposes it as
`flag_foreground_service`. Like the other booleans it is stored as an integer
0/1 and left NULL when the source field is absent.

## Resolving a snapshot in SQL

Because of the star schema, a full graph for one snapshot is three filtered
reads plus the binding→service join:

```sql
-- nodes
SELECT pid, name, cur_adj, cur_proc_state
FROM __intrinsic_android_am_process WHERE snapshot_id = :s;

-- edges, resolved to service host pid
SELECT b.client_pid, b.service_id, b.foreground,
       sv.owning_pid, sv.short_name
FROM __intrinsic_android_am_binding b
JOIN __intrinsic_android_am_service sv
  ON sv.snapshot_id = b.snapshot_id
 AND sv.svc_id = b.service_id
WHERE b.snapshot_id = :s;
```

## The generated header

`tables.py` is not used at runtime. The `perfetto_tp_tables("tables")` rule in
`BUILD.gn:21` runs the table generator over it to produce
`tables_py.h`, which defines the concrete C++ classes
`tables::AndroidAmSnapshotTable`, `AndroidAmProcessTable`,
`AndroidAmServiceTable`, and `AndroidAmBindingTable` — including their `::Row`
structs, the `::Name()` SQL-name accessor, and `dataframe()`. Both the plugin
(`#include ".../tables_py.h"` at `activity_manager_importer.cc:31`) and the
module (`activity_manager_module.cc:23`) consume that generated header. So to add
or rename a column you edit `tables.py` and rebuild; the generated header and the
SQL-visible schema follow automatically.
