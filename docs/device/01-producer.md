# The device-side producer: `ActivityDumpsysDataSource`

This page is a deep dive on the AOSP component that originates everything the
Process State Explorer renders: a Perfetto data source that, once per tracing
session, captures one snapshot of ActivityManager's process/service graph (the
data behind `dumpsys activity`) and writes it straight into the trace as a
single `TracePacket`. From there the
[`activity_manager_importer`](../trace-processor/01-overview.md) plugin decodes
it; nothing else runs on device.

The whole component is one file:
`frameworks/base/services/core/java/com/android/server/am/ActivityDumpsysDataSource.java`.
It lives in `com.android.server.am` deliberately — being in the same package as
`ActivityManagerService` (AMS) is what lets it read AM internals (`mProcessList`,
`mServices`, `ProcessRecord`, `ServiceRecord`, …) with no new accessors, keeping
the AMS-side change to a single registration call. This code is **AOSP-only**: it
does not exist in the perfetto fork. The perfetto tree carries only the wire
schema (`frameworks_base_trace_packet.proto`) and the importer.

## Shape: a one-shot `DataSource`

The class extends Perfetto's Java `DataSource` and is named
`android.activity_dumpsys`:

```java
public final class ActivityDumpsysDataSource
        extends DataSource<ActivityDumpsysDataSource.Instance, Void, Void> {
    static final String DATA_SOURCE_NAME = "android.activity_dumpsys";
```
(`ActivityDumpsysDataSource.java:61`–`64`)

The three type parameters are `<Instance, Void, Void>`: a custom per-session
`Instance`, and no typed config or incremental-state objects (this source needs
neither). When a tracing session that enables `android.activity_dumpsys` starts,
Perfetto creates one `Instance`; on stop it tears it down.

### `registerOnce` — register exactly once, stay alive forever

```java
private static ActivityDumpsysDataSource sInstance;

public static synchronized void registerOnce(ActivityManagerService ams) {
    if (sInstance == null) {
        sInstance = new ActivityDumpsysDataSource(ams);
    }
}
```
(`ActivityDumpsysDataSource.java:96`, `113`–`117`)

A data source must be registered with the Perfetto service exactly once for the
lifetime of the process. `registerOnce` is idempotent and the static `sInstance`
field keeps the object (and its registration) alive for the life of
`system_server`. The constructor does three things: stash the `AMS` reference,
spin up a dedicated `HandlerThread`, and call `register(DataSourceParams.DEFAULTS)`
(`:103`–`110`). Registration is cheap and, crucially, does no AM work — the walk
only happens for a *bound instance*, so this is free when nobody is tracing.

This is the one piece of AOSP wiring required: `ActivityManagerService` must call
`ActivityDumpsysDataSource.registerOnce(this)` once during startup (after the
Perfetto producer is up). That single line is the entire integration surface.

### `createInstance` and `Instance.onStart`

```java
@Override
public Instance createInstance(ProtoInputStream config, int instanceIdx) {
    return new Instance(this, instanceIdx);
}
```
(`:119`–`122`)

Perfetto calls `createInstance` when a session enabling this source starts. The
`Instance` does only one thing — on start, it asks the parent to emit:

```java
protected void onStart(android.tracing.perfetto.StartCallbackArguments args) {
    mParent.scheduleEmit();
}
```
(`:245`–`248`)

## Why a dedicated thread, and why defer

`onStart` runs on Perfetto's callback thread. The snapshot walk
(`writeActivityManagerState`) does two things that make running it inline a bad
idea, so `scheduleEmit` posts it onto a private `HandlerThread`:

```java
void scheduleEmit() {
    mHandler.post(this::emit);
}
```
(`:129`–`131`)

The `HandlerThread` is created in the constructor and named `"ActivityDumpsysDS"`
(`:106`–`108`). There are two reasons for it:

1. **Lock safety.** `writeActivityManagerState` does
   `synchronized (mAms)` and walks AM data structures while holding the AMS
   lock. The AMS lock is the most contended lock in `system_server`; you do not
   want to acquire it from Perfetto's callback thread, where blocking could stall
   Perfetto's own machinery. A dedicated thread isolates that.

2. **Binding race.** The deferral also lets the `Instance` finish binding before
   `trace()` runs. As the comment on `scheduleEmit` notes, a `trace()` issued
   *synchronously* from `onStart` races the instance binding and may find no
   instance — so it would silently drop the packet. Posting onto the handler
   yields, giving the binding time to complete (`:124`–`128`).

## Emitting the packet

`emit` runs inside `trace()`, the standard Perfetto pattern for "do work only if
this source is actually being recorded":

```java
private void emit() {
    trace((ctx) -> {
        try (Instance inst = ctx.getDataSourceInstanceLocked()) {
            if (inst == null) {
                return;
            }
            final ProtoOutputStream os = ctx.newTracePacket();
            os.write(TP_TIMESTAMP, SystemClock.elapsedRealtimeNanos());
            final long token = os.start(TP_ACTIVITY_MANAGER_STATE);
            writeActivityManagerState(os);
            os.end(token);
        } catch (Throwable t) {
            Slog.w(TAG, "emit failed", t);
        }
    });
}
```
(`:134`–`149`)

`getDataSourceInstanceLocked()` returns `null` if the session is gone — the
`if (inst == null) return;` guard makes `emit` a no-op when not tracing.
`newTracePacket()` opens a fresh `TracePacket`. Two fields are written into it:

- `TP_TIMESTAMP` (field **8**) set to `SystemClock.elapsedRealtimeNanos()` — this
  is what places the snapshot on the trace timeline (at t0 of the session).
- `TP_ACTIVITY_MANAGER_STATE` (field **1002**), opened as a nested message with
  `os.start(...)` and closed with `os.end(token)`. Everything between the start
  and end token is the `ActivityManagerState` body.

The whole `trace` lambda is wrapped in `try/catch (Throwable)` that logs and
swallows — a malformed AM walk must never crash `system_server` or the trace.

## Writing raw ProtoStream field ids

The producer does not use generated proto stubs. Every field is a hand-assembled
constant of the form `FIELD_TYPE_* | FIELD_COUNT_* | <number>`:

```java
private static final long TP_TIMESTAMP = FIELD_TYPE_UINT64 | FIELD_COUNT_SINGLE | 8;
private static final long TP_ACTIVITY_MANAGER_STATE =
        FIELD_TYPE_MESSAGE | FIELD_COUNT_SINGLE | 1002;
private static final long AMS_PROCESSES = FIELD_TYPE_MESSAGE | FIELD_COUNT_REPEATED | 1;
...
private static final long P_PID = FIELD_TYPE_INT32 | FIELD_COUNT_SINGLE | 1;
```
(`:66`–`94`)

These are passed directly to `ProtoOutputStream.write(...)`, `start(...)`, and
`end(...)`. The encoding (`type | count | number`) is exactly what generated
`ProtoStream` constants would expand to — so the wire bytes are identical to what
a generated stub would produce — but writing them by hand means the producer
**compiles and runs on older trees that have no generated code** for
`ActivityManagerState`. There is no build-time dependency on the perfetto proto;
the field numbers in this file and in
[`frameworks_base_trace_packet.proto`](02-proto-schema.md) are the only contract.
That contract is verified in the next page.

## The AM walk

`writeActivityManagerState` holds the AMS lock and walks three things: the LRU
process list (graph nodes), the service map (nodes that bindings point to), and
each service's connections (edges):

```java
private void writeActivityManagerState(ProtoOutputStream os) {
    synchronized (mAms) {
        final ArrayList<ProcessRecord> procs =
                mAms.mProcessList.getLruProcessesLOSP();
        for (int i = 0; i < procs.size(); i++) { ... }   // Process nodes
        ...                                               // Service nodes
        ...                                               // Binding edges
    }
}
```
(`:157`–`234`)

The process loop and the per-field `has_*`-style guards are detailed in
[the proto schema page](02-proto-schema.md); the two-pass service/binding logic
(id assignment then edges) is the subject of
[the service bindings page](03-service-bindings.md).

## End-to-end sequence

```mermaid
sequenceDiagram
    participant Perfetto as Perfetto service
    participant DS as ActivityDumpsysDataSource
    participant Inst as Instance
    participant HT as HandlerThread "ActivityDumpsysDS"
    participant AMS as ActivityManagerService

    Note over DS: registerOnce(ams) at system_server start
    Perfetto->>DS: createInstance(config, idx)
    DS-->>Perfetto: new Instance
    Perfetto->>Inst: onStart(args)  [callback thread]
    Inst->>DS: scheduleEmit()
    DS->>HT: mHandler.post(emit)
    Note over Perfetto,Inst: instance finishes binding
    HT->>DS: emit()  [dedicated thread]
    DS->>DS: trace(ctx -> ...)
    DS->>DS: newTracePacket(); write(TP_TIMESTAMP)
    DS->>DS: start(TP_ACTIVITY_MANAGER_STATE)
    DS->>AMS: writeActivityManagerState(os) [synchronized(mAms)]
    AMS-->>DS: process/service/binding fields
    DS->>DS: end(token)
    Note over DS: packet handed to Perfetto buffer
```

## Takeaways

- One file, one packet, one snapshot at session start — anchored at t0 by the
  packet timestamp.
- A dedicated `HandlerThread` keeps the AMS-lock-holding walk off Perfetto's
  callback thread and dodges the instance-binding race.
- Raw `type | count | number` field constants make it buildable on trees with no
  generated proto. The field numbers are the only contract with the importer.
- AOSP-only; the sole AMS change is one `registerOnce` call.

Next: [the wire schema](02-proto-schema.md) it produces, then
[how service/binding edges are captured](03-service-bindings.md).
