# Content-provider bindings (the wired-but-unfed edge)

Content providers are the second way one Android process can keep another
alive — the mirror image of the service bindings the producer already captures
(see [service and binding edges](03-service-bindings.md)). This page explains
what provider bindings are inside ActivityManager, why they change a process's
importance exactly like service bindings do, and then shows — concretely, with
the code — that the Process State Explorer is **wired** to render them but is
**not fed** any provider data: the proto carries no provider message, the
importer has no provider table, and the UI's provider relations are empty
placeholders. The step-by-step fix lives in
[Add provider bindings](../guides/02-add-provider-bindings.md); this page is the
"what and why".

## What a content-provider binding is in AMS

A `ContentProvider` is published by a *host* process (declared in its manifest,
identified by an *authority* string such as `com.android.contacts`). Any other
*client* process that resolves a `content://` URI — via `ContentResolver`,
`getContentResolver().query(...)`, `acquireContentProviderClient(...)`, etc. —
causes ActivityManager to connect the client to that provider. AMS models this
with two record types that parallel the service-binding records almost exactly:

- **`ContentProviderRecord`** — AMS bookkeeping for one *published provider*:
  which process hosts it (`proc`), its authority/component, and the set of
  clients currently referencing it. This is the provider analogue of
  `ServiceRecord`.
- **`ContentProviderConnection`** — one *connection* from a client process to a
  `ContentProviderRecord`. It carries the client `ProcessRecord`, a reference
  count of stable/unstable handles, and the flags of the connection. This is
  the provider analogue of `ConnectionRecord`.

The shape is identical to a service binding: a **client process references a
provider published by a host process, and that reference keeps the host alive**.
Where a service edge is *client → `ServiceRecord` → owning process*, a provider
edge is *client → `ContentProviderRecord` → host process*. In graph terms both
are "client pid → hosting pid" directed edges; the only differences are the
record types and the label (a service short-name versus a provider authority).

```mermaid
graph LR
  subgraph "service binding (captured)"
    C1[client proc] -- ConnectionRecord --> SR[ServiceRecord] --> H1[host proc]
  end
  subgraph "provider binding (NOT captured)"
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
explorer shows the host sitting at a service or perceptible tier with **no
inbound edge explaining it**, an engineer reading the graph is missing the
actual cause. Service edges explain *some* of the "why alive"; provider edges
explain a large, frequently-decisive remainder. Omitting them makes the graph
*look* complete while silently hiding a whole class of importance propagation.

This is also why provider edges belong in the same visual language as service
edges. The UI already reserves a distinct rendering for them — a dashed blue
line versus the solid service line (see below) — precisely because they are a
peer concept, not an afterthought.

## They are currently absent — at every layer

The verified fact: **only service bindings are on the wire.** There is no
provider data anywhere in the pipeline below the UI's placeholder relations.

**Proto.** `ActivityManagerState` in
`protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_trace_packet.proto`
has exactly three sub-messages and three repeated fields:

```proto
message ActivityManagerState {
  message Process { /* ... */ }
  message Service { /* ... */ }
  message Binding { /* ... */ }
  repeated Process processes = 1;
  repeated Service services = 2;
  repeated Binding bindings = 3;
}
```

There is **no `Provider` message and no `ProviderBinding` message**, and no
field 4. The producer
(`frameworks/base/services/core/java/com/android/server/am/ActivityDumpsysDataSource.java`)
correspondingly never walks `mProviderMap` — `writeActivityManagerState` only
emits processes, services, and service bindings.

**Importer.** `src/trace_processor/plugins/activity_manager_importer/tables.py`
declares exactly four tables — `__intrinsic_android_am_snapshot`, `_process`,
`_service`, `_binding`. There is no `__intrinsic_android_am_provider` and no
provider-binding table, and `activity_manager_module.cc` has no provider parse
path.

**UI.** `ui/src/plugins/com.android.ProcessState/dumpsys_source.ts` builds the
`_ps_*` relations the explorer reads. The provider relations exist but are
deliberately **empty placeholders** (`WHERE 0` — a SELECT that returns no rows):

```ts
// Content providers aren't in the snapshot; expose empty relations so the
// provider-edge queries return nothing cleanly.
`CREATE PERFETTO TABLE _ps_provider AS
 SELECT 0 AS snapshot_id, 0 AS provider_id, 0 AS owning_pid, '' AS authority
 WHERE 0`,
`CREATE PERFETTO TABLE _ps_provider_binding AS
 SELECT 0 AS snapshot_id, 0 AS provider_id, 0 AS client_pid WHERE 0`,
```

They define the *column shape* the rest of the UI expects (`provider_id`,
`owning_pid`, `authority`, `client_pid`) but never any data.

## Wired, but unfed: the UI already queries them

The crucial point: the graph code does **not** need to change for provider edges
to appear. `ui/src/plugins/com.android.ProcessState/process_graph.ts` already
issues a provider-edge query in `loadEdgesFor`, right after the service-edge
query, against exactly those placeholder relations:

```ts
const pq = await attrs.trace.engine.query(`
  SELECT pb.client_pid AS f, p.owning_pid AS t, count(*) AS cnt,
         group_concat(DISTINCT p.authority) AS names
  FROM _ps_provider_binding pb
  JOIN _ps_provider p
    ON p.snapshot_id = pb.snapshot_id AND p.provider_id = pb.provider_id
  WHERE pb.snapshot_id = ${snap} AND pb.client_pid != p.owning_pid
  GROUP BY pb.client_pid, p.owning_pid`);
```

Each returned row becomes an `Edge` with `kind: 'provider'`. The renderer
already distinguishes that kind: provider edges draw in `EDGE_PROVIDER`
(`#4e79a7`, blue) and are `dashed` (`e.kind === 'provider'`), the tooltip reads
`'content-provider binding'`, and the legend carries a `╌╌ provider` entry.
`EdgeSel.kind` is typed `'service' | 'provider'` throughout. Today this query
runs against `_ps_provider`/`_ps_provider_binding` and returns **zero rows**, so
the join is empty and no provider edges are drawn — the feature is fully built
and simply starved of data.

Concretely, the moment any path makes those two relations non-empty with the
declared columns, provider edges light up with **no change to the graph code,
the renderer, the tooltips, or the legend**. The legacy
`android_process_state_*` alias path already proves this: when a trace has no
ActivityManager snapshot, `dumpsys_source.ts` aliases
`_ps_provider`/`_ps_provider_binding` to the real
`android_process_state_provider` / `android_process_state_provider_binding`
tables (produced by the older `android.process_state` data source), and provider
edges render from that path unchanged. So the contract is exercised in
production today — just not on the dumpsys path.

```mermaid
graph TD
  A["AMS: mProviderMap<br/>ContentProviderRecord +<br/>ContentProviderConnection"]
  P["proto: NO Provider message"]
  I["importer: NO provider table"]
  U["UI: _ps_provider / _ps_provider_binding<br/>(WHERE 0 — empty)"]
  G["process_graph.ts loadEdgesFor()<br/>provider query ALREADY runs"]
  A -. "not walked" .-> P
  P -. "nothing to decode" .-> I
  I -. "nothing to project" .-> U
  U --> G
  G -->|"0 rows today"| X[no provider edges]
  style P stroke-dasharray: 5 5
  style I stroke-dasharray: 5 5
```

## What closing the gap requires

Because the UI is done, the work is entirely below it: add the proto message and
make the producer walk `mProviderMap`, add the importer tables and a parse path,
and replace the two `WHERE 0` placeholders in `dumpsys_source.ts` with
projections of the new intrinsic tables. The full, ordered recipe — with the
exact field ids, table columns, and the one-line `dumpsys_source.ts` change — is
in [Add provider bindings](../guides/02-add-provider-bindings.md). For where this
sits among all the other gaps, see
[Gaps and future work](../guides/03-gaps-and-future-work.md).
