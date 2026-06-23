# How content-provider bindings are implemented end-to-end

Content-provider bindings are a full part of the Process State Explorer: the
producer walks them, the proto carries them, the importer fills intrinsic tables,
and the UI graph draws them. This guide traces that path end to end — it's the
worked example of how a whole new sub-message + table + edge type is wired
through all three layers, parallel to (and reusing the machinery of) services.

The one remaining gap is the **track-event reconstruction path**, which does not
populate providers because there is no provider bind/unbind track event yet — see
[the follow-up](#follow-up-providers-in-the-track-event-path) at the end.

```mermaid
flowchart LR
  A["AMS walk<br/>ProcessProviderRecord /<br/>ContentProviderRecord /<br/>ContentProviderConnection"] -->|"Provider / ProviderBinding<br/>msgs, fields 4 & 5"| B["proto<br/>ProcessStateSnapshot"]
  B --> C["importer tables<br/>__intrinsic_android_process_state_provider(_binding)"]
  C -->|"plain projection"| D["_ps_provider /<br/>_ps_provider_binding views"]
  D --> E["dashed provider edges<br/>in process_graph"]
```

## (a) Proto: the Provider and ProviderBinding messages

`ProcessStateSnapshot` (in
`protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_trace_packet.proto:155`)
carries two provider sub-messages alongside `Process` / `Service` /
`ServiceBinding`, and two repeated top-level fields (`providers = 4`,
`provider_bindings = 5`):

```proto
// A running content provider, referenced by ProviderBinding.provider_id.
message Provider {
  optional int32 id = 1;          // per-snapshot id, unique within the packet
  optional int32 owning_pid = 2;
  optional string authority = 3;
}
// A client process referencing a content provider (an edge).
message ProviderBinding {
  optional int32 client_pid = 1;
  optional int32 provider_id = 2;  // -> Provider.id within this packet
  optional bool stable = 3;        // ContentProviderConnection.stable
}
...
repeated Provider providers = 4;
repeated ProviderBinding provider_bindings = 5;
```

The `authority` string is what the UI's `group_concat(DISTINCT p.authority)`
uses for edge names; `stable` distinguishes stable vs unstable connections. The
`provider_id` is a per-packet synthetic id (a Provider is published by exactly
one host process), the same indirection `Service.id` / `ServiceBinding.service_id`
use.

## (b) AOSP producer: walking providers

`ProcessStateSnapshotDataSource.writeProcessStateSnapshot`
(`frameworks/base/services/core/java/com/android/server/am/ProcessStateSnapshotDataSource.java:177`)
walks providers inside the same `synchronized (mAms)` block as the process and
service walks, so the whole snapshot is internally consistent. The field-id
constants are declared at `ProcessStateSnapshotDataSource.java:105`:

```java
// ProcessStateSnapshot.Provider fields.
private static final long PR_ID = FIELD_TYPE_INT32 | FIELD_COUNT_SINGLE | 1;
private static final long PR_OWNING_PID = FIELD_TYPE_INT32 | FIELD_COUNT_SINGLE | 2;
private static final long PR_AUTHORITY = FIELD_TYPE_STRING | FIELD_COUNT_SINGLE | 3;
// ProcessStateSnapshot.ProviderBinding fields.
private static final long PB_CLIENT_PID = FIELD_TYPE_INT32 | FIELD_COUNT_SINGLE | 1;
private static final long PB_PROVIDER_ID = FIELD_TYPE_INT32 | FIELD_COUNT_SINGLE | 2;
private static final long PB_STABLE = FIELD_TYPE_BOOL | FIELD_COUNT_SINGLE | 3;
```

The walk (`ProcessStateSnapshotDataSource.java:253`) mirrors the service walk
exactly. Rather than a top-level `mProviderMap`, it discovers providers by
walking each process's `ProcessProviderRecord` (`procs.get(i).mProviders`) and
its `ContentProviderRecord`s, deduping into an `IdentityHashMap` that assigns
each `ContentProviderRecord` a per-snapshot id (`size() + 1`):

```java
final IdentityHashMap<ContentProviderRecord, Integer> providerIds =
        new IdentityHashMap<>();
final ArrayList<ContentProviderRecord> providers = new ArrayList<>();
for (int i = 0; i < procs.size(); i++) {
    final ProcessProviderRecord ppr = procs.get(i).mProviders;
    for (int j = 0; j < ppr.numberOfProviders(); j++) {
        final ContentProviderRecord cpr = ppr.getProviderAt(j);
        if (providerIds.containsKey(cpr)) continue;
        providerIds.put(cpr, providers.size() + 1);
        providers.add(cpr);
    }
}
```

Then it writes the `Provider` rows (`PR_ID`, `PR_OWNING_PID` from `cpr.proc`,
`PR_AUTHORITY` from `cpr.info.authority`), and finally the `ProviderBinding`
edges by walking each `ContentProviderRecord.connections`
(`ProcessStateSnapshotDataSource.java:283`): each `ContentProviderConnection`
gives the client `ProcessRecord` (`conn.client`) and the stable flag
(`conn.stableCount() > 0`):

```java
for (int c = 0; c < cpr.connections.size(); c++) {
    final ContentProviderConnection conn = cpr.connections.get(c);
    if (conn.client == null) continue;
    final long t = os.start(PSS_PROVIDER_BINDINGS);
    os.write(PB_CLIENT_PID, conn.client.getPid());
    os.write(PB_PROVIDER_ID, providerId);
    os.write(PB_STABLE, conn.stableCount() > 0);
    os.end(t);
}
```

## (c) Importer: tables + parse

Two intrinsic tables hold providers, mirroring the service / service-binding
tables, in `src/trace_processor/plugins/process_state_importer/tables.py`:

- `PROVIDER_TABLE` → `__intrinsic_android_process_state_provider`
  (`tables.py:135`): `snapshot_id`, `provider_id`, `owning_pid`, `authority`.
- `PROVIDER_BINDING_TABLE` → `__intrinsic_android_process_state_provider_binding`
  (`tables.py:158`): `snapshot_id`, `client_pid`, `provider_id`, `stable`.

Both are registered in the sorted `ALL_TABLES` list (`tables.py:180`).

`ProcessStateModule` is constructed with a pointer per table — including
`provider_table_` and `provider_binding_table_` (`process_state_module.cc:70`) —
and keeps running maps `providers_` / `provider_bindings_` (both `std::map`, for
deterministic ordered emission) alongside the service maps. The one-shot parse
(`process_state_module.cc:336`) clears those maps in the reset block at
`process_state_module.cc:284` and fills them from the packet:

```cpp
for (auto it = snapshot.providers(); it; ++it) {
  fb::ProcessStateSnapshot::Provider::Decoder p(*it);
  tables::AndroidProcessStateProviderTable::Row row;
  row.provider_id = p.id();
  if (p.has_owning_pid()) row.owning_pid = p.owning_pid();
  if (p.has_authority())
    row.authority = storage->InternString(p.authority().ToStdStringView());
  providers_[row.provider_id] = row;
}
// ...and a parallel loop over snapshot.provider_bindings() into
// provider_bindings_, keyed by a synthetic counter, reading client_pid,
// provider_id and the stable flag.
```

`EmitSnapshot` (`process_state_module.cc:129`) then copies both maps into their
tables, stamping each row's `snapshot_id` from the freshly inserted snapshot id —
the same copy-and-insert pattern as processes / services.

## (d) UI: relations and graph

`relations.ts` projects the intrinsic provider tables onto the stable views the
explorer reads (`ui/src/plugins/com.android.ProcessState/relations.ts:43`) — a
plain rename projection (the old `WHERE 0` placeholders are gone):

```sql
CREATE PERFETTO VIEW _ps_provider AS
SELECT snapshot_id, provider_id, owning_pid, authority
FROM __intrinsic_android_process_state_provider

CREATE PERFETTO VIEW _ps_provider_binding AS
SELECT snapshot_id, provider_id, client_pid, stable
FROM __intrinsic_android_process_state_provider_binding
```

`process_graph.ts` (the adapter that feeds the shared `LayeredGraph` widget —
see below) loads provider edges in exact parallel to service edges, at
`process_graph.ts:142`:

```sql
SELECT pb.client_pid AS f, p.owning_pid AS t, count(*) AS cnt,
       group_concat(DISTINCT p.authority) AS names
FROM _ps_provider_binding pb
JOIN _ps_provider p
  ON p.snapshot_id = pb.snapshot_id AND p.provider_id = pb.provider_id
WHERE pb.snapshot_id = ${snap} AND pb.client_pid != p.owning_pid
GROUP BY pb.client_pid, p.owning_pid
```

Those rows become edges with `kind: 'provider'` (`process_graph.ts:28`),
rendered dashed via the generic graph widget. The widget itself now lives in
`ui/src/components/widgets/charts_svg/layered_graph.ts` (with
`layered_graph.scss`) as a self-contained, shareable chart following the
`charts_svg` convention; `process_graph.ts` imports `LayeredGraph` from there
(`process_graph.ts:19`) and its CSS classes are `pf-lgraph-*`. No provider-specific
UI code is needed beyond the queries above — the graph treats services and
providers symmetrically.

## Follow-up: providers in the track-event path

The importer's **path 2** reconstructs a *series* of snapshots from
`AndroidProcessStateChangedEvent` / `AndroidServiceStateChangedEvent` track
events (`process_state_module.cc:181`). It does **not** populate providers: there
is no `AndroidProviderStateChangedEvent` carrying a bind/unbind lifecycle, so the
reconstruction path has no event stream to build provider edges from. Providers
therefore appear only on snapshots produced by the one-shot `dumpsys activity`
path (`process_state_module.cc:336`).

Closing this would require, on the platform side, a provider state-change track
event (bind/unbind, with client pid, authority, stable flag) emitted from the
content-provider connection code, and on the importer side a parse branch beside
the service one at `process_state_module.cc:223` that maintains `providers_` /
`provider_bindings_` across events the way services are maintained. Until then,
provider edges are a one-shot-only feature. This is tracked as the top item in
[gaps and future work](03-gaps-and-future-work.md).

## Map

- [ ] Proto: `Provider` + `ProviderBinding` messages, `providers = 4` /
      `provider_bindings = 5` in `ProcessStateSnapshot`.
- [ ] Producer: provider/connection walk in `writeProcessStateSnapshot`, inside
      `synchronized (mAms)`, via `ProcessProviderRecord` →
      `ContentProviderRecord` → `ContentProviderConnection`.
- [ ] Importer: `PROVIDER_TABLE` / `PROVIDER_BINDING_TABLE` in `tables.py`
      (registered in `ALL_TABLES`); table pointers + running maps + one-shot
      parse + `EmitSnapshot` copy in `process_state_module.cc`.
- [ ] UI: `_ps_provider` / `_ps_provider_binding` views in `relations.ts`; the
      provider-edge query in `process_graph.ts`.
- [ ] Follow-up: provider reconstruction in the track-event path (needs a new
      provider track event).

See also [add a field](01-add-a-field.md) for the simpler single-field case and
the [source map](../reference/02-source-map.md).
