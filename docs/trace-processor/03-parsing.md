# trace_processor importer: parsing

This page is the heart of the importer: how `ActivityManagerModule` turns proto
packets into rows in the four intrinsic tables. All of the logic lives in
`src/trace_processor/plugins/activity_manager_importer/activity_manager_module.cc`.
There are two parsing paths sharing one emit routine. See the
[tables page](02-tables.md) for the schema they write into.

## Module API: selective decoding

The proto importer framework uses **selective (lazy) packet decoding**. A
`SelectiveTracePacketDecoder`
(`src/trace_processor/importers/proto/selective_trace_packet_decoder.h`) densely
decodes only an allowlist of `TracePacket` *metadata* fields by name (timestamp,
sequence id, interned data, …). Every other field — the per-packet data field
and out-of-tree extensions (`extensions 1000 to 1999`, where
`activity_manager_state = 1002` lives) — lands in `unknown_fields()`, and that is
exactly what drives module dispatch. A packet a module claims skips the full
typed decode entirely.

Modules implement a single virtual:

```cpp
void ParseField(const ParseFieldArgs& args) override;
```

`ParseFieldArgs`
(`src/trace_processor/importers/proto/proto_importer_module.h:121`–`126`) bundles
everything the module needs:

```cpp
struct ParseFieldArgs {
  const SelectiveTracePacketDecoder& decoder;
  int64_t ts;
  const TracePacketData& data;
  TracePacketField field;   // the registered field that matched
};
```

You dispatch on `args.field.id()` and read the typed value with
`args.field.Cast<FieldMetadata>()`, where `FieldMetadata` is a generated field
metadata constant. For a message/bytes field `Cast<>` returns a `ConstBytes`
that feeds straight into a `::Decoder`
(`src/trace_processor/importers/proto/typed_proto_field.h:47`–`85`):

```cpp
ActivityManagerState::Decoder ams(
    args.field.Cast<FrameworksBaseTracePacket::kActivityManagerState>());
TrackEvent::Decoder te(args.field.Cast<TracePacket::kTrackEvent>());
```

`Cast<>` returns the type matching the field's schema, and casting to the wrong
field id is a programming error (`DCHECK`).

## Dispatch

`ParseField` is called once per matching `TracePacket`, with `args.field` holding
the registered field that matched. The module registered for two fields
(`activity_manager_module.cc:55`–`58`), so `args.field.id()` selects the path:

```mermaid
flowchart TD
  P["ParseField(args)"] --> Q{args.field.id()?}
  Q -->|kTrackEventFieldNumber| PATH2["Path 2: reconstruct from track events<br/>(running model)"]
  Q -->|kActivityManagerStateFieldNumber| PATH1["Path 1: one-shot snapshot<br/>(seed + emit now)"]
  Q -->|other| RET["return"]
```

The track-event branch is checked first and `return`s
(`activity_manager_module.cc:102`–`184`); the snapshot branch then guards on the
extension field number (`:188`) and otherwise returns.

### The track-event shim

The activity_manager_state extension (1002) is a normal unknown field, so the
generic `modules_by_field` dispatch in
`ProtoTraceParserImpl::ParseTracePacket` reaches it directly: it iterates the
`SelectiveTracePacketDecoder`'s `unknown_fields()` and, on the first registered
field, calls `module->ParseField({...})`
(`proto_trace_parser_impl.cc:92`–`98`).

Track events are different. They are sorted and handled in
`ProtoTraceParserImpl::ParseTrackEvent`, so they never reach that generic
dispatch. To still deliver them to non-track modules registered for the
track_event field, `ParseTrackEvent` adds a small shim
(`proto_trace_parser_impl.cc:128`–`139`): it builds a
`SelectiveTracePacketDecoder` over the packet, locates the track_event field via
`FindUnknownField(kTrackEventFieldNumber)`, and calls each registered module
(other than the track module itself) with
`ParseFieldArgs{packet_fields, ts, data.trace_packet_data, te_field}`. That shim
is the reason our module receives track events at all.

## Shared running model

Both paths build the same in-memory model held on the module
(`activity_manager_module.h:75`–`78`):

- `processes_` — `pid → ProcessTable::Row`
- `services_` — `svc_id → ServiceTable::Row`
- `bindings_` — `bind_id (or synthetic) → BindingTable::Row`
- `service_to_id_` — `(uid, component StringId) → svc_id`, the interning map

Plus the running cursor fields: `current_ts_`, `current_seq_id_`,
`current_reason_`, `next_svc_id_` (starts at 10000), and the `graph_changed_`
dirty flag.

## `EmitSnapshot` — the common sink

Both paths converge on `EmitSnapshot` (`activity_manager_module.cc:64`). Note
both decode their packet through `args.field.Cast<>()` (see *Module API* above),
never through a raw extension lookup. It
materializes the current running model as one snapshot:

```cpp
void ActivityManagerModule::EmitSnapshot() {
  if (current_ts_ == -1) {
    return;
  }
  tables::AndroidAmSnapshotTable::Row snap_row;
  snap_row.ts = current_ts_;
  snap_row.reason = current_reason_;
  uint32_t snapshot_id = snapshot_table_->Insert(snap_row).id.value;

  for (const auto& [pid, row] : processes_) {
    auto r = row;
    r.snapshot_id = snapshot_id;
    process_table_->Insert(r);
  }
  // ... same for services_ and bindings_ ...
  graph_changed_ = false;
}
```

The mechanics that matter:

1. It inserts the snapshot header first and captures the new row id
   (`.id.value`).
2. It then iterates the running maps, copies each row, **stamps the just-minted
   `snapshot_id` onto the copy**, and inserts it. The running maps themselves are
   never mutated with the snapshot id, so they stay reusable for the next
   snapshot — this is what lets one running model produce many snapshot
   generations on the reconstruction path.
3. It clears `graph_changed_`, marking the model clean again.
4. The `current_ts_ == -1` guard means "nothing seen yet, nothing to emit."

## Path 1 — one-shot `ActivityManagerState` snapshot

This is the `dumpsys activity` case (extension field 1002). The model is fully
rebuilt from the single packet and emitted immediately.

It decodes the extension with
`args.field.Cast<FrameworksBaseTracePacket::kActivityManagerState>()`
(`activity_manager_module.cc:192`–`193`), then **resets** the cursor and clears
the entire running model (`:195`–`201`):

```cpp
current_ts_ = ts;
current_seq_id_ = -1;
current_reason_ = 0;  // a one-shot snapshot has no oom-adj pass reason
processes_.clear();
services_.clear();
service_to_id_.clear();
bindings_.clear();
```

Clearing is essential: a one-shot snapshot is authoritative, so it must not
inherit stragglers from an earlier reconstruction pass. `current_reason_ = 0`
sets the snapshot's `reason` column to "none."

It then seeds the three maps:

- **Processes** (`:204`–`228`): for each `Process`, it always sets `pid`, `uid`,
  `name`, and `cur_adj`. `cur_adj` is read **unconditionally** because oom_adj 0
  is `FOREGROUND_APP_ADJ` and `ProtoOutputStream` omits a zero singleton on the
  wire, so an absent field unambiguously means 0 (comment at `:210`–`213`). The
  optional fields `adj_tier`, `persistent`, `adj_source_pid`, `cur_proc_state`
  are filled only behind `p.has_*()` guards, so they become NULL when absent.
- **Services** (`:230`–`241`): keyed by the packet's own `Service.id`. So on this
  path `svc_id` is the producer's per-packet id.
- **Bindings** (`:243`–`253`): keyed by a synthetic id `next_svc_id_++`, but the
  row keeps the packet's own `service_id`, so the binding→service join still
  resolves within the snapshot.

Finally it sets `graph_changed_ = true` and calls `EmitSnapshot()` right away
(`:255`–`256`).

### `cur_proc_state` is dual-encoded

`cur_proc_state` is written on **both** paths but with **different enum
encodings**, and the two never collide:

- The one-shot path (here) copies the producer's
  `ActivityManager.PROCESS_STATE_*` values, which are small (`0..20`).
- The reconstruction path (below) copies
  `AndroidProcessStateChangedEvent.cur_proc_state`, which is an
  `android.app.ProcessStateEnum` from
  `frameworks_base_track_event.proto:172`–`196` — values in the `998..1020`
  range (e.g. `PROCESS_STATE_PERSISTENT = 1000`, `PROCESS_STATE_TOP = 1002`,
  `PROCESS_STATE_BOUND_TOP = 1020`).

The importer stores whichever raw integer it received without remapping. The UI
absorbs the split: its `PROCESS_STATE` map in `enums.ts` carries entries for
both ranges (`0..20` and `998..1020`) and resolves them to the **same** human
names, so a row reads identically regardless of which path produced it.

## Path 2 — reconstruction from track events

This path never emits per packet. It maintains a running graph from the
`process_state_changed_event` / `service_state_changed_event` track events and
emits a snapshot only when an oom-adj pass completes.

It first decodes the inner `TrackEvent` —
`TrackEvent::Decoder track_event(args.field.Cast<TracePacket::kTrackEvent>())`
(`activity_manager_module.cc:104`–`105`) — and looks for the two sub-events via
`track_event.FindField(...)` (`:107`–`108`, `:141`–`142`).

### Process state changes and the flush-before-apply rule

Each `AndroidProcessStateChangedEvent` carries a `seq_id` (field 10) that ties
together all process changes in one oom_adjuster pass. The module uses a change
of `seq_id` as the snapshot boundary (`:114`–`119`):

```cpp
if (p.has_seq_id() && p.seq_id() != current_seq_id_) {
  if (current_seq_id_ != -1 && graph_changed_) {
    EmitSnapshot();
  }
  current_seq_id_ = p.seq_id();
}
current_ts_ = ts;
if (p.has_reason()) {
  current_reason_ = static_cast<int32_t>(p.reason());
}
```

The ordering is the subtle part. When a new `seq_id` arrives it means the
*previous* pass is finished, so the module **flushes the graph as it stood at the
end of the previous pass** before applying any of the new pass's mutations. Two
consequences follow from doing the flush first:

- The emitted snapshot reflects the previous pass's state, not a half-applied
  mix of two passes.
- `current_reason_` is captured **after** the flush (`:124`–`126`), so the
  just-emitted snapshot keeps the *previous* pass's reason, and the new reason
  applies to the snapshot that the *next* boundary will emit. All events in a
  pass share one reason.

Then it updates the process row in place (`:128`–`138`): `pid` always, `uid` /
`cur_proc_state` behind `has_*()` guards, and `cur_adj` from `cur_oom_score()`.
It sets `graph_changed_ = true`. (`cur_proc_state` here is the `998..1020`
`ProcessStateEnum` encoding — see [the dual-encoding note](#cur_proc_state-is-dual-encoded)
above.)

### Service bind / unbind

`AndroidServiceStateChangedEvent` reconstructs the live binding graph by
`action` (`:147`–`181`):

- **`ACTION_BIND`** — interns the service by `(uid, component_name)` into
  `service_to_id_`. On a miss it allocates a synthetic `svc_id = next_svc_id_++`,
  records a service row (`owning_pid = pid`, `short_name = component`), and stores
  it; on a hit it reuses the existing id. So repeated binds to the same service
  collapse onto one node. It then adds a binding row keyed by the event's
  `bind_id`, with `client_pid = caller_pid` and `foreground` from
  `flag_foreground_service`.
- **`ACTION_UNBIND`** — `bindings_.erase(s.bind_id())`, removing that edge.

Both set `graph_changed_ = true`. Keying bindings by `bind_id` is what makes
unbind a precise inverse of bind.

### Flushing the tail

A pass boundary only fires when the *next* pass starts, so the final pass would
never be emitted on its own. `OnEventsFullyExtracted`
(`activity_manager_module.cc:91`) closes that gap at end of trace:

```cpp
void ActivityManagerModule::OnEventsFullyExtracted() {
  if (graph_changed_) {
    EmitSnapshot();
  }
}
```

The `graph_changed_` guard avoids emitting a duplicate when the last thing that
happened was already a flush.

## Path 2 sequence

```mermaid
sequenceDiagram
  participant TP as TracePacket stream
  participant M as ActivityManagerModule
  participant T as intrinsic tables

  TP->>M: TrackEvent (process_state, seq=N)
  Note over M: seq N != current_seq_id_
  M->>T: EmitSnapshot() (prev pass, prev reason)
  Note over M: current_seq_id_=N; capture new reason
  M->>M: update processes_[pid]
  TP->>M: TrackEvent (service ACTION_BIND)
  M->>M: intern svc; add bindings_[bind_id]
  TP->>M: TrackEvent (service ACTION_UNBIND)
  M->>M: bindings_.erase(bind_id)
  TP->>M: TrackEvent (process_state, seq=N+1)
  M->>T: EmitSnapshot() (pass N)
  TP-->>M: OnEventsFullyExtracted()
  M->>T: EmitSnapshot() (final pass, if dirty)
```

## Why two paths

The two paths target two capture styles. The one-shot path is for an explicit
`dumpsys activity` snapshot — authoritative, complete, emitted once. The
reconstruction path is for continuous tracing where the device streams oom-adj
and service-binding events; the importer rebuilds the graph and snapshots it once
per oom-adj pass so the UI gets a coherent timeline of graph generations rather
than a flood of individual deltas. Both feed identical tables, so everything
downstream (the [tables](02-tables.md) and the UI views) is path-agnostic.
