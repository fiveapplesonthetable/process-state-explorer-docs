# trace_processor importer: parsing

This page is the heart of the importer: how `ProcessStateModule` turns proto
packets into rows in the six intrinsic tables. All of the logic lives in
`src/trace_processor/plugins/process_state_importer/process_state_module.cc`.
There are two parsing paths sharing one emit routine. See the
[tables page](02-tables.md) for the schema they write into.

## Module API: selective decoding

The proto importer framework uses **selective (lazy) packet decoding**. A
`SelectiveTracePacketDecoder`
(`src/trace_processor/importers/proto/selective_trace_packet_decoder.h`) densely
decodes only an allowlist of `TracePacket` *metadata* fields by name (timestamp,
sequence id, interned data, …). Every other field — the per-packet data field
and out-of-tree extensions (`extensions 1000 to 1999`, where
`process_state_snapshot = 1002` lives) — lands in `unknown_fields()`, and that is
exactly what drives module dispatch. A packet a module claims skips the full
typed decode entirely.

Modules implement a single virtual:

```cpp
void ParseField(const ParseFieldArgs& args) override;
```

`ParseFieldArgs` bundles everything the module needs:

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
that feeds straight into a `::Decoder`:

```cpp
fb::ProcessStateSnapshot::Decoder snapshot(
    args.field.Cast<fb::FrameworksBaseTracePacket::kProcessStateSnapshot>());
TrackEvent::Decoder track_event(
    args.field.Cast<TracePacket::kTrackEvent>());
```

`Cast<>` returns the type matching the field's schema, and casting to the wrong
field id is a programming error (`DCHECK`). This `ParseField` +
`SelectiveTracePacketDecoder` + `args.field.Cast<...>()` API is the current
one; the older `GetExtensionSlowly` / `ParseTracePacketData` extension-lookup
API is gone.

## Dispatch

`ParseField` is called once per matching `TracePacket`, with `args.field` holding
the registered field that matched. The module registered for two fields
(`process_state_module.cc:80`–`84`), so `args.field.id()` selects the path:

```mermaid
flowchart TD
  P["ParseField(args)"] --> Q{args.field.id()?}
  Q -->|kTrackEventFieldNumber| PATH2["Path 2: reconstruct from track events<br/>(running model)"]
  Q -->|kProcessStateSnapshotFieldNumber| PATH1["Path 1: one-shot snapshot<br/>(seed + emit now)"]
  Q -->|other| RET["return"]
```

The track-event branch is checked first and `return`s
(`process_state_module.cc:181`–`266`); the snapshot branch then guards on the
extension field number (`:270`) and otherwise returns.

### The track-event shim

The process_state_snapshot extension (1002) is a normal unknown field, so the
generic `modules_by_field` dispatch in `ProtoTraceParserImpl::ParseTracePacket`
reaches it directly: it iterates the `SelectiveTracePacketDecoder`'s
`unknown_fields()` and, on the first registered field, calls
`module->ParseField({...})`.

Track events are different. They are sorted and handled in
`ProtoTraceParserImpl::ParseTrackEvent`, so they never reach that generic
dispatch. To still deliver them to non-track modules registered for the
track_event field, `ParseTrackEvent` adds a small shim: it builds a
`SelectiveTracePacketDecoder` over the packet, locates the track_event field,
and calls each registered module (other than the track module itself) with a
`ParseFieldArgs` carrying that track_event field. That shim is the reason our
module receives track events at all.

## Enum-name resolution

A defining feature of this importer is that **enum values are resolved to their
display-name strings here**, so the tables (and the UI) carry no enum maps. The
resolution goes through the generated `<Enum>_Name()` helpers, with the common
prefix stripped for brevity.

The shared helper `InternStripped` (`process_state_module.cc:47`–`59`) takes the
name returned by a `<Enum>_Name()` call and:

- if it is the sentinel `"PBZERO_UNKNOWN_ENUM_VALUE"` (an out-of-range value),
  interns the raw integer as a string instead;
- otherwise strips the leading `prefix_len` characters and interns the rest.

Three resolvers build on it:

- `ProcStateName(value)` (`:89`) — `ProcessStateEnum_Name`, stripping the
  `PROCESS_STATE_` prefix, so e.g. `PROCESS_STATE_TOP` → `"TOP"`.
- `ReasonName(value)` (`:96`) — `OomChangeReasonEnum_Name`, stripping the
  `OOM_ADJ_REASON_` prefix.
- `CapabilityNames(flags)` (`:103`) — decomposes the capability **bitmask**.
  Returns `"none"` for a zero mask. Otherwise it walks bits 0..30; capability
  flag bit `i` corresponds to `ProcessCapabilityEnum` value `i + 1`, so for each
  set bit it looks up `ProcessCapabilityEnum_Name(i + 1)`, strips the
  `PROCESS_CAPABILITY_` prefix, and joins the names with `" | "`. An unknown bit
  is rendered as a `0x…` hex literal.

Because both parsing paths route their enum fields through the same resolvers,
`proc_state` is unified on the **`ProcessStateEnum`** (1000-based) encoding
regardless of which path produced the row — the one-shot producer already emits
`ProcessStateEnum` values via `ActivityManager.processStateAmToProto()`, and the
track-event path carries them natively. There is no longer any dual-encoding
split for the UI to absorb.

## Shared running model

Both paths build the same in-memory model held on the module
(`process_state_module.h:87`–`94`):

- `processes_` — `pid → ProcessTable::Row`
- `services_` — `svc_id → ServiceTable::Row`
- `service_to_id_` — `(uid, component StringId) → svc_id`, the interning map
- `service_bindings_` — `bind_id (or synthetic) → ServiceBindingTable::Row`
- `providers_` — `provider_id → ProviderTable::Row`
- `provider_bindings_` — `synthetic → ProviderBindingTable::Row`

These are `std::map`s, kept ordered so emission is deterministic. Plus the
running cursor fields: `current_ts_`, `current_seq_id_`, `current_reason_`
(an `std::optional<int32_t>`), `next_svc_id_` (starts at 10000), and the
`graph_changed_` dirty flag.

## `EmitSnapshot` — the common sink

Both paths converge on `EmitSnapshot` (`process_state_module.cc:129`). It
materializes the current running model as one snapshot:

```cpp
void ProcessStateModule::EmitSnapshot() {
  if (current_ts_ == -1) {
    return;
  }
  tables::AndroidProcessStateSnapshotTable::Row snap_row;
  snap_row.ts = current_ts_;
  if (current_reason_.has_value()) {
    snap_row.reason = ReasonName(*current_reason_);
  }
  uint32_t snapshot_id = snapshot_table_->Insert(snap_row).id.value;

  for (const auto& [pid, row] : processes_) {
    auto r = row;
    r.snapshot_id = snapshot_id;
    process_table_->Insert(r);
  }
  // ... same for services_, service_bindings_, providers_, provider_bindings_ ...
  graph_changed_ = false;
}
```

The mechanics that matter:

1. It inserts the snapshot header first and captures the new row id
   (`.id.value`). `reason` is written only when `current_reason_` is set, so a
   one-shot snapshot leaves it NULL.
2. It then iterates all five running maps — processes, services, service
   bindings, providers, provider bindings — copies each row, **stamps the
   just-minted `snapshot_id` onto the copy**, and inserts it. The running maps
   themselves are never mutated with the snapshot id, so they stay reusable for
   the next snapshot — this is what lets one running model produce many snapshot
   generations on the reconstruction path.
3. It clears `graph_changed_`, marking the model clean again.
4. The `current_ts_ == -1` guard means "nothing seen yet, nothing to emit."

## Path 1 — one-shot `ProcessStateSnapshot`

This is the `dumpsys activity` case (extension field 1002). The model is fully
rebuilt from the single packet and emitted immediately.

It decodes the extension with
`args.field.Cast<fb::FrameworksBaseTracePacket::kProcessStateSnapshot>()`
(`process_state_module.cc:274`–`275`), then **resets** the cursor and clears
the entire running model (`:277`–`285`):

```cpp
current_ts_ = ts;
current_seq_id_ = -1;
current_reason_.reset();  // a one-shot snapshot has no oom-adj pass reason
processes_.clear();
services_.clear();
service_to_id_.clear();
service_bindings_.clear();
providers_.clear();
provider_bindings_.clear();
```

Clearing is essential: a one-shot snapshot is authoritative, so it must not
inherit stragglers from an earlier reconstruction pass. `current_reason_.reset()`
leaves the snapshot's `reason` column NULL.

It then seeds the maps:

- **Processes** (`:287`–`309`): for each `Process`, it always sets `pid`, `uid`,
  `name`, and `oom_score`. `oom_score` is read **unconditionally** because
  oom_adj 0 is `FOREGROUND_APP_ADJ` and `ProtoOutputStream` omits a zero
  singleton on the wire, so an absent field unambiguously means 0 (comment at
  `:293`–`294`). The optional fields `proc_state` (resolved via `ProcStateName`),
  `capabilities` (resolved via `CapabilityNames`), `persistent`, and
  `adj_source_pid` are filled only behind `p.has_*()` guards, so they become NULL
  when absent.
- **Services** (`:311`–`322`): keyed by the packet's own `Service.id`. So on this
  path `svc_id` is the producer's per-packet id; `name` is the service component.
- **Service bindings** (`:324`–`334`): keyed by a synthetic counter `synth++`,
  but the row keeps the packet's own `service_id` and `foreground`, so the
  binding→service join still resolves within the snapshot.
- **Providers** (`:336`–`347`): keyed by the packet's own `Provider.id`, with
  `owning_pid` and `authority` behind `has_*()` guards. **This is the only path
  that populates providers** — the provider track event has no bind/unbind
  lifecycle.
- **Provider bindings** (`:349`–`359`): keyed by a synthetic counter, keeping the
  packet's `provider_id`, `client_pid`, and `stable`.

Finally it sets `graph_changed_ = true` and calls `EmitSnapshot()` right away
(`:361`–`362`).

## Path 2 — reconstruction from track events

This path never emits per packet. It maintains a running graph from the
`process_state_changed_event` / `service_state_changed_event` track events and
emits a snapshot only when an oom-adj pass completes. (It does **not** touch
providers — those come only from Path 1.)

It first decodes the inner `TrackEvent` —
`TrackEvent::Decoder track_event(args.field.Cast<TracePacket::kTrackEvent>())`
(`process_state_module.cc:182`–`183`) — and looks for the two sub-events via
`track_event.FindField(...)` (`:185`–`186`, `:223`–`224`).

### Process state changes and the flush-before-apply rule

Each `AndroidProcessStateChangedEvent` carries a `seq_id` that ties together all
process changes in one oom_adjuster pass. The module uses a change of `seq_id`
as the snapshot boundary (`:192`–`197`):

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
- `current_reason_` is captured **after** the flush (`:202`–`204`), so the
  just-emitted snapshot keeps the *previous* pass's reason, and the new reason
  applies to the snapshot that the *next* boundary will emit. All events in a
  pass share one reason.

Then it updates the process row in place (`:206`–`220`): `pid` always, `uid`
behind a `has_*()` guard, `oom_score` from `cur_oom_score()`, `proc_state` from
`cur_proc_state()` via `ProcStateName`, and `capabilities` from
`cur_capability_flags()` via `CapabilityNames`. It sets `graph_changed_ = true`.
Because `proc_state` is resolved through the same `ProcessStateEnum`-based
helper as Path 1, the stored name matches the one-shot path exactly.

### Service bind / unbind

`AndroidServiceStateChangedEvent` reconstructs the live binding graph by
`action` (`:223`–`264`):

- **`ACTION_BIND`** — interns the service by `(uid, component_name)` into
  `service_to_id_`. On a miss it allocates a synthetic `svc_id = next_svc_id_++`,
  records a service row (`owning_pid = pid`, `name = component`), and stores it;
  on a hit it reuses the existing id. So repeated binds to the same service
  collapse onto one node. It then adds a service-binding row keyed by the event's
  `bind_id`, with `client_pid = caller_pid` and `foreground` from
  `flag_foreground_service`.
- **`ACTION_UNBIND`** — `service_bindings_.erase(s.bind_id())`, removing that
  edge.

Both set `graph_changed_ = true`. Keying bindings by `bind_id` is what makes
unbind a precise inverse of bind.

### Flushing the tail

A pass boundary only fires when the *next* pass starts, so the final pass would
never be emitted on its own. `OnEventsFullyExtracted`
(`process_state_module.cc:168`) closes that gap at end of trace:

```cpp
void ProcessStateModule::OnEventsFullyExtracted() {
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
  participant M as ProcessStateModule
  participant T as intrinsic tables

  TP->>M: TrackEvent (process_state, seq=N)
  Note over M: seq N != current_seq_id_
  M->>T: EmitSnapshot() (prev pass, prev reason)
  Note over M: current_seq_id_=N; capture new reason
  M->>M: update processes_[pid]
  TP->>M: TrackEvent (service ACTION_BIND)
  M->>M: intern svc; add service_bindings_[bind_id]
  TP->>M: TrackEvent (service ACTION_UNBIND)
  M->>M: service_bindings_.erase(bind_id)
  TP->>M: TrackEvent (process_state, seq=N+1)
  M->>T: EmitSnapshot() (pass N)
  TP-->>M: OnEventsFullyExtracted()
  M->>T: EmitSnapshot() (final pass, if dirty)
```

## Why two paths

The two paths target two capture styles. The one-shot path is for an explicit
`dumpsys activity` snapshot — authoritative, complete, emitted once, and the
**only** source of provider / provider-binding rows. The reconstruction path is
for continuous tracing where the device streams oom-adj and service-binding
events; the importer rebuilds the graph and snapshots it once per oom-adj pass
so the UI gets a coherent timeline of graph generations rather than a flood of
individual deltas. Both feed identical tables — and both resolve enum values to
the same name strings — so everything downstream (the [tables](02-tables.md) and
the UI relations) is path-agnostic.
