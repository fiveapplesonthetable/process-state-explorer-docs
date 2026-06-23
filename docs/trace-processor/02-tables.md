# trace_processor importer: the intrinsic tables

This page is the reference for the six intrinsic tables the importer owns,
defined in
`src/trace_processor/plugins/process_state_importer/tables.py`. These tables
are the on-disk shape of a process/service/provider importance graph: one
snapshot header plus the processes (nodes), services, providers, and the
service / provider bindings (edges) belonging to it. The
[overview](01-overview.md) explains how they are owned and registered;
[parsing](03-parsing.md) explains how their rows get filled.

## The snapshot model

The six tables form a star around
`__intrinsic_android_process_state_snapshot`. Each snapshot row is a
point-in-time capture of the whole graph. Every process, service, provider, and
binding row carries a `snapshot_id` foreign key pointing back to its snapshot's
row id. So a single trace can contain many snapshots over time, and you
reconstruct the graph at a given moment by filtering all the child tables on one
`snapshot_id`.

```mermaid
erDiagram
  SNAPSHOT ||--o{ PROCESS          : "snapshot_id"
  SNAPSHOT ||--o{ SERVICE          : "snapshot_id"
  SNAPSHOT ||--o{ SERVICE_BINDING  : "snapshot_id"
  SNAPSHOT ||--o{ PROVIDER         : "snapshot_id"
  SNAPSHOT ||--o{ PROVIDER_BINDING : "snapshot_id"
  SERVICE  ||--o{ SERVICE_BINDING  : "svc_id = service_id (same snapshot)"
  PROVIDER ||--o{ PROVIDER_BINDING : "provider_id = provider_id (same snapshot)"

  SNAPSHOT         { int64 ts; string reason }
  PROCESS          { uint32 snapshot_id; int32 pid; int32 uid; string name; int32 oom_score; string proc_state; string capabilities }
  SERVICE          { uint32 snapshot_id; int32 svc_id; int32 owning_pid; string name }
  SERVICE_BINDING  { uint32 snapshot_id; int32 client_pid; int32 service_id; int32 foreground }
  PROVIDER         { uint32 snapshot_id; int32 provider_id; int32 owning_pid; string authority }
  PROVIDER_BINDING { uint32 snapshot_id; int32 client_pid; int32 provider_id; int32 stable }
```

A service binding's `service_id` references a service's `svc_id` **within the
same snapshot**, and a provider binding's `provider_id` references a provider's
`provider_id` the same way. These ids are not global identities — they are
per-snapshot, so you must join on both `snapshot_id` and the matching id to
resolve a binding's target. This matters because the two parsing paths mint
`svc_id` differently (see [parsing](03-parsing.md)): the one-shot path keeps the
producer's per-packet `Service.id`, while the event-reconstruction path
allocates synthetic ids starting at 10000. (Providers are populated only on the
one-shot path, so `provider_id` is always the producer's per-packet
`Provider.id`.)

### Enum-valued fields are resolved names, not ints

Three columns hold **resolved enum-name strings**, not integers: the process
table's `proc_state` and `capabilities`, and the snapshot table's `reason`. The
importer runs each raw enum value through the generated `<Enum>_Name()` helper
(`ProcessStateEnum_Name`, `ProcessCapabilityEnum_Name`,
`OomChangeReasonEnum_Name`), strips the common prefix, and interns the result.
So `proc_state` reads e.g. `"BOUND_FOREGROUND_SERVICE"`, `capabilities` reads
e.g. `"FOREGROUND_CAMERA | FOREGROUND_MICROPHONE"` (or `"none"`), and `reason`
reads the `OomChangeReasonEnum` name. Because the names are resolved here, the
UI keeps **no** enum tables of its own. See
[parsing](03-parsing.md#enum-name-resolution) for the resolution mechanics.

### Nullability

Columns declared with `CppOptional(...)` in `tables.py` are NULLable. A
non-optional column (e.g. `CppInt32()`, `CppString()`) is always present.
This is load-bearing because the producer's `ProtoOutputStream` omits
zero-valued singleton fields on the wire — an absent field decodes as 0 — so the
parser decides per field whether "absent" should be stored as 0 or as NULL. The
column tables below mark each NULLable column explicitly.

## `__intrinsic_android_process_state_snapshot`

One row per snapshot. `tables.py:31`.

| Column | C++ type | NULLable | Meaning |
| --- | --- | --- | --- |
| `id` | row id | no | Implicit table row id; referenced by the child tables' `snapshot_id`. |
| `ts` | `CppInt64` | no | Timestamp of the snapshot. Read access is `POST_FINALIZATION` (`tables.py:38`). |
| `reason` | `CppString` | yes | `OomChangeReasonEnum` **name** of the oom-adj pass that produced this snapshot when reconstructed from the event stream; NULL for a one-shot `dumpsys` snapshot. |

The `reason` column is only meaningful on the track-event reconstruction path;
the one-shot path leaves `current_reason_` unset (`process_state_module.cc:279`)
because a `dumpsys` capture has no oom-adj pass behind it, so `reason` stays
NULL.

## `__intrinsic_android_process_state_process`

The graph's nodes: processes present in a snapshot. `tables.py:57`.

| Column | C++ type | NULLable | Meaning |
| --- | --- | --- | --- |
| `snapshot_id` | `CppUint32` | no | The `__intrinsic_android_process_state_snapshot` row id this process belongs to. |
| `pid` | `CppInt32` | no | Process id. |
| `uid` | `CppInt32` | no | Process uid. |
| `name` | `CppString` | no | Process name. |
| `oom_score` | `CppInt32` | yes | oom_adj score (lower = more important). |
| `proc_state` | `CppString` | yes | `ProcessStateEnum` **name**, e.g. `"BOUND_FOREGROUND_SERVICE"`. |
| `capabilities` | `CppString` | yes | `ProcessCapabilityEnum` **names** granted, `" | "`-joined (`"none"` if zero). |
| `persistent` | `CppInt32` | yes | 1 if a persistent process. |
| `adj_source_pid` | `CppInt32` | yes | Pid of the process keeping this one alive (oom-adj source); 0 if none. |

Note the `oom_score` gotcha. Although the column is `CppOptional` (so the
*schema* permits NULL), the one-shot parser fills it **unconditionally**
(`process_state_module.cc:295`), because oom_adj 0 is `FOREGROUND_APP_ADJ` — a
real, meaningful value — and the producer always writes it. Since
`ProtoOutputStream` drops a 0-valued singleton on the wire, an absent
`oom_score` unambiguously means adj 0, so the parser stores 0 rather than
leaving it NULL. The comment at `process_state_module.cc:293`–`294` spells this
out. By contrast, `proc_state`, `capabilities`, `persistent`, and
`adj_source_pid` are filled only when their proto fields are explicitly present
(`p.has_*()` guards), so they genuinely become NULL when absent.

## `__intrinsic_android_process_state_service`

Services present in a snapshot, referenced by service bindings. `tables.py:91`.

| Column | C++ type | NULLable | Meaning |
| --- | --- | --- | --- |
| `snapshot_id` | `CppUint32` | no | The snapshot row id this service belongs to. |
| `svc_id` | `CppInt32` | no | Per-snapshot service id, referenced by `__intrinsic_android_process_state_service_binding.service_id`. |
| `owning_pid` | `CppInt32` | yes | Pid of the process hosting the service. |
| `name` | `CppString` | yes | Short service / component name. |

`svc_id` is per-snapshot, not a stable global key. On the one-shot path it is the
producer's `Service.id` from the packet (`process_state_module.cc:314`); on
the reconstruction path it is a synthetic id interned by `(uid, component)` so
repeated binds to the same service reuse one id
(`process_state_module.cc:236`–`248`).

## `__intrinsic_android_process_state_service_binding`

The graph's service edges: client → service bindings in a snapshot.
`tables.py:114`.

| Column | C++ type | NULLable | Meaning |
| --- | --- | --- | --- |
| `snapshot_id` | `CppUint32` | no | The snapshot row id this binding belongs to. |
| `client_pid` | `CppInt32` | no | Pid of the binding client. |
| `service_id` | `CppInt32` | no | The bound `__intrinsic_android_process_state_service.svc_id` in the *same* snapshot. |
| `foreground` | `CppInt32` | yes | 1 if bound with `BIND_FOREGROUND_SERVICE`. |

`service_id` joins to `service.svc_id` scoped to the matching `snapshot_id`.
`foreground` mirrors the proto `ServiceBinding.foreground` /
`AndroidServiceStateChangedEvent.flag_foreground_service`. Like the other
booleans it is stored as an integer 0/1 and left NULL when the source field is
absent.

## `__intrinsic_android_process_state_provider`

Content providers present in a snapshot, referenced by provider bindings.
`tables.py:135`.

| Column | C++ type | NULLable | Meaning |
| --- | --- | --- | --- |
| `snapshot_id` | `CppUint32` | no | The snapshot row id this provider belongs to. |
| `provider_id` | `CppInt32` | no | Per-snapshot provider id, referenced by `__intrinsic_android_process_state_provider_binding.provider_id`. |
| `owning_pid` | `CppInt32` | yes | Pid of the process hosting the provider. |
| `authority` | `CppString` | yes | Content provider authority. |

Providers are populated **only from the one-shot `dumpsys` path** — the provider
track event has no bind/unbind lifecycle to reconstruct, so a trace built purely
from the event stream has no provider or provider-binding rows. `provider_id` is
always the producer's per-packet `Provider.id`.

## `__intrinsic_android_process_state_provider_binding`

The graph's provider edges: client → provider bindings in a snapshot.
`tables.py:158`.

| Column | C++ type | NULLable | Meaning |
| --- | --- | --- | --- |
| `snapshot_id` | `CppUint32` | no | The snapshot row id this binding belongs to. |
| `client_pid` | `CppInt32` | no | Pid of the binding client. |
| `provider_id` | `CppInt32` | no | The referenced `__intrinsic_android_process_state_provider.provider_id` in the *same* snapshot. |
| `stable` | `CppInt32` | yes | 1 if a stable provider connection. |

Like the provider table, these rows come only from the one-shot path.
`provider_id` joins to `provider.provider_id` scoped to the matching
`snapshot_id`. `stable` is stored as an integer 0/1 and left NULL when absent.

## Resolving a snapshot in SQL

Because of the star schema, a full graph for one snapshot is a few filtered
reads plus the binding→target joins. The enum columns come back already resolved
to names, so no enum lookup is needed:

```sql
-- nodes
SELECT pid, name, oom_score, proc_state, capabilities
FROM __intrinsic_android_process_state_process WHERE snapshot_id = :s;

-- service edges, resolved to service host pid
SELECT b.client_pid, b.service_id, b.foreground,
       sv.owning_pid, sv.name
FROM __intrinsic_android_process_state_service_binding b
JOIN __intrinsic_android_process_state_service sv
  ON sv.snapshot_id = b.snapshot_id
 AND sv.svc_id = b.service_id
WHERE b.snapshot_id = :s;

-- provider edges, resolved to provider host pid (one-shot snapshots only)
SELECT b.client_pid, b.provider_id, b.stable,
       pv.owning_pid, pv.authority
FROM __intrinsic_android_process_state_provider_binding b
JOIN __intrinsic_android_process_state_provider pv
  ON pv.snapshot_id = b.snapshot_id
 AND pv.provider_id = b.provider_id
WHERE b.snapshot_id = :s;
```

## The generated header

`tables.py` is not used at runtime. The `perfetto_tp_tables("tables")` rule in
`BUILD.gn:21` runs the table generator over it to produce
`tables_py.h`, which defines the concrete C++ classes
`tables::AndroidProcessStateSnapshotTable`,
`AndroidProcessStateProcessTable`, `AndroidProcessStateServiceTable`,
`AndroidProcessStateServiceBindingTable`,
`AndroidProcessStateProviderTable`, and
`AndroidProcessStateProviderBindingTable` — including their `::Row`
structs, the `::Name()` SQL-name accessor, and `dataframe()`. Both the plugin
(`#include ".../tables_py.h"` at `process_state_importer.cc:31`) and the
module (`process_state_module.cc:24`) consume that generated header. So to add
or rename a column you edit `tables.py` and rebuild; the generated header and the
SQL-visible schema follow automatically.
