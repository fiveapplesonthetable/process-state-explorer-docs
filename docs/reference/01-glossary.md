# Glossary

Terms used across the Process State Explorer's three layers (AOSP device
producer, `activity_manager_importer` trace_processor plugin, UI plugin),
alphabetical. Where a term maps to a concrete identifier, the source is cited.

### adj source

The process whose state is responsible for keeping another process alive at its
current oom-adj — the "why is this alive" pointer. The producer reads
`pr.getAdjSource()` and, when it's a `ProcessRecord`, writes its pid as
`adj_source_pid` (`ActivityDumpsysDataSource.java:175`). Surfaced as the "adj
source" row in the process state card (`process_state_controller.ts:470`).

### adj_tier / adj_type

A short human label for the oom-adj tier, e.g. `"fg"`, `"svc"`, `"cch"`. The
producer reads `pr.getAdjType()` and writes it as the proto field `adj_tier`
(`ActivityDumpsysDataSource.java:170`); the importer stores it in the
`adj_tier` column; the UI view **renames it to `adj_type`** in `_ps_process`
(`dumpsys_source.ts:54`). Distinct from the numeric `cur_adj` / `oom_adj`.

### binding (foreground)

A `Binding`/`_ps_binding` edge is a client process bound to a service. The
`foreground` flag is set when the connection was made with
`Context.BIND_FOREGROUND_SERVICE` (`ActivityDumpsysDataSource.java:227`). The UI
view renames the proto `foreground` to `flag_foreground_service`
(`dumpsys_source.ts:69`); such edges render red in the graph.

### capability

A bitmask of `ActivityManager.PROCESS_CAPABILITY_*` flags (FG location, camera,
microphone, BFSL, …) describing what a process is currently allowed to do. The
UI decodes the mask to flag names via the `CAPABILITY` table and `bits()`
renderer (`enums.ts:117`). Not currently carried by the dumpsys snapshot —
`cur_capability` is a NULL placeholder in `_ps_process`.

### ConnectionRecord

The AOSP object representing one client→service connection. The producer walks
each `ServiceRecord`'s connections (`sr.getConnections()`), and for each
`ConnectionRecord` writes a `Binding` edge using `cr.binding.client` and
`cr.getFlags()` (`ActivityDumpsysDataSource.java:218`).

### ContentProviderRecord

The AOSP object for a published content provider, and the natural source for
provider edges. It is **not** currently read by the producer — see
[add provider bindings](../guides/02-add-provider-bindings.md). Its connections
(`ContentProviderConnection`) would mirror `ConnectionRecord`.

### cur_adj

The current `oom_adj` score (lower = more important). Written unconditionally by
the producer (`ActivityDumpsysDataSource.java:169`) and read unconditionally by
the importer (`activity_manager_module.cc:214`) because oom_adj 0
(`FOREGROUND_APP_ADJ`) is meaningful and `ProtoOutputStream` omits zero-valued
singletons — so an absent field must be treated as 0, not NULL.

### data source

An on-device Perfetto producer that emits trace data when a session enables it.
Here, `android.activity_dumpsys` (`ActivityDumpsysDataSource.DATA_SOURCE_NAME`,
`ActivityDumpsysDataSource.java:64`) emits one `ActivityManagerState` snapshot at
session start.

### FGS (foreground service)

A foreground service. Relevant in two places: the `BIND_FOREGROUND_SERVICE`
binding flag (see *binding (foreground)*), and `fg_service_types`, a bitmask of
`ServiceInfo.FOREGROUND_SERVICE_TYPE_*` decoded by the `FGS_TYPE` renderer
(`enums.ts:130`).

### intrinsic table

A trace_processor built-in table whose SQL name is prefixed `__intrinsic_`. The
importer defines four: `__intrinsic_android_am_snapshot`, `_process`, `_service`,
`_binding` (`tables.py`). They are generated from `tables.py` into `tables_py.h`
by the `perfetto_tp_tables` GN rule and populated by the importer in C++.

### LayeredGraph

The generic SVG graph widget (`layered_graph.ts`) that lays nodes out in
horizontal layers and draws edges between them. It knows nothing about processes;
it's driven by a `ProcessGraph` adapter that maps oom-adj tiers to layers.

### oom_adj

The Linux out-of-memory adjustment score the ActivityManager assigns each
process; the kernel kills higher scores first under memory pressure. The core
"importance" axis the explorer is built around (the graph's left-to-right tiers).
See `cur_adj`.

### oom_adj_reason

The `ActivityManagerInternal.OOM_ADJ_REASON_*` enum identifying what triggered an
oom-adj update pass (BIND_SERVICE, UI_VISIBILITY, …). Stored as the snapshot
`reason` column when a snapshot is reconstructed from the event stream; unset (0)
for one-shot dumpsys snapshots. Exposed as `oom_adj_reason`
(`dumpsys_source.ts:43`) and decoded via `OOM_ADJ_REASON` (`enums.ts:60`).

### ParseField

The single virtual the importer overrides on `ProtoImporterModule` to receive a
registered field after sorting:
`void ParseField(const ParseFieldArgs& args)`
(`proto_importer_module.h:159`). `ParseFieldArgs` bundles
`{const SelectiveTracePacketDecoder& decoder; int64_t ts;
const TracePacketData& data; TracePacketField field;}`
(`proto_importer_module.h:121`). The module dispatches on `args.field.id()` and
reads the typed value with `args.field.Cast<FieldMetadata>()`, which for a
message field returns a `ConstBytes` fed straight into a `::Decoder`
(`typed_proto_field.h:47`). Replaces the old `ParseTracePacketData`.

### persistent process

A process marked persistent (e.g. system, phone) that the framework keeps alive.
The producer writes `pr.isPersistent()` as the `persistent` field
(`ActivityDumpsysDataSource.java:174`); the graph's first/leftmost tier is
labelled "persistent" (`process_graph.ts:79`).

### proc_state / cur_proc_state

A `PROCESS_STATE_*` value (TOP, FOREGROUND_SERVICE, SERVICE, CACHED_*, …), a
finer-grained importance signal than oom_adj, stored as `cur_proc_state`. It is
**dual-encoded** depending on the path that produced the row: the one-shot
dumpsys path writes `ActivityManager.PROCESS_STATE_*` (small ints, `0..20`,
`ActivityDumpsysDataSource.java:179`), while the track-event reconstruction path
writes `android.app.ProcessStateEnum` (`998..1020`, from
`AndroidProcessStateChangedEvent.cur_proc_state`). The importer stores the raw
int unchanged; the UI's `PROCESS_STATE` map (`enums.ts:24`) carries both ranges
and resolves them to the same names.

### ProcessGraph

The UI adapter (`process_graph.ts`) between an ActivityManager snapshot and the
generic `LayeredGraph`. It is the only component that knows about processes,
oom-adj tiers (the `BUCKETS` config) and bindings, and it runs the SQL that turns
`_ps_binding`/`_ps_service`/`_ps_provider` rows into graph edges.

### ProcessRecord

The AOSP object representing a running process; the graph node source. The
producer iterates `mProcessList.getLruProcessesLOSP()` and reads `getPid()`,
`uid`, `processName`, `getCurAdj()`, etc. (`ActivityDumpsysDataSource.java:160`).

### ProcessStateController

The single shared-state controller for the UI plugin
(`process_state_controller.ts`). It loads snapshots/processes, owns selection,
diff mode and the detail-card data, and feeds both UI surfaces (the timeline
details panel and the full page) so they stay in sync.

### `_ps_*` view

The set of SQL relations the explorer reads (`_ps_snapshot`, `_ps_process`,
`_ps_service`, `_ps_binding`, `_ps_provider`, `_ps_provider_binding`, `_ps_uid`),
built in `dumpsys_source.ts`. They project the `__intrinsic_android_am_*` tables
(or alias the legacy `android_process_state_*` tables) into one stable shape, so
the UI's SQL doesn't depend on the data origin. `_ps_provider*` are currently
empty placeholders.

### sched_group / cur_sched_group

The process's scheduling group (`ProcessList.SCHED_GROUP_*`: BACKGROUND,
RESTRICTED, DEFAULT, TOP_APP, …), decoded by the `SCHED_GROUP` map
(`enums.ts:50`). Not carried by the dumpsys snapshot today — `cur_sched_group`
is a NULL placeholder; see [add a field](../guides/01-add-a-field.md).

### SelectiveTracePacketDecoder

The framework's lazy `TracePacket` decoder
(`selective_trace_packet_decoder.h`). It densely decodes only an allowlist of
packet *metadata* fields by name (timestamp, sequence id, interned data, …);
every other field — the per-packet data field and out-of-tree extensions
(`extensions 1000 to 1999`) — lands in `unknown_fields()`, which is what drives
module dispatch. A packet a module claims skips the full typed decode. Modules
receive it as `args.decoder` and the matched field via `args.field`. The
parser's track-event shim uses its `FindUnknownField(kTrackEventFieldNumber)`
to hand track events to the importer (see *ParseField*).

### seq_id

The oom-adj sequence id on a `process_state_changed_event` track event. The
importer's reconstruction path treats a *change* in `seq_id` as the boundary
between adjuster passes: when it advances, the running graph is flushed as one
snapshot before the new pass's changes are applied
(`activity_manager_module.cc:114`).

### ServiceRecord

The AOSP object for a running service; the source for `Service` rows. The
producer assigns each one a per-snapshot id via an `IdentityHashMap` and writes
`id` / `owning_pid` / `shortInstanceName`
(`ActivityDumpsysDataSource.java:185`).

### snapshot

One point-in-time capture of the process/service graph: one
`ActivityManagerState` packet ↔ one `__intrinsic_android_am_snapshot` row ↔ one
`_ps_snapshot` row. A directory of dumps becomes a scrubbable timeline; a single
dump is the one-snapshot case (`dumpsys_source.ts:33`).

### TracePacket extension

A field added to perfetto's `TracePacket` by frameworks/base via proto2
`extend`. `activity_manager_state` is extension **field 1002**
(`frameworks_base_trace_packet.proto:155`). The producer hand-writes this field
id; the importer registers for
`FrameworksBaseTracePacket::kActivityManagerStateFieldNumber`
(`activity_manager_module.cc:55`) and decodes it from the
`SelectiveTracePacketDecoder`'s `unknown_fields()` via
`args.field.Cast<FrameworksBaseTracePacket::kActivityManagerState>()` (see
*ParseField*, *SelectiveTracePacketDecoder*).
