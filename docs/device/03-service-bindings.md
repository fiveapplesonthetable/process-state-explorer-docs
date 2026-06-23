# Capturing service and binding edges

The [producer](01-producer.md) turns ActivityManager's service graph into two
proto repeated fields: `Service` nodes and `ServiceBinding` edges. This page is a
deep dive on the service half of `writeProcessStateSnapshot`
(`frameworks/base/services/core/java/com/android/server/am/ProcessStateSnapshotDataSource.java:202`–`251`)
— how it assigns per-snapshot service ids, walks AMS to find services and their
clients, and emits the edges. It assumes no prior knowledge of AMS internals. The
parallel provider walk is covered in
[content-provider bindings](04-provider-bindings.md).

## A 60-second tour of the AMS objects

The walk touches four AMS record types. You only need a high-level model:

- **`ProcessRecord`** — AMS's bookkeeping for one running app process: its pid,
  uid, process name, oom-adj, and what's keeping it alive. These become the
  `Process` nodes (see [the proto schema](02-proto-schema.md)).
- **`ServiceRecord`** — bookkeeping for one *service instance* (a started or
  bound `android.app.Service`): which process hosts it (`sr.app`), its name
  (`sr.shortInstanceName`), its foreground-service type
  (`sr.foregroundServiceType`), and the set of clients connected to it. These
  become `Service` nodes.
- **`ConnectionRecord`** — one *connection* from a client to a service. It is the
  record behind a `bindService()` call: it carries the bind flags and a link to
  the binding it belongs to. These become `ServiceBinding` edges.
- **`ConnectionRecord.binding`** is an `AppBindRecord`, whose `client` field is
  the **client `ProcessRecord`** — the process that called `bindService`. That
  client's pid is what an edge points *from*.

So an edge is: *client `ProcessRecord`* → (via `ConnectionRecord`/binding) →
*`ServiceRecord`* → hosted by its owning *`ProcessRecord`*. The producer encodes
that as `ServiceBinding{ client_pid, service_id, foreground }`, where
`service_id` identifies a `Service` node emitted in the same packet.

## Why per-snapshot ids

A `ServiceBinding` must reference its `Service`. `ServiceRecord` has no small
stable integer that's convenient and safe to put on the wire, and we don't want
to leak or depend on process-global identifiers. Instead the producer mints a
fresh, densely-numbered id for each `ServiceRecord` *within this one snapshot*,
using an `IdentityHashMap` keyed by object identity:

```java
final IdentityHashMap<ServiceRecord, Integer> serviceIds = new IdentityHashMap<>();
final ArrayList<ServiceRecord> services = new ArrayList<>();
```
(`:204`–`205`)

`IdentityHashMap` keys on reference identity (`==`), not `equals()` — exactly
right here, since two distinct `ServiceRecord` objects are always distinct
services even if some fields coincide, and it avoids calling `equals`/`hashCode`
on AMS objects under the lock. The ids are meaningful **only inside the packet
that defines them** (`Service.id` field 1 ←→ `ServiceBinding.service_id`
field 2). The proto comment states this contract: *"Per-snapshot id, unique
within this packet."* (`frameworks_base_trace_packet.proto:143`). The importer
preserves this by scoping the join to a `snapshot_id`
(`__intrinsic_android_process_state_service_binding.service_id` →
`__intrinsic_android_process_state_service.svc_id` within the same snapshot — see
[the tables](../trace-processor/02-tables.md)).

## The two-pass structure

The code runs three loops in two logical passes: **(1) discover + id + emit
every service**, then **(2) emit edges referencing those ids**. The ids must all
exist before any edge is written, because an edge can point at any service.

### Pass 1a — discover services and assign ids

AMS keeps services in `mServices.mServiceMap`, a `SparseArray` keyed by user id;
each entry's `mServicesByInstanceName` is an `ArrayMap` from instance name to
`ServiceRecord`. The producer flattens both into a stable `services` list,
assigning ids `1..N` in iteration order:

```java
final SparseArray<ActiveServices.ServiceMap> maps = mAms.mServices.mServiceMap;
for (int u = 0; u < maps.size(); u++) {
    final ArrayMap<?, ServiceRecord> byName = maps.valueAt(u).mServicesByInstanceName;
    for (int j = 0; j < byName.size(); j++) {
        final ServiceRecord sr = byName.valueAt(j);
        if (serviceIds.containsKey(sr)) {
            continue;                          // de-dupe across user maps
        }
        serviceIds.put(sr, services.size() + 1); // ids start at 1
        services.add(sr);
    }
}
```
(`:206`–`217`)

The `containsKey` guard de-duplicates: the same `ServiceRecord` can be reachable
through more than one map entry, and we want one node per service. Ids start at
**1** (`services.size() + 1`), keeping 0 free as a "no service" sentinel.

### Pass 1b — write the `Service` nodes

```java
for (int i = 0; i < services.size(); i++) {
    final ServiceRecord sr = services.get(i);
    final long t = os.start(PSS_SERVICES);
    os.write(S_ID, serviceIds.get(sr));
    os.write(S_OWNING_PID, sr.app != null ? sr.app.getPid() : 0);
    if (sr.shortInstanceName != null) {
        os.write(S_NAME, sr.shortInstanceName);
    }
    os.write(S_FOREGROUND_SERVICE_TYPE, sr.foregroundServiceType);
    os.end(t);
}
```
(`:218`–`228`)

`owning_pid` falls back to `0` when `sr.app` is null (a registered service with
no live host process). `name` follows the same `has_*` discipline as elsewhere —
written only when non-null (see the
[zero-value gotcha](02-proto-schema.md#the-zero-value-gotcha)).
`foreground_service_type` is `sr.foregroundServiceType` — the bitmask of
`ServiceInfo.FOREGROUND_SERVICE_TYPE_*` (0 when the service is not a foreground
service). It lands in `Service.foreground_service_type` (field 4) and lets the
explorer distinguish, e.g., a `LOCATION` FGS from a `DATA_SYNC` one on the node
itself, independent of any binding flag.

### Pass 2 — write the `ServiceBinding` edges

For each service, the producer walks its connections. `sr.getConnections()`
returns an `ArrayMap<IBinder, ArrayList<ConnectionRecord>>` — keyed by the
service's `IBinder` token, with a list of connection records per token (one
client can hold several connections to the same service). For each
`ConnectionRecord`, the client process is `cr.binding.client`:

```java
final ArrayMap<android.os.IBinder, ArrayList<ConnectionRecord>> conns =
        sr.getConnections();
for (int c = 0; c < conns.size(); c++) {
    final ArrayList<ConnectionRecord> list = conns.valueAt(c);
    for (int k = 0; k < list.size(); k++) {
        final ConnectionRecord cr = list.get(k);
        final ProcessRecord client = cr.binding != null ? cr.binding.client : null;
        if (client == null) {
            continue;                          // skip connections with no client
        }
        final long t = os.start(PSS_SERVICE_BINDINGS);
        os.write(SB_CLIENT_PID, client.getPid());
        os.write(SB_SERVICE_ID, serviceId);    // id from pass 1
        os.write(SB_FOREGROUND,
                (cr.getFlags() & Context.BIND_FOREGROUND_SERVICE) != 0);
        os.end(t);
    }
}
```
(`:229`–`250`)

Three things to note:

- **Null-client guard.** `cr.binding` can be null, and a connection with no
  resolvable client process is skipped rather than emitted as a dangling edge.
- **`service_id` is the pass-1 id**, so every edge resolves to a `Service` node
  already in this packet. This is the payoff of doing ids first.
- **Foreground flag.** `cr.getFlags() & Context.BIND_FOREGROUND_SERVICE`
  extracts whether the client bound with the foreground flag — a binding that
  contributes to keeping the service's process at a higher importance. It lands
  in proto `ServiceBinding.foreground` (field 3), table
  `…process_state_service_binding.foreground`, and the UI surfaces it as
  `foreground` (see [what affects importance](05-what-affects-importance.md)).

## Structure at a glance

```mermaid
flowchart TD
    A["mAms.mServices.mServiceMap (SparseArray by user)"] --> B["mServicesByInstanceName (ArrayMap)"]
    B --> C["ServiceRecord sr"]
    C -->|"IdentityHashMap: sr -> id (1..N)"| D["assign per-snapshot id"]
    D --> E["write Service{ id, owning_pid=sr.app.pid, name, foreground_service_type }"]
    C -->|"sr.getConnections()"| F["ConnectionRecord cr"]
    F -->|"cr.binding.client"| G["client ProcessRecord"]
    F -->|"cr.getFlags() & BIND_FOREGROUND_SERVICE"| H["foreground bool"]
    G --> I["write ServiceBinding{ client_pid, service_id=id, foreground }"]
    H --> I
```

The whole walk is inside one `synchronized (mAms)` block (`:178`), so the
service list, the connection lists, and the client references are a consistent
snapshot — no service can appear/disappear between assigning its id and writing
its edges.

## Providers follow the same shape

The producer applies this exact two-pass structure a second time to content
providers — discover + id each `ContentProviderRecord`, write `Provider` nodes,
then walk each provider's `ContentProviderConnection`s for the
`ProviderBinding` edges. That parallel walk, and why provider references hoist a
host process's importance just like service bindings do, is the subject of
[content-provider bindings](04-provider-bindings.md).
