# Guide: add content-provider bindings end-to-end

This guide closes the single biggest gap in the Process State Explorer:
**content-provider bindings are not carried by the data source**, so the
provider edges in the graph are always empty. The proto's
`ActivityManagerState` has only `Process`, `Service` and `Binding`
sub-messages — there is no provider message — and the UI compensates with empty
placeholder relations. The work is to add provider data across all three layers,
mirroring how services already work.

The payoff is that **the UI already fully supports provider edges**; it just has
nothing to render. Once you feed real provider data into the intrinsic tables and
project it onto the existing `_ps_provider` / `_ps_provider_binding` views, the
graph's dashed provider edges and the "content-provider binding" detail card
light up with no UI change.

## What the UI already queries

`process_graph.ts:136` runs this query for provider edges, in exact parallel to
the service-edge query above it:

```sql
SELECT pb.client_pid AS f, p.owning_pid AS t, count(*) AS cnt,
       group_concat(DISTINCT p.authority) AS names
FROM _ps_provider_binding pb
JOIN _ps_provider p
  ON p.snapshot_id = pb.snapshot_id AND p.provider_id = pb.provider_id
WHERE pb.snapshot_id = ${snap} AND pb.client_pid != p.owning_pid
GROUP BY pb.client_pid, p.owning_pid
```

The edges it produces are rendered with `kind: 'provider'`, drawn dashed in
`EDGE_PROVIDER` blue (`process_graph.ts:243`), with a "content-provider binding"
tooltip (`process_graph.ts:191`) and detail card (`page.ts:377`). Today the query
returns nothing because the views it reads are empty placeholders in
`dumpsys_source.ts:74`:

```sql
CREATE PERFETTO TABLE _ps_provider AS
  SELECT 0 AS snapshot_id, 0 AS provider_id, 0 AS owning_pid, '' AS authority
  WHERE 0
CREATE PERFETTO TABLE _ps_provider_binding AS
  SELECT 0 AS snapshot_id, 0 AS provider_id, 0 AS client_pid WHERE 0
```

Note the column names the UI expects: `_ps_provider(snapshot_id, provider_id,
owning_pid, authority)` and `_ps_provider_binding(snapshot_id, provider_id,
client_pid)`. Our new intrinsic tables and views must produce exactly these.

```mermaid
flowchart LR
  A["ContentProviderRecord<br/>ContentProviderConnection"] -->|"new Provider /<br/>ProviderBinding msgs"| B["proto fields 4 & 5"]
  B --> C["__intrinsic_android_am_provider<br/>__intrinsic_android_am_provider_binding"]
  C -->|"replace WHERE-0 placeholders"| D["_ps_provider /<br/>_ps_provider_binding"]
  D -->|"no UI change"| E["dashed provider edges<br/>light up"]
```

## (a) Proto: add Provider and ProviderBinding messages

In `frameworks_base_trace_packet.proto:115`, add two sub-messages to
`ActivityManagerState`, mirroring `Service` and `Binding`, and two repeated
fields. The existing top-level fields are `processes = 1`, `services = 2`,
`bindings = 3`, so use 4 and 5:

```proto
// A running content provider, referenced by ProviderBinding.provider_id.
message Provider {
  // Per-snapshot id, unique within this packet. Referenced by ProviderBinding.
  optional int32 id = 1;
  optional int32 owning_pid = 2;
  optional string authority = 3;
}
// A client process bound to a content provider (an edge in the graph).
message ProviderBinding {
  optional int32 client_pid = 1;
  optional int32 provider_id = 2;  // -> Provider.id within this packet
}
repeated Process processes = 1;
repeated Service services = 2;
repeated Binding bindings = 3;
repeated Provider providers = 4;
repeated ProviderBinding provider_bindings = 5;
```

The `authority` string is what the UI's `group_concat(DISTINCT p.authority)`
expects for edge names. Regen merged protos and the `*.pbzero.h` stubs
afterward (a `trace_processor_shell` build does this).

## (b) AOSP producer: walk providers

In `ActivityDumpsysDataSource.java`, add the field-id constants next to the
service/binding ones (`ActivityDumpsysDataSource.java:86`), using the same
`ProtoStream type | count | field number` encoding. The new top-level message
ids are 4 (`providers`) and 5 (`provider_bindings`):

```java
private static final long AMS_PROVIDERS = FIELD_TYPE_MESSAGE | FIELD_COUNT_REPEATED | 4;
private static final long AMS_PROVIDER_BINDINGS = FIELD_TYPE_MESSAGE | FIELD_COUNT_REPEATED | 5;

private static final long PV_ID = FIELD_TYPE_INT32 | FIELD_COUNT_SINGLE | 1;
private static final long PV_OWNING_PID = FIELD_TYPE_INT32 | FIELD_COUNT_SINGLE | 2;
private static final long PV_AUTHORITY = FIELD_TYPE_STRING | FIELD_COUNT_SINGLE | 3;

private static final long PB_CLIENT_PID = FIELD_TYPE_INT32 | FIELD_COUNT_SINGLE | 1;
private static final long PB_PROVIDER_ID = FIELD_TYPE_INT32 | FIELD_COUNT_SINGLE | 2;
```

Then add a provider walk to `writeActivityManagerState`
(`ActivityDumpsysDataSource.java:157`), in parallel to the service walk at lines
185–232. The pattern is identical: assign each `ContentProviderRecord` a
per-snapshot id via an `IdentityHashMap`, write the provider rows, then walk each
provider's `ContentProviderConnection`s to write the binding edges. The
provider records live under `mAms.mProviderMap` (alongside the
`mServiceMap` the service walk reads); a `ContentProviderConnection` carries the
client `ProcessRecord` the same way a `ConnectionRecord` does:

```java
// Assign per-snapshot ids and write Provider rows.
final IdentityHashMap<ContentProviderRecord, Integer> providerIds =
        new IdentityHashMap<>();
final ArrayList<ContentProviderRecord> providers = new ArrayList<>();
// ...walk mAms.mProviderMap, dedup into `providers`, assign id = size()+1...
for (int i = 0; i < providers.size(); i++) {
    final ContentProviderRecord cpr = providers.get(i);
    final long t = os.start(AMS_PROVIDERS);
    os.write(PV_ID, providerIds.get(cpr));
    os.write(PV_OWNING_PID, cpr.proc != null ? cpr.proc.getPid() : 0);
    if (cpr.info != null && cpr.info.authority != null) {
        os.write(PV_AUTHORITY, cpr.info.authority);
    }
    os.end(t);
}
// Write ProviderBinding edges from each provider's connections.
for (int i = 0; i < providers.size(); i++) {
    final ContentProviderRecord cpr = providers.get(i);
    final int providerId = providerIds.get(cpr);
    for (int k = 0; k < cpr.connections.size(); k++) {
        final ContentProviderConnection conn = cpr.connections.get(k);
        final ProcessRecord client = conn.client;
        if (client == null) continue;
        final long t = os.start(AMS_PROVIDER_BINDINGS);
        os.write(PB_CLIENT_PID, client.getPid());
        os.write(PB_PROVIDER_ID, providerId);
        os.end(t);
    }
}
```

Keep this inside the existing `synchronized (mAms)` block so it reads a
consistent snapshot. Check the exact `ContentProviderRecord` member names
against the platform version you build against (`connections`, `info.authority`,
`proc`) — they are the canonical fields `dumpsys activity providers` reads.

## (c) Importer: tables + parse

Add two intrinsic tables to
`src/trace_processor/plugins/activity_manager_importer/tables.py`, mirroring
`ANDROID_AM_SERVICE_TABLE` and `ANDROID_AM_BINDING_TABLE` (`tables.py:86` and
`tables.py:108`). Use the column names the UI views need: a `provider_id` the
binding references, an `owning_pid`, and an `authority`:

```python
ANDROID_AM_PROVIDER_TABLE = Table(
    python_module=__file__,
    class_name='AndroidAmProviderTable',
    sql_name='__intrinsic_android_am_provider',
    columns=[
        C('snapshot_id', CppUint32()),
        C('provider_id', CppInt32()),
        C('owning_pid', CppOptional(CppInt32())),
        C('authority', CppOptional(CppString())),
    ],
    tabledoc=TableDoc(doc='A content provider in an ActivityManager snapshot.',
                      group='Android', columns={...}))

ANDROID_AM_PROVIDER_BINDING_TABLE = Table(
    python_module=__file__,
    class_name='AndroidAmProviderBindingTable',
    sql_name='__intrinsic_android_am_provider_binding',
    columns=[
        C('snapshot_id', CppUint32()),
        C('client_pid', CppInt32()),
        C('provider_id', CppInt32()),
    ],
    tabledoc=TableDoc(...))
```

Add both to the sorted `ALL_TABLES` list (`tables.py:130`).

Then parse them in `activity_manager_module.cc`. The module is constructed with a
pointer per table (`activity_manager_module.cc:42`), so add two more constructor
params and members (`provider_table_`, `provider_binding_table_`), plus running
maps (`providers_`, `provider_bindings_`) alongside `services_`/`bindings_`. In
the **one-shot path** (`activity_manager_module.cc:189`), clear the new maps in
the reset block (line ~203) and add loops after the bindings loop:

```cpp
for (auto it = ams.providers(); it; ++it) {
  ActivityManagerState::Provider::Decoder pv(*it);
  tables::AndroidAmProviderTable::Row row;
  row.provider_id = pv.id();
  if (pv.has_owning_pid()) row.owning_pid = pv.owning_pid();
  if (pv.has_authority())
    row.authority = storage->InternString(pv.authority().ToStdStringView());
  providers_[row.provider_id] = row;
}
for (auto it = ams.provider_bindings(); it; ++it) {
  ActivityManagerState::ProviderBinding::Decoder pb(*it);
  tables::AndroidAmProviderBindingTable::Row row;
  row.client_pid = pb.client_pid();
  row.provider_id = pb.provider_id();
  provider_bindings_[next_svc_id_++] = row;
}
```

Finally, in `EmitSnapshot` (`activity_manager_module.cc:64`) add two more
copy-and-insert loops mirroring the service/binding loops, stamping each row's
`snapshot_id` from the freshly inserted snapshot id.

**Track-event path.** The reconstruction path (path 2) rebuilds from
`process_state_changed_event` / `service_state_changed_event` track events. There
is no provider state-change track event today, so provider edges only appear for
one-shot `dumpsys activity` snapshots. Carrying providers through path 2 would
require a new provider track event and a parse branch beside the service one at
`activity_manager_module.cc:144` — out of scope here, but worth a TODO.

## (d) UI: replace the placeholders

In `dumpsys_source.ts:74`, replace the two `WHERE 0` placeholder tables with
real projections over the new intrinsic tables, producing exactly the columns the
graph query expects:

```sql
CREATE PERFETTO VIEW _ps_provider AS
  SELECT snapshot_id, provider_id, owning_pid, authority
  FROM __intrinsic_android_am_provider
CREATE PERFETTO VIEW _ps_provider_binding AS
  SELECT snapshot_id, provider_id, client_pid
  FROM __intrinsic_android_am_provider_binding
```

That's the whole UI change. `process_graph.ts` already loads provider edges in
`loadEdgesFor` (line 136), the detail card already branches on `kind ===
'provider'` (`page.ts:377`), and `page.ts:424` already shows a "hosted
providers" card when `c.hostedProv.length > 0`. Nothing in the UI is gated on a
feature flag — it was simply starved of data.

## Checklist

- [ ] (a) Proto: add `Provider` + `ProviderBinding` messages and
      `providers = 4` / `provider_bindings = 5` to `ActivityManagerState`.
- [ ] Regen merged protos and `*.pbzero.h`.
- [ ] (b) Producer: add the field-id constants and a provider/connection walk in
      `writeActivityManagerState`, parallel to the service walk, inside
      `synchronized (mAms)`.
- [ ] (c) `tables.py`: add the two provider tables (matching the UI's column
      names) and register them in `ALL_TABLES`.
- [ ] (c) `activity_manager_module.cc`: add table pointers + running maps, parse
      in the one-shot path, copy in `EmitSnapshot`; leave path 2 with a TODO.
- [ ] Rebuild to regenerate `tables_py.h`.
- [ ] (d) `dumpsys_source.ts`: replace the `_ps_provider` /
      `_ps_provider_binding` placeholders with views over the new tables.
- [ ] Load a `dumpsys activity` snapshot and confirm dashed provider edges
      appear with no UI change.

See also [add a field](01-add-a-field.md) for the simpler single-field case and
the [source map](../reference/02-source-map.md).
