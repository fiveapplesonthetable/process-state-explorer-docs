# The wire schema: `ProcessStateSnapshot`

This page is the full reference for the proto the
[producer](01-producer.md) writes and the
[importer](../trace-processor/01-overview.md) reads. It lives at
`protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_trace_packet.proto`
in the perfetto tree. There are no generated stubs involved on the device side —
the producer hand-writes these field numbers — so this schema *is* the contract.
Getting a field number or type wrong here silently corrupts the decode.

## Where field 1002 sits

`ProcessStateSnapshot` is not a top-level packet type. It is carried as an
*extension* of `perfetto.protos.TracePacket`, declared inside the
`FrameworksBaseTracePacket` message:

```proto
message FrameworksBaseTracePacket {
  extend perfetto.protos.TracePacket {
    optional AppWakelockBundle app_wakelock_bundle = 116;
    optional VideoFrame video_frame = 1000;
    optional VideoFrameError video_frame_error = 1001;
    // Process / service / provider importance graph snapshot (dumpsys
    // activity).
    optional ProcessStateSnapshot process_state_snapshot = 1002;
  }
}
```
(`frameworks_base_trace_packet.proto:175`–`184`)

So the frameworks/base team owns a small block of `TracePacket` field numbers.
Knowing the siblings keeps the number space clear and avoids collisions when you
add a field:

| Extension field | Number | Purpose |
| --- | ---: | --- |
| `app_wakelock_bundle` | 116 | App wakelock acquire/release events |
| `video_frame` | 1000 | Per-display encoded video frames |
| `video_frame_error` | 1001 | Per-stream video capture failures |
| `process_state_snapshot` | **1002** | **Process/service/provider importance graph snapshot** |

On the wire, a packet carrying field 1002 is just a normal `TracePacket` with an
extra length-delimited field; trace_processor's extension machinery routes it to
the `process_state_importer` plugin. The producer writes the matching
`TP_PROCESS_STATE_SNAPSHOT = FIELD_TYPE_MESSAGE | FIELD_COUNT_SINGLE | 1002`
constant (`ProcessStateSnapshotDataSource.java:71`–`72`).

## `ProcessStateSnapshot`

A self-contained snapshot — deliberately compact, only what the explorer renders,
so the importer needs no vendored full AMS proto. It is the snapshot counterpart
to the incremental
`Android{Process,Service,Provider}StateChangedEvent` track events: a process node
carries the same fields those events do, and the bindings mirror the
service / provider connection edges.

| Field | Number | Type | Meaning |
| --- | ---: | --- | --- |
| `processes` | 1 | `repeated Process` | Process nodes |
| `services` | 2 | `repeated Service` | Service nodes |
| `service_bindings` | 3 | `repeated ServiceBinding` | Client→service edges |
| `providers` | 4 | `repeated Provider` | Content-provider nodes |
| `provider_bindings` | 5 | `repeated ProviderBinding` | Client→provider edges |

(`frameworks_base_trace_packet.proto:121`, `168`–`172`)

### The enum-int-with-comment convention

Two `Process` fields (`proc_state`, `capability_flags`) carry the integer value
of an Android enum, but the proto declares them as plain `int32` with a comment
naming the enum, rather than importing the enum type. That keeps this schema free
of any dependency on the AMS enum protos:

- `proc_state` is *"Current process state; values of `ProcessStateEnum`"* — the
  producer normalises AMS's internal ordinal through
  `ActivityManager.processStateAmToProto(...)` first.
- `capability_flags` is *"Bitmask of `ProcessCapabilityEnum` (bit i set =>
  capability with enum value i+1 is granted)"*.

The importer resolves both to human-readable names via the generated
`ProcessStateEnum_Name()` / `ProcessCapabilityEnum_Name()` helpers, so the names
never live in this proto. The snapshot's `reason` (when reconstructed from the
event stream) is resolved the same way via `OomChangeReasonEnum_Name()`. See
[the importer overview](../trace-processor/01-overview.md).

### `Process` (a graph node)

| Field | Number | Type | Producer source | Meaning |
| --- | ---: | --- | --- | --- |
| `pid` | 1 | `int32` | `pr.getPid()` | Process id |
| `uid` | 2 | `int32` | `pr.uid` | Process uid |
| `name` | 3 | `string` | `pr.processName` | Process name (written only if non-null) |
| `oom_score` | 4 | `int32` | `pr.getCurAdj()` | oom_adj score, lower = more important (written **unconditionally**) |
| `proc_state` | 5 | `int32` | `processStateAmToProto(pr.getCurProcState())` | `ProcessStateEnum` value |
| `capability_flags` | 6 | `int32` | `pr.getCurCapability()` | `ProcessCapabilityEnum` bitmask |
| `persistent` | 7 | `bool` | `pr.isPersistent()` | Persistent (system) process |
| `adj_source_pid` | 8 | `int32` | `((ProcessRecord) adjSource).getPid()` | Pid keeping this one alive (oom-adj source); 0/absent if none |

(proto: `:123`–`139`; producer: `ProcessStateSnapshotDataSource.java:184`–`199`)

There is **no `adj_tier` field** — the old free-string oom-adj tier label was
dropped. The tier is derivable from `oom_score`, and the `proc_state` /
`capability_flags` enums carry the structured importance information.
`adj_source_pid` is snapshot-only (not present in the incremental events).

### `Service` (a node referenced by service bindings)

| Field | Number | Type | Producer source | Meaning |
| --- | ---: | --- | --- | --- |
| `id` | 1 | `int32` | per-snapshot counter | Unique within this packet; referenced by `ServiceBinding.service_id` |
| `owning_pid` | 2 | `int32` | `sr.app.getPid()` (0 if no host) | Pid hosting the service |
| `name` | 3 | `string` | `sr.shortInstanceName` | Component / short instance name (written only if non-null) |
| `foreground_service_type` | 4 | `int32` | `sr.foregroundServiceType` | Bitmask of `ServiceInfo.FOREGROUND_SERVICE_TYPE_*` (0 if not an FGS) |

(proto: `:141`–`148`; producer: `:218`–`228`)

The `name` field was renamed from the old `short_name`, and
`foreground_service_type` is new — it puts the FGS-type classification (DATA_SYNC,
LOCATION, CAMERA, …) directly on the service node.

### `ServiceBinding` (a graph edge)

| Field | Number | Type | Producer source | Meaning |
| --- | ---: | --- | --- | --- |
| `client_pid` | 1 | `int32` | `client.getPid()` | Pid of the binding client |
| `service_id` | 2 | `int32` | `serviceId` | The bound `Service.id` **in this same packet** |
| `foreground` | 3 | `bool` | `cr.getFlags() & Context.BIND_FOREGROUND_SERVICE` | Bound foreground |

(proto: `:149`–`154`; producer: `:243`–`248`)

The message was renamed from the old `Binding` to `ServiceBinding`, paralleling
the new `ProviderBinding`. The `service_id` cross-reference being *per-packet* is
central to how edges are resolved; that mechanism is the subject of
[the service bindings page](03-service-bindings.md).

### `Provider` (a node referenced by provider bindings)

| Field | Number | Type | Producer source | Meaning |
| --- | ---: | --- | --- | --- |
| `id` | 1 | `int32` | per-snapshot counter | Unique within this packet; referenced by `ProviderBinding.provider_id` |
| `owning_pid` | 2 | `int32` | `cpr.proc.getPid()` (0 if no host) | Pid hosting the provider |
| `authority` | 3 | `string` | `cpr.info.authority` | Content-provider authority (written only if non-null) |

(proto: `:155`–`161`; producer: `:270`–`279`)

### `ProviderBinding` (a graph edge)

| Field | Number | Type | Producer source | Meaning |
| --- | ---: | --- | --- | --- |
| `client_pid` | 1 | `int32` | `conn.client.getPid()` | Pid of the binding client |
| `provider_id` | 2 | `int32` | `providerId` | The referenced `Provider.id` **in this same packet** |
| `stable` | 3 | `bool` | `conn.stableCount() > 0` | A stable provider connection |

(proto: `:162`–`167`; producer: `:288`–`293`)

`Provider` / `ProviderBinding` are the proto half of the
[provider bindings feature](04-provider-bindings.md) — now implemented end to
end, no longer a gap.

## The zero-value gotcha

`ProtoOutputStream` (like proto2/proto3 encoders generally) **omits
zero-valued singleton scalar fields on the wire**. A field that holds its
default never gets serialized; on decode it comes back as 0 / empty. There is no
on-the-wire way to tell "explicitly 0" from "absent". This matters because some
of these fields have a *meaningful* zero.

The clearest case is `oom_score`. oom_adj `0` is `FOREGROUND_APP_ADJ` — a real,
important tier, not "unknown". If the producer guarded it behind a non-zero check
it would drop exactly the foreground processes. So the producer writes it
**unconditionally**:

```java
os.write(P_OOM_SCORE, pr.getCurAdj());        // always written
```
(`ProcessStateSnapshotDataSource.java:190`)

and the importer reads it unconditionally too. The corresponding table column
documents this — `oom_score` is `CppOptional(CppInt32())` but populated for every
row from a dumpsys snapshot.

Contrast that with fields where absence is genuinely "not applicable", which the
producer guards with `has_*`-style null checks so they simply don't appear:

```java
if (pr.processName != null) { os.write(P_NAME, pr.processName); }            // :187
...
final Object adjSource = pr.getAdjSource();
if (adjSource instanceof ProcessRecord) {
    os.write(P_ADJ_SOURCE_PID, ((ProcessRecord) adjSource).getPid());        // :197
}
```

For `adj_source_pid`, "no source" and "source is pid 0" are not distinguishable
post-decode, but pid 0 is never a real client, so absent==0=="none" is safe and
the proto comment says so directly: *"0 if none"* (`:138`). Service `name` and
provider `authority` are likewise written only when non-null
(`:223`–`225`, `:275`–`277`).

**Rule of thumb when adding a field:** if zero is a meaningful value, write it
unconditionally and read it unconditionally; otherwise guard it and treat
absent as "unset". See [add a field](../guides/01-add-a-field.md).

## Proto field → intrinsic table column

The importer lands each field into an `__intrinsic_android_process_state_*`
table. The mapping is almost 1:1; note the rename where the table differs from
the proto, and that the two enum-valued ints become resolved name strings.

| Proto | Intrinsic table.column | Note |
| --- | --- | --- |
| `Process.pid` | `…process_state_process.pid` | |
| `Process.uid` | `…process_state_process.uid` | |
| `Process.name` | `…process_state_process.name` | |
| `Process.oom_score` | `…process_state_process.oom_score` | meaningful 0 |
| `Process.proc_state` | `…process_state_process.proc_state` | int → `ProcessStateEnum_Name` string |
| `Process.capability_flags` | `…process_state_process.capabilities` | bitmask → `" | "`-joined names |
| `Process.persistent` | `…process_state_process.persistent` | bool → int32 (1/0) |
| `Process.adj_source_pid` | `…process_state_process.adj_source_pid` | |
| `Service.id` | `…process_state_service.svc_id` | **renamed** `id` → `svc_id` |
| `Service.owning_pid` | `…process_state_service.owning_pid` | |
| `Service.name` | `…process_state_service.name` | |
| `ServiceBinding.client_pid` | `…process_state_service_binding.client_pid` | |
| `ServiceBinding.service_id` | `…process_state_service_binding.service_id` | refs `…service.svc_id` |
| `ServiceBinding.foreground` | `…process_state_service_binding.foreground` | bool → int32 |
| `Provider.id` | `…process_state_provider.provider_id` | |
| `Provider.owning_pid` | `…process_state_provider.owning_pid` | |
| `Provider.authority` | `…process_state_provider.authority` | |
| `ProviderBinding.client_pid` | `…process_state_provider_binding.client_pid` | |
| `ProviderBinding.provider_id` | `…process_state_provider_binding.provider_id` | refs `…provider.provider_id` |
| `ProviderBinding.stable` | `…process_state_provider_binding.stable` | bool → int32 |

(table defs:
`src/trace_processor/plugins/process_state_importer/tables.py:57`–`177`)

Note that `Service.foreground_service_type` is on the wire and decoded by the
importer; the table set does not yet surface it as its own column (the UI
`_ps_service` view selects `svc_id`, `owning_pid`, `name`).

Every process/service/provider/binding row also carries a `snapshot_id` foreign
key into `__intrinsic_android_process_state_snapshot` (one row per packet, holding
the `ts` from field 8 and an optional `reason`) — there is no proto field for it;
the importer synthesizes it per packet (`tables.py:31`–`54`). The UI view layer
(`relations.ts`) is now a plain rename projection with no enum logic of its own,
because the enum fields already arrive as resolved names — see
[the importer tables](../trace-processor/02-tables.md).
