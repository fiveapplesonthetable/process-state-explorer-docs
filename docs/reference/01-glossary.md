# Glossary

Terms used across the Process State Explorer's three layers (AOSP device
producer, `process_state_importer` trace_processor plugin, UI plugin),
alphabetical. Where a term maps to a concrete identifier, the source is cited.

### adj source

The process whose state is responsible for keeping another process alive at its
current oom-adj — the "why is this alive" pointer. The producer writes the
keeping process's pid as `adj_source_pid` (proto
`ProcessStateSnapshot.Process.adj_source_pid`), stored in the `adj_source_pid`
column. Surfaced as the "adj source" row in the process state card
(`process_state_controller.ts`).

### binding (foreground)

A `ServiceBinding` / `_ps_service_binding` edge is a client process bound to a
service. The `foreground` flag is set when the connection was made with
`Context.BIND_FOREGROUND_SERVICE` (proto
`ProcessStateSnapshot.ServiceBinding.foreground`). The column is named
`foreground` end to end — `relations.ts:40`; such edges render prominently in the
graph.

### capabilities

A bitmask of `ProcessCapabilityEnum` flags (FOREGROUND_LOCATION, FOREGROUND_CAMERA,
FOREGROUND_MICROPHONE, BFSL, …) describing what a process is currently allowed to
do. Carried on the wire as the `capability_flags` int; the **importer** decodes
each set bit with `ProcessCapabilityEnum_Name()` and joins the names into a
`" | "`-separated string (`"none"` if zero), stored in the `capabilities` column
(`process_state_module.cc`, `tables.py`). The UI keeps no capability map of its
own.

### cur_adj → oom_score

The current `oom_adj` score (lower = more important), carried as the proto
`oom_score` field and stored in the `oom_score` column (`tables.py`). Replaces
the old `cur_adj` name; see *oom_score*.

### data source

An on-device Perfetto producer that emits trace data when a session enables it.
Here, `android.process_state_snapshot`
(`ProcessStateSnapshotDataSource.DATA_SOURCE_NAME`) emits one
`ProcessStateSnapshot` snapshot at session start.

### <Enum>_Name() resolution

The model where enum-valued proto fields (`proc_state`, `capabilities`, snapshot
`reason`) are resolved from their int values to human names **in the importer**,
using the generated `ProcessStateEnum_Name()` / `ProcessCapabilityEnum_Name()` /
`OomChangeReasonEnum_Name()` helpers (`process_state_module.cc`). The names are
stored directly in the intrinsic tables, so the UI carries no enum maps at all
(the old `enums.ts` is gone). `capabilities` is the per-bit names joined with
`" | "`.

### FGS (foreground service)

A foreground service. Relevant in two places: the `BIND_FOREGROUND_SERVICE`
binding flag (see *binding (foreground)*), and `foreground_service_type`, a
bitmask of `ServiceInfo.FOREGROUND_SERVICE_TYPE_*` carried on
`ProcessStateSnapshot.Service` (proto field 4).

### intrinsic table

A trace_processor built-in table whose SQL name is prefixed `__intrinsic_`. The
importer defines **six**: `__intrinsic_android_process_state_snapshot`,
`_process`, `_service`, `_service_binding`, `_provider`, `_provider_binding`
(`tables.py`). They are generated from `tables.py` into `tables_py.h` by the
`perfetto_tp_tables` GN rule and populated by the importer in C++.

### LayeredGraph

The generic, self-contained SVG node-graph chart widget at
`ui/src/components/widgets/charts_svg/layered_graph.ts` (styles in
`layered_graph.scss`). It lays nodes out left-to-right in ordered "layers"
(columns) and draws directed edges, owning only presentation + interaction
(deterministic layout, zoom/pan, hover, select, degree-based sizing,
edges-on-focus, diff styling). It knows nothing about processes — it's fed
`nodes` / `edges` / `layerLabels` and reports selection via callbacks — so it can
be reused outside this plugin (it follows the `charts_svg` convention). Its CSS
classes are `pf-lgraph-*`. The `ProcessGraph` adapter imports it from there.

### oom_adj

The Linux out-of-memory adjustment score the ActivityManager assigns each
process; the kernel kills higher scores first under memory pressure. The core
"importance" axis the explorer is built around (the graph's left-to-right tiers).
See *oom_score*.

### oom_score

The current `oom_adj` score (lower = more important), carried as the proto
`ProcessStateSnapshot.Process.oom_score` field and stored in the `oom_score`
column (`tables.py`), projected unchanged to `_ps_process.oom_score`
(`relations.ts:30`). Renamed from the old `cur_adj`.

### OomChangeReasonEnum (snapshot reason)

The enum identifying what triggered an oom-adj update pass (BIND_SERVICE,
UI_VISIBILITY, …). The importer resolves it with `OomChangeReasonEnum_Name()` and
stores the **name** in the snapshot `reason` column when a snapshot is
reconstructed from the event stream; NULL for one-shot dumpsys snapshots. Exposed
as `_ps_snapshot.reason` (`relations.ts:27`).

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
(`typed_proto_field.h:47`). Replaces the old `GetExtensionSlowly` /
`ParseTracePacketData` API.

### persistent process

A process marked persistent (e.g. system, phone) that the framework keeps alive.
The producer writes it as the proto `persistent` bool; the graph's first/leftmost
tier is labelled "persistent" (`process_graph.ts`).

### proc_state

A `ProcessStateEnum` value (TOP, FOREGROUND_SERVICE, SERVICE, CACHED_*, …), a
finer-grained importance signal than oom_adj. Carried on the wire as the
`proc_state` int — the producer converts via
`ActivityManager.processStateAmToProto()`, so the value is **unified on
`ProcessStateEnum`** (1000-based) across both the one-shot dumpsys path and the
track-event reconstruction path. The importer resolves it with
`ProcessStateEnum_Name()` and stores the **name** in the `proc_state` column
(e.g. `"BOUND_FOREGROUND_SERVICE"`); the UI reads the string directly.

### ProcessGraph

The UI adapter (`process_graph.ts`) between a process-state snapshot and the
generic `LayeredGraph` (which it imports from
`components/widgets/charts_svg/layered_graph`). It is the only component that
knows about processes, oom-adj tiers (the `BUCKETS` config) and bindings, and it
runs the SQL that turns `_ps_service_binding` / `_ps_service` / `_ps_provider` /
`_ps_provider_binding` rows into graph edges.

### process_state_importer

The trace_processor plugin (`src/trace_processor/plugins/process_state_importer/`)
that decodes `ProcessStateSnapshot` packets (and reconstructs snapshots from track
events) into the six `__intrinsic_android_process_state_*` tables. Renamed from
`activity_manager_importer`; its module class is `ProcessStateModule` (was
`ActivityManagerModule`), files `process_state_{importer,module}.{cc,h}`.

### ProcessStateController

The single shared-state controller for the UI plugin
(`process_state_controller.ts`). It loads snapshots/processes, owns selection,
diff mode and the detail-card data, and backs the timeline details panel (the
explorer's only surface). See *goToSnapshot*.

### ProcessStateSnapshot

The proto message (`TracePacket` extension field 1002,
`process_state_snapshot`) carrying one point-in-time importance graph. Modeled on
the incremental `Android{Process,Service,Provider}StateChangedEvent` track events.
Top-level repeated fields: `processes` (1), `services` (2), `service_bindings`
(3), `providers` (4), `provider_bindings` (5). Replaces the old
`ActivityManagerState`.

### Provider / ProviderBinding

`ProcessStateSnapshot.Provider` is a running content provider (`id`, `owning_pid`,
`authority`); `ProcessStateSnapshot.ProviderBinding` is a client→provider edge
(`client_pid`, `provider_id`, `stable` = `ContentProviderConnection.stable`).
Imported into `__intrinsic_android_process_state_provider` /
`_provider_binding`, projected to `_ps_provider` / `_ps_provider_binding`
(`relations.ts:45`). Populated only from the one-shot dumpsys path (the provider
track event has no bind/unbind lifecycle).

### `_ps_*` view

The set of SQL relations the explorer reads (`_ps_snapshot`, `_ps_process`,
`_ps_service`, `_ps_service_binding`, `_ps_provider`, `_ps_provider_binding`),
built in `relations.ts`. They are a plain rename projection of the
`__intrinsic_android_process_state_*` tables into one stable shape; because enum
fields already arrive as resolved names, there is no enum logic here. (The legacy
`android_process_state_*` alias path has been removed.)

### sched_group

The process's scheduling group (`ProcessList.SCHED_GROUP_*`: BACKGROUND,
RESTRICTED, DEFAULT, TOP_APP, …). A conceptual input to importance, but **not**
carried by `ProcessStateSnapshot`, so it is not surfaced by the explorer.

### ServiceBinding

A client→service edge: `ProcessStateSnapshot.ServiceBinding` (`client_pid`,
`service_id`, `foreground`). Imported into
`__intrinsic_android_process_state_service_binding`, projected to
`_ps_service_binding` (`relations.ts:40`). Renamed from the old `Binding` /
`_ps_binding`.

### SplitPanel

The shared UI widget (`ui/src/widgets/split_panel`) that hosts the explorer's two
halves (the graph and the tabbed detail pane) inside the timeline details panel,
with a `ResizeHandle`. Its orientation is **responsive**: side-by-side while the
drawer is short, stacked once it is taller than half the viewport (the same
pattern HeapDump uses). It replaces the removed separate page.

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

The oom-adj sequence id on an `AndroidProcessStateChangedEvent` track event. The
importer's reconstruction path treats a *change* in `seq_id` as the boundary
between adjuster passes: when it advances, the running graph is flushed as one
snapshot before the new pass's changes are applied (`process_state_module.cc`).

### ServiceRecord

The AOSP object for a running service; the source for `Service` rows. The producer
assigns each one a per-snapshot `id` and writes `owning_pid` / `name` (the short
instance name) plus `foreground_service_type`
(`ProcessStateSnapshot.Service`).

### snapshot

One point-in-time capture of the process / service / provider graph: one
`ProcessStateSnapshot` packet ↔ one
`__intrinsic_android_process_state_snapshot` row ↔ one `_ps_snapshot` row. A
directory of dumps becomes a navigable timeline; a single dump is the one-snapshot
case. The importer keeps a `std::map` of nodes for deterministic ordered
emission.

### goToSnapshot

The controller method (`process_state_controller.ts:133`) that drives snapshot
navigation from the panel's prev/next chevrons. It calls `setSnapshot(id)` (which
updates the loaded snapshot synchronously) **and**
`trace.selection.selectTrackEvent(SNAPSHOT_TRACK_URI, id)`, so the timeline slice
highlight stays in sync with the panel; conversely, clicking a slice updates the
panel. Replaces the removed snapshot scrubber.

### TracePacket extension

A field added to perfetto's `TracePacket` by frameworks/base via proto2 `extend`.
`process_state_snapshot` is extension **field 1002**
(`frameworks_base_trace_packet.proto`). The importer registers for
`FrameworksBaseTracePacket::kProcessStateSnapshotFieldNumber`
(`process_state_module.cc:81`) and decodes it from the
`SelectiveTracePacketDecoder` via `args.field.Cast<...>()` (see *ParseField*,
*SelectiveTracePacketDecoder*).
