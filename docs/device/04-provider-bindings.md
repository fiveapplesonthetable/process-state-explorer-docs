# Content-provider bindings

Content providers are the second way one Android process can keep another
alive — the mirror image of the service bindings the producer captures (see
[service and binding edges](03-service-bindings.md)). This page explains what
provider bindings are inside ActivityManager, why they change a process's
importance exactly like service bindings do, and then shows — concretely, with
the code — that the Process State Explorer now captures them **end to end**: the
proto carries a `Provider` / `ProviderBinding` pair, the importer has real
provider tables, and the UI projects real `_ps_provider` / `_ps_provider_binding`
relations. Providers were previously a gap; this is the page that documents the
closed loop. (One caveat remains, called out at the end: they are populated only
from the one-shot dumpsys path, not the reconstruction path.)

## What a content-provider binding is in AMS

A `ContentProvider` is published by a *host* process (declared in its manifest,
identified by an *authority* string such as `com.android.contacts`). Any other
*client* process that resolves a `content://` URI — via `ContentResolver`,
`getContentResolver().query(...)`, `acquireContentProviderClient(...)`, etc. —
causes ActivityManager to connect the client to that provider. AMS models this
with two record types that parallel the service-binding records almost exactly:

- **`ContentProviderRecord`** — AMS bookkeeping for one *published provider*:
  which process hosts it (`cpr.proc`), its authority (`cpr.info.authority`), and
  the set of clients currently referencing it (`cpr.connections`). This is the
  provider analogue of `ServiceRecord`.
- **`ContentProviderConnection`** — one *connection* from a client process to a
  `ContentProviderRecord`. It carries the client `ProcessRecord` (`conn.client`)
  and stable/unstable reference counts (`conn.stableCount()`). This is the
  provider analogue of `ConnectionRecord`.
- **`ProcessProviderRecord`** — each `ProcessRecord` owns one of these
  (`pr.mProviders`); it enumerates the providers that process *publishes*
  (`numberOfProviders()` / `getProviderAt(j)`). This is how the producer finds
  every `ContentProviderRecord` without a global provider map.

The shape is identical to a service binding: a **client process references a
provider published by a host process, and that reference keeps the host alive**.
Where a service edge is *client → `ServiceRecord` → owning process*, a provider
edge is *client → `ContentProviderRecord` → host process*. In graph terms both
are "client pid → hosting pid" directed edges; the only differences are the
record types and the label (a service short-name versus a provider authority).

```mermaid
graph LR
  subgraph "service binding"
    C1[client proc] -- ConnectionRecord --> SR[ServiceRecord] --> H1[host proc]
  end
  subgraph "provider binding"
    C2[client proc] -- ContentProviderConnection --> PR[ContentProviderRecord] --> H2[host proc]
  end
```

## Why provider bindings matter for importance

Importance (oom-adj) propagates along *who keeps whom alive*. When a client
holds a live reference to a provider, AMS raises the host process's importance
so the provider stays available to its client — the same hoisting that a service
binding causes. A classic, high-impact example is the system holding a stable
reference to the **contacts / media / calendar provider**: that single provider
reference can be the only reason a host process is above the cached tier. If the
explorer showed the host sitting at a service or perceptible tier with **no
inbound edge explaining it**, an engineer reading the graph would be missing the
actual cause. Service edges explain *some* of the "why alive"; provider edges
explain a large, frequently-decisive remainder. Capturing them is what stops the
graph from *looking* complete while hiding a whole class of importance
propagation.

This is also why provider edges live in the same visual language as service
edges — a peer concept, rendered as their own edge kind, not an afterthought.

## They are captured — at every layer

The verified fact: **both service and provider bindings are on the wire**, and
each downstream layer carries the provider data through.

**Proto.** `ProcessStateSnapshot` in
`protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_trace_packet.proto`
has five sub-messages and five repeated fields, including a `Provider` node and a
`ProviderBinding` edge:

```proto
message ProcessStateSnapshot {
  message Process { /* ... */ }
  message Service { /* ... */ }
  message ServiceBinding { /* ... */ }
  message Provider {
    optional int32 id = 1;          // per-snapshot id
    optional int32 owning_pid = 2;
    optional string authority = 3;
  }
  message ProviderBinding {
    optional int32 client_pid = 1;
    optional int32 provider_id = 2; // -> Provider.id within this packet
    optional bool stable = 3;       // ContentProviderConnection.stable
  }
  repeated Process processes = 1;
  repeated Service services = 2;
  repeated ServiceBinding service_bindings = 3;
  repeated Provider providers = 4;
  repeated ProviderBinding provider_bindings = 5;
}
```
(`frameworks_base_trace_packet.proto:155`–`172`)

**Producer.** `writeProcessStateSnapshot`
(`frameworks/base/services/core/java/com/android/server/am/ProcessStateSnapshotDataSource.java:253`–`294`)
walks providers with the same two-pass structure as services
(see [the service bindings page](03-service-bindings.md)): assign each
`ContentProviderRecord` a per-snapshot id, write the `Provider` nodes, then write
the `ProviderBinding` edges.

```java
// Pass 1a — discover providers via each process's ProcessProviderRecord.
final IdentityHashMap<ContentProviderRecord, Integer> providerIds =
        new IdentityHashMap<>();
final ArrayList<ContentProviderRecord> providers = new ArrayList<>();
for (int i = 0; i < procs.size(); i++) {
    final ProcessProviderRecord ppr = procs.get(i).mProviders;
    for (int j = 0; j < ppr.numberOfProviders(); j++) {
        final ContentProviderRecord cpr = ppr.getProviderAt(j);
        if (providerIds.containsKey(cpr)) {
            continue;                              // a provider has one host
        }
        providerIds.put(cpr, providers.size() + 1);
        providers.add(cpr);
    }
}
```
(`:256`–`269`)

A `ContentProviderRecord` is published by exactly one host process, so iterating
every process's `mProviders` reaches every provider once; the `containsKey` guard
defends against the rare double-reach. Then the nodes:

```java
for (int i = 0; i < providers.size(); i++) {
    final ContentProviderRecord cpr = providers.get(i);
    final long t = os.start(PSS_PROVIDERS);
    os.write(PR_ID, providerIds.get(cpr));
    os.write(PR_OWNING_PID, cpr.proc != null ? cpr.proc.getPid() : 0);
    if (cpr.info != null && cpr.info.authority != null) {
        os.write(PR_AUTHORITY, cpr.info.authority);
    }
    os.end(t);
}
```
(`:270`–`279`)

`owning_pid` falls back to `0` when `cpr.proc` is null; `authority` is written
only when non-null (same `has_*` discipline as service `name`). Finally the
edges, from each provider's connections:

```java
for (int i = 0; i < providers.size(); i++) {
    final ContentProviderRecord cpr = providers.get(i);
    final int providerId = providerIds.get(cpr);
    for (int c = 0; c < cpr.connections.size(); c++) {
        final ContentProviderConnection conn = cpr.connections.get(c);
        if (conn.client == null) {
            continue;                              // skip connections with no client
        }
        final long t = os.start(PSS_PROVIDER_BINDINGS);
        os.write(PB_CLIENT_PID, conn.client.getPid());
        os.write(PB_PROVIDER_ID, providerId);
        os.write(PB_STABLE, conn.stableCount() > 0);
        os.end(t);
    }
}
```
(`:280`–`294`)

The `stable` flag (`conn.stableCount() > 0`) is the provider analogue of the
service `foreground` flag: a stable reference is the one that meaningfully hoists
the host. The whole walk is inside the single `synchronized (mAms)` block, so the
provider list, connection lists, and client references are a consistent snapshot.

**Importer.** `src/trace_processor/plugins/process_state_importer/tables.py`
declares six tables, including `__intrinsic_android_process_state_provider`
(`provider_id`, `owning_pid`, `authority`) and
`__intrinsic_android_process_state_provider_binding` (`client_pid`,
`provider_id`, `stable`), each carrying the `snapshot_id` foreign key
(`tables.py:135`–`177`). The `process_state_module.cc` parse path decodes the
`providers` (4) and `provider_bindings` (5) repeated fields into them.

**UI.** `ui/src/plugins/com.android.ProcessState/relations.ts` projects them onto
real (non-empty) `_ps_*` relations:

```ts
`CREATE PERFETTO VIEW _ps_provider AS
 SELECT snapshot_id, provider_id, owning_pid, authority
 FROM __intrinsic_android_process_state_provider`,

`CREATE PERFETTO VIEW _ps_provider_binding AS
 SELECT snapshot_id, provider_id, client_pid, stable
 FROM __intrinsic_android_process_state_provider_binding`,
```
(`relations.ts:43`–`49`)

These are plain rename projections — no `WHERE 0` placeholders, no enum logic.
The provider-edge query in `process_graph.ts` joins them exactly as the
service-edge query joins `_ps_service` / `_ps_service_binding`, and each row
becomes an `Edge` with `kind: 'provider'`, drawn distinctly from service edges.

```mermaid
graph TD
  A["AMS: each ProcessRecord.mProviders<br/>ContentProviderRecord +<br/>ContentProviderConnection"]
  P["proto: Provider + ProviderBinding<br/>(fields 4 / 5)"]
  I["importer: process_state_provider<br/>+ process_state_provider_binding tables"]
  U["UI: _ps_provider / _ps_provider_binding<br/>(real projections)"]
  G["process_graph.ts loadEdgesFor()<br/>provider query → provider edges"]
  A --> P
  P --> I
  I --> U
  U --> G
  G --> X[provider edges rendered]
```

## The one remaining caveat: reconstruction omits providers

Providers are populated **only from the one-shot dumpsys path** — the
`android.process_state_snapshot` data source emitting a full
`ProcessStateSnapshot` packet. The *reconstruction* path (rebuilding snapshots
from the incremental oom-adj / `Android*StateChangedEvent` stream) does not
populate providers, because the provider track event has no bind/unbind lifecycle
to replay. So a trace that only carries the event stream will show service edges
but no provider edges; a trace with a dumpsys snapshot shows both. For where this
sits among the remaining gaps, see
[gaps and future work](../guides/03-gaps-and-future-work.md).
