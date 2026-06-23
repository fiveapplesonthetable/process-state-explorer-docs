# trace_processor importer: overview

This page covers the trace_processor layer of the Process State Explorer: the
`process_state_importer` plugin. It explains what the plugin is, how it owns
its intrinsic tables, how it registers a proto-importer module to fill them, and
how it surfaces those tables to SQL. The next two pages drill into the
[table schema](02-tables.md) and the [parsing logic](03-parsing.md).

## What the plugin is

The importer is a trace_processor *plugin*, not a hard-wired module. Concretely
it is a class deriving from the plugin base, declared in
`src/trace_processor/plugins/process_state_importer/process_state_importer.cc:41`:

```cpp
class ProcessStateImporter : public Plugin<ProcessStateImporter> {
```

The plugin has two responsibilities:

1. **Own state that outlives parsing.** It owns the six intrinsic tables
   (`snapshot`, `process`, `service`, `service_binding`, `provider`,
   `provider_binding`) that hold the decoded process/service/provider graph.
   These are `std::unique_ptr` members
   (`process_state_importer.cc:114`–`121`) and "live for the whole session"
   per the class comment at `process_state_importer.cc:38`.
2. **Register a parser.** During trace ingestion it hands trace_processor a
   `ProtoImporterModule` (the `ProcessStateModule`) that decodes the relevant
   proto fields and writes rows into those tables.

Splitting the long-lived table ownership (plugin) from the per-parse decode
logic (module) is the key structural idea: the module is reconstructed per
parse, but the tables it writes into persist and are queryable afterwards.

## Plugin lifecycle methods

The plugin overrides a small set of hooks. Each is visible in
`process_state_importer.cc`:

| Method | Line | Purpose |
| --- | --- | --- |
| `EnsureTables()` | `:95` | Lazily allocate the six tables against the storage string pool. Idempotent: returns early if `snapshot_table_` already exists. |
| `RegisterDataframes(out)` | `:45` | Calls `EnsureTables()`, then pushes each of the six tables' `dataframe()` into `out` under its SQL name so the query engine can see it. |
| `RegisterProtoImporterModules(...)` | `:67` | Calls `EnsureTables()`, then constructs a `ProcessStateModule`, passing raw pointers to all six tables, and appends it to `module_context->modules`. |
| `GetBoundsMutationCount()` | `:78` | Returns `snapshot_table_->mutations()` (0 if no table yet) so trace_processor can cheaply detect whether trace bounds may have changed. |
| `GetTimestampBounds()` | `:82` | Scans every snapshot row and returns `{min ts, max ts}`, contributing the snapshots' time range to the overall trace bounds. |

`EnsureTables()` is deliberately called from both `RegisterDataframes` and
`RegisterProtoImporterModules` because either can run first depending on host
ordering, and both need the tables to already exist. The lazy guard at
`process_state_importer.cc:96` makes a second call a no-op:

```cpp
void EnsureTables() {
  if (snapshot_table_) {
    return;
  }
  auto* pool = trace_context_->storage->mutable_string_pool();
  snapshot_table_ =
      std::make_unique<tables::AndroidProcessStateSnapshotTable>(pool);
  ...
}
```

Tables are constructed with the shared string pool from
`trace_context_->storage`, so every interned `StringId` they store
(process names, service / provider names, and the resolved enum-name strings
for `proc_state`, `capabilities`, and `reason`) resolves through the same global
pool the rest of trace_processor uses.

## How tables reach SQL

`RegisterDataframes` is what makes the tables queryable. For each of the six
tables it pushes a `PluginDataframe` carrying the table's `dataframe()` and its
SQL name (`process_state_importer.cc:47`–`64`):

```cpp
out.push_back({&snapshot_table_->dataframe(),
               tables::AndroidProcessStateSnapshotTable::Name(),
               {}});
```

The SQL names come from `tables.py`:
`__intrinsic_android_process_state_snapshot`,
`__intrinsic_android_process_state_process`,
`__intrinsic_android_process_state_service`,
`__intrinsic_android_process_state_service_binding`,
`__intrinsic_android_process_state_provider`, and
`__intrinsic_android_process_state_provider_binding`. The
`__intrinsic_` prefix marks them as engine-internal tables — they are meant to
be consumed by higher-level SQL (the UI's `_ps_*` relations in
`relations.ts`), not queried directly by users. The dataframe is the
columnar storage the query engine reads, so registering it is exactly what wires
the in-memory table into the SQL surface with no extra copy.

## How the module registers for proto fields

The module subscribes to specific `TracePacket` fields in its constructor
(`process_state_module.cc:80`–`84`):

```cpp
RegisterForField(
    fb::FrameworksBaseTracePacket::kProcessStateSnapshotFieldNumber);
// Also receive process / service state-change track events ...
RegisterForField(TracePacket::kTrackEventFieldNumber);
```

`RegisterForField` tells the proto importer framework: "for every `TracePacket`
that contains this field, call my `ParseField`." Under the framework's selective
(lazy) packet decoding, registered fields are read from a
`SelectiveTracePacketDecoder`'s `unknown_fields()` (the data field and
out-of-tree extensions all land there), and the matching field is handed to
`ParseField(const ParseFieldArgs&)` as `args.field`. The two field subscriptions
correspond directly to the plugin's two parsing paths:

- `kProcessStateSnapshotFieldNumber` — the extension field **1002** defined in
  `frameworks_base_trace_packet.proto`. This is the one-shot
  `dumpsys activity` snapshot, carrying the `ProcessStateSnapshot` message.
- `kTrackEventFieldNumber` — the generic `TrackEvent` field, from which the
  module pulls `process_state_changed_event` / `service_state_changed_event` and
  rebuilds the graph incrementally.

Both paths converge on the same six tables. See
[the parsing page](03-parsing.md) for the full dispatch.

## Ownership structure

```mermaid
graph TD
  subgraph Plugin["ProcessStateImporter (Plugin)"]
    ST["AndroidProcessStateSnapshotTable"]
    PT["AndroidProcessStateProcessTable"]
    SVT["AndroidProcessStateServiceTable"]
    SBT["AndroidProcessStateServiceBindingTable"]
    PVT["AndroidProcessStateProviderTable"]
    PBT["AndroidProcessStateProviderBindingTable"]
  end

  Plugin -- "RegisterProtoImporterModules<br/>(passes raw ptrs)" --> Mod["ProcessStateModule<br/>(ProtoImporterModule)"]
  Plugin -- "RegisterDataframes" --> SQL["SQL engine<br/>__intrinsic_android_process_state_*"]

  TP["TracePacket field 1002<br/>process_state_snapshot"] -- RegisterForField --> Mod
  TE["TracePacket TrackEvent<br/>process/service events"] -- RegisterForField --> Mod

  Mod -- "Insert rows" --> ST
  Mod -- "Insert rows" --> PT
  Mod -- "Insert rows" --> SVT
  Mod -- "Insert rows" --> SBT
  Mod -- "Insert rows" --> PVT
  Mod -- "Insert rows" --> PBT
```

The module holds the tables only as non-owning `const` pointers
(`process_state_module.h:76`–`82`); the plugin holds them by `unique_ptr`.
The module mutates the tables; the plugin keeps them alive and exposes them.

## How the plugin is hooked into trace_processor

Registration goes through a free function `RegisterPlugin()`, declared in
`process_state_importer.h` and defined at
`process_state_importer.cc:128`:

```cpp
void RegisterPlugin() {
  static PluginRegistration reg(
      []() -> std::unique_ptr<PluginBase> {
        return std::make_unique<ProcessStateImporter>();
      },
      ProcessStateImporter::kPluginId,
      ProcessStateImporter::kDepIds.data(),
      ProcessStateImporter::kDepIds.size());
  base::ignore_result(reg);
}
```

A `static PluginRegistration` is constructed with a factory lambda (which builds
a `ProcessStateImporter`), the plugin's id (`kPluginId`), and its dependency
ids (`kDepIds`) — both supplied by the `Plugin<>` CRTP base. The `static` local
means the registration object is created once, the first time `RegisterPlugin()`
runs, and that constructor is what installs the factory into trace_processor's
plugin registry. `base::ignore_result(reg)` simply suppresses the
unused-variable warning, since the work is the constructor side effect, not the
object itself.

The build target that compiles all of this is the `process_state_importer`
`source_set` in
`src/trace_processor/plugins/process_state_importer/BUILD.gn:25`. It depends
on `:tables` (the generated table code), the proto `:zero` targets for the
trace packet and track-event protos
(`frameworks_base_trace_packet_zero` and `frameworks_base_track_event_zero`),
and `../../core/plugin`. The exact call
site that invokes `RegisterPlugin()` lives elsewhere in the trace_processor
plugin wiring; the code in this directory only *provides* the registration
function and the build target — it does not show where it is called.
