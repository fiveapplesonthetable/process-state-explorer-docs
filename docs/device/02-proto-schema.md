# The wire schema: `ActivityManagerState`

This page is the full reference for the proto the
[producer](01-producer.md) writes and the
[importer](../trace-processor/01-overview.md) reads. It lives at
`protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_trace_packet.proto`
in the perfetto tree. There are no generated stubs involved on the device side —
the producer hand-writes these field numbers — so this schema *is* the contract.
Getting a field number or type wrong here silently corrupts the decode.

## Where field 1002 sits

`ActivityManagerState` is not a top-level packet type. It is carried as an
*extension* of `perfetto.protos.TracePacket`, declared inside the
`FrameworksBaseTracePacket` message:

```proto
message FrameworksBaseTracePacket {
  extend perfetto.protos.TracePacket {
    optional AppWakelockBundle app_wakelock_bundle = 116;
    optional VideoFrame video_frame = 1000;
    optional VideoFrameError video_frame_error = 1001;
    // ActivityManager process/service graph snapshot (dumpsys activity).
    optional ActivityManagerState activity_manager_state = 1002;
  }
}
```
(`frameworks_base_trace_packet.proto:149`–`157`)

So the frameworks/base team owns a small block of `TracePacket` field numbers.
Knowing the siblings keeps the number space clear and avoids collisions when you
add a field:

| Extension field | Number | Purpose |
| --- | ---: | --- |
| `app_wakelock_bundle` | 116 | App wakelock acquire/release events |
| `video_frame` | 1000 | Per-display encoded video frames |
| `video_frame_error` | 1001 | Per-stream video capture failures |
| `activity_manager_state` | **1002** | **AM process/service graph snapshot** |

On the wire, a packet carrying field 1002 is just a normal `TracePacket` with an
extra length-delimited field; trace_processor's extension machinery routes it to
the `activity_manager_importer` plugin. The producer writes the matching
`TP_ACTIVITY_MANAGER_STATE = FIELD_TYPE_MESSAGE | FIELD_COUNT_SINGLE | 1002`
constant (`ActivityDumpsysDataSource.java:68`).

## `ActivityManagerState`

A self-contained snapshot — deliberately compact, only what the explorer renders,
so the importer needs no vendored full AMS proto.

| Field | Number | Type | Meaning |
| --- | ---: | --- | --- |
| `processes` | 1 | `repeated Process` | Process nodes |
| `services` | 2 | `repeated Service` | Service nodes |
| `bindings` | 3 | `repeated Binding` | Client→service edges |

(`frameworks_base_trace_packet.proto:115`, `144`–`146`)

### `Process` (a graph node)

| Field | Number | Type | Producer source | Meaning |
| --- | ---: | --- | --- | --- |
| `pid` | 1 | `int32` | `pr.getPid()` | Process id |
| `uid` | 2 | `int32` | `pr.uid` | Process uid |
| `name` | 3 | `string` | `pr.processName` | Process name (written only if non-null) |
| `cur_adj` | 4 | `int32` | `pr.getCurAdj()` | Current oom_adj score (written **unconditionally**) |
| `adj_tier` | 5 | `string` | `pr.getAdjType()` | Short oom-adj tier label, e.g. `fg`/`svc`/`cch` |
| `persistent` | 6 | `bool` | `pr.isPersistent()` | Persistent (system) process |
| `adj_source_pid` | 7 | `int32` | `((ProcessRecord) adjSource).getPid()` | Pid keeping this one alive (oom-adj source); 0/absent if none |
| `cur_proc_state` | 8 | `int32` | `pr.getCurProcState()` | `ActivityManager.PROCESS_STATE_*` |

(proto: `:117`–`130`; producer: `ActivityDumpsysDataSource.java:163`–`180`)

### `Service` (a node referenced by bindings)

| Field | Number | Type | Producer source | Meaning |
| --- | ---: | --- | --- | --- |
| `id` | 1 | `int32` | per-snapshot counter | Unique within this packet; referenced by `Binding.service_id` |
| `owning_pid` | 2 | `int32` | `sr.app.getPid()` (0 if no host) | Pid hosting the service |
| `short_name` | 3 | `string` | `sr.shortInstanceName` | Short service name (written only if non-null) |

(proto: `:132`–`137`; producer: `:200`–`209`)

### `Binding` (a graph edge)

| Field | Number | Type | Producer source | Meaning |
| --- | ---: | --- | --- | --- |
| `client_pid` | 1 | `int32` | `client.getPid()` | Pid of the binding client |
| `service_id` | 2 | `int32` | `serviceId` | The bound `Service.id` **in this same packet** |
| `foreground` | 3 | `bool` | `cr.getFlags() & Context.BIND_FOREGROUND_SERVICE` | Bound foreground |

(proto: `:139`–`143`; producer: `:224`–`229`)

The `service_id` cross-reference being *per-packet* is central to how edges are
resolved; that mechanism is the subject of
[the service bindings page](03-service-bindings.md).

## The zero-value gotcha

`ProtoOutputStream` (like proto2/proto3 encoders generally) **omits
zero-valued singleton scalar fields on the wire**. A field that holds its
default never gets serialized; on decode it comes back as 0 / empty. There is no
on-the-wire way to tell "explicitly 0" from "absent". This matters because some
of these fields have a *meaningful* zero.

The clearest case is `cur_adj`. oom_adj `0` is `FOREGROUND_APP_ADJ` — a real,
important tier, not "unknown". If the producer guarded it behind a non-zero check
it would drop exactly the foreground processes. So the producer writes it
**unconditionally**:

```java
os.write(P_CUR_ADJ, pr.getCurAdj());        // always written
```
(`ActivityDumpsysDataSource.java:169`)

and the importer reads it unconditionally too. The corresponding table column
documents this — `cur_adj` is `CppOptional(CppInt32())` but populated for every
row from a dumpsys snapshot.

Contrast that with fields where absence is genuinely "not applicable", which the
producer guards with `has_*`-style null checks so they simply don't appear:

```java
if (pr.processName != null) { os.write(P_NAME, pr.processName); }       // :166
...
if (adjType != null)        { os.write(P_ADJ_TIER, adjType); }          // :171
...
final Object adjSource = pr.getAdjSource();
if (adjSource instanceof ProcessRecord) {
    os.write(P_ADJ_SOURCE_PID, ((ProcessRecord) adjSource).getPid());   // :177
}
```

For `adj_source_pid`, "no source" and "source is pid 0" are not distinguishable
post-decode, but pid 0 is never a real client, so absent==0=="none" is safe and
the proto comment says so directly: *"0 if none"* (`:125`). Service `short_name`
is likewise written only when non-null (`:205`–`207`).

**Rule of thumb when adding a field:** if zero is a meaningful value, write it
unconditionally and read it unconditionally; otherwise guard it and treat
absent as "unset". See [add a field](../guides/01-add-a-field.md).

## Proto field → intrinsic table column

The importer lands each field into an `__intrinsic_android_am_*` table. The
mapping is almost 1:1; note the two renames where the table differs from the
proto.

| Proto | Intrinsic table.column | Note |
| --- | --- | --- |
| `Process.pid` | `__intrinsic_android_am_process.pid` | |
| `Process.uid` | `…am_process.uid` | |
| `Process.name` | `…am_process.name` | |
| `Process.cur_adj` | `…am_process.cur_adj` | meaningful 0 |
| `Process.adj_tier` | `…am_process.adj_tier` | |
| `Process.persistent` | `…am_process.persistent` | bool → int32 (1/0) |
| `Process.adj_source_pid` | `…am_process.adj_source_pid` | |
| `Process.cur_proc_state` | `…am_process.cur_proc_state` | |
| `Service.id` | `…am_service.svc_id` | **renamed** `id` → `svc_id` |
| `Service.owning_pid` | `…am_service.owning_pid` | |
| `Service.short_name` | `…am_service.short_name` | |
| `Binding.client_pid` | `…am_binding.client_pid` | |
| `Binding.service_id` | `…am_binding.service_id` | refs `am_service.svc_id` |
| `Binding.foreground` | `…am_binding.foreground` | bool → int32 |

(table defs: `src/trace_processor/plugins/activity_manager_importer/tables.py:53`–`127`)

Every process/service/binding row also carries a `snapshot_id` foreign key into
`__intrinsic_android_am_snapshot` (one row per packet, holding the `ts` from
field 8 and an optional `reason`) — there is no proto field for it; the importer
synthesizes it per packet (`tables.py:28`–`50`). Note also that the table column
is `adj_tier`; the UI view later renames it to `adj_type`, and the proto
`foreground` becomes the view column `flag_foreground_service` — see
[the importer tables](../trace-processor/02-tables.md).

## No provider message — by design (a gap)

There is **no provider sub-message** in this proto. `ActivityManagerState`
carries `Process`, `Service`, and `Binding` only — content-provider bindings are
not on the wire at all. The UI's `_ps_provider` / `_ps_provider_binding` are
empty placeholder relations. Closing this requires a coordinated change across
all three layers (a new sub-message and field number here, importer parsing +
tables, and UI views); that is exactly the worked example in
[add provider bindings](../guides/02-add-provider-bindings.md), and the
device-side half is sketched in
[the service bindings page](03-service-bindings.md#what-is-missing-providers).
