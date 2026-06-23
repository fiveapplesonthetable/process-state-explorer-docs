# Guide: add a new per-process field end-to-end

This guide walks through adding one new per-process field across all three layers
of the Process State Explorer: the AOSP device producer, the proto schema, the
`process_state_importer` trace_processor plugin, and the UI plugin. The path a
single field travels is:

```mermaid
flowchart LR
  A["AOSP producer<br/>ProcessStateSnapshotDataSource"] -->|"TracePacket field 1002<br/>ProcessStateSnapshot.Process"| B["proto schema<br/>frameworks_base_trace_packet.proto"]
  B --> C["importer<br/>tables.py column + parse in<br/>process_state_module.cc"]
  C -->|"__intrinsic_android_process_state_process"| D["UI view<br/>_ps_process in relations.ts"]
  D --> E["UI display<br/>DEFAULT_PROC_COLS + state card<br/>in process_state_details_panel.ts"]
```

The worked example: surface **`sched_group`**, the process's current scheduling
group (`ProcessList.SCHED_GROUP_*`). It is an enum, so we'll also show the new
pattern for enums: the importer resolves the enum **value to its name** (via the
generated `<Enum>_Name()` helper) and stores the string, so the UI keeps no enum
map of its own — every `_ps_process` column already arrives display-ready.

The current `ProcessStateSnapshot.Process` has 8 fields (`pid`, `uid`, `name`,
`oom_score`, `proc_state`, `capability_flags`, `persistent`, `adj_source_pid`),
so the next free wire id is **9**.

## (a) AOSP producer: write the field

Add a field-id constant alongside the other `ProcessStateSnapshot.Process`
constants in
`frameworks/base/services/core/java/com/android/server/am/ProcessStateSnapshotDataSource.java:84`.
The encoding is `ProtoStream type | count | field number`:

```java
private static final long P_ADJ_SOURCE_PID = FIELD_TYPE_INT32 | FIELD_COUNT_SINGLE | 8;
private static final long P_SCHED_GROUP = FIELD_TYPE_INT32 | FIELD_COUNT_SINGLE | 9;
```

Then write it inside the process loop in `writeProcessStateSnapshot`
(`ProcessStateSnapshotDataSource.java:177`), next to the existing process-field
writes. Because `sched_group` is an enum, write the same proto-enum value the
incremental track events use, so the snapshot and event encodings stay
interchangeable — mirroring how `proc_state` is converted with
`ActivityManager.processStateAmToProto()` at
`ProcessStateSnapshotDataSource.java:191`:

```java
os.write(P_PROC_STATE,
        ActivityManager.processStateAmToProto(pr.getCurProcState()));
os.write(P_CAPABILITY_FLAGS, pr.getCurCapability());
os.write(P_SCHED_GROUP, pr.getCurrentSchedulingGroup());  // or its *AmToProto()
os.write(P_PERSISTENT, pr.isPersistent());
```

**The ProtoOutputStream zero-omission gotcha.** `ProtoOutputStream` drops a
zero-valued singleton field on the wire. `SCHED_GROUP_BACKGROUND` is `0`, so a
backgrounded process's `sched_group` is simply *absent* in the packet, and the
importer's `has_sched_group()` returns false. That is fine here because the
importer's column is optional and 0 is the same as "not written" semantically —
but if you ever need to distinguish "explicitly 0" from "never set", you cannot,
because the wire can't carry the difference. This is exactly why `oom_score` is
written *and* read unconditionally: `oom_adj` 0 is `FOREGROUND_APP_ADJ`, a
meaningful value, so the producer always writes it
(`ProcessStateSnapshotDataSource.java:190`) and the importer always populates it
(treating absent as 0) rather than leaving it NULL — see the comment at
`process_state_module.cc:293`. For `sched_group`, value 0 (`BACKGROUND`) is
benign, so the guarded `has_*` read below is acceptable. Decide per field.

## (b) Proto: add the field

Add the field to `ProcessStateSnapshot.Process` in
`protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_trace_packet.proto:123`.
The highest existing field number is 8 (`adj_source_pid`), so use 9. Enum-valued
fields are carried as plain ints (the importer resolves the name), so document
which enum the int belongs to:

```proto
optional int32 adj_source_pid = 8;
// Current scheduling group; values of ProcessList.SCHED_GROUP_* (or the
// matching SchedGroupEnum if one exists). Resolved to a name by the importer.
optional int32 sched_group = 9;
```

Keep the wire id identical to the `P_SCHED_GROUP` constant in step (a) — the
producer hand-writes field ids and never links against generated stubs, so the
two are only kept consistent by you.

**Regen the merged proto.** The trace_processor build consumes a merged
descriptor, so after editing the `.proto` run the proto generator
(`gen_merged_protos`) and regenerate the zero-copy stubs the importer includes
(`frameworks_base_trace_packet.pbzero.h`). A normal `tools/ninja` build of
`trace_processor_shell` picks these up. If the field is an enum, this is also
what generates the `<Enum>_Name()` helper you'll call in step (d).

## (c) Importer table: add the column

Add the column to `PROCESS_TABLE` in
`src/trace_processor/plugins/process_state_importer/tables.py:57`. Because the
importer stores the resolved enum **name**, the column is a string, so use
`CppOptional(CppString())`, mirroring `proc_state` and `capabilities`:

```python
C('proc_state', CppOptional(CppString())),
C('capabilities', CppOptional(CppString())),
C('sched_group', CppOptional(CppString())),
```

Add a matching `tabledoc` entry in the `columns={...}` dict so the generated
documentation stays complete:

```python
'sched_group': 'Scheduling-group enum name (e.g. "TOP_APP").',
```

(For a plain numeric field you'd use `CppOptional(CppInt32())` instead, exactly
like `oom_score` / `adj_source_pid`.)

The C++ row struct (`tables::AndroidProcessStateProcessTable::Row`) and the
`__intrinsic_android_process_state_process` SQL columns are generated from this
Python into `tables_py.h` by the `perfetto_tp_tables("tables")` GN rule. You do
**not** edit a `.h` by hand — rebuild to regenerate it.

## (d) Importer parse: read it in both paths

`process_state_module.cc` has **two parsing paths** (the new API is
`ParseField(const ParseFieldArgs&)` dispatched off a `SelectiveTracePacketDecoder`,
with `args.field.Cast<...>()` to get the typed view — the old
`GetExtensionSlowly` / `ParseTracePacketData` API is gone). A field that exists
in both event sources must be read in both, or it'll be NULL for one of them.

**Resolve the enum to a name.** For an enum field, add a small helper next to the
existing `ProcStateName` / `CapabilityNames` / `ReasonName` helpers
(`process_state_module.cc:89`). They all funnel through `InternStripped`, which
calls the generated `<Enum>_Name()` and strips the common prefix (so
`PROCESS_STATE_TOP` is stored as `TOP`), falling back to the raw number for an
unknown value:

```cpp
StringId ProcessStateModule::SchedGroupName(int32_t value) {
  return InternStripped(
      context_->storage.get(),
      fb::SchedGroupEnum_Name(static_cast<fb::SchedGroupEnum>(value)),
      sizeof("SCHED_GROUP_") - 1, value);
}
```

This is the key difference from the old design: the **UI keeps no enum map**;
the name is computed once here. For a plain numeric field you skip the helper and
assign the int directly.

**Path 1 — the one-shot `ProcessStateSnapshot`** (`dumpsys activity`). In the
`snapshot.processes()` loop at `process_state_module.cc:287`, read the new field
guarded by `has_*` (because of the zero-omission gotcha) and assign it to the
row, resolving the enum:

```cpp
if (p.has_proc_state()) {
  row.proc_state = ProcStateName(p.proc_state());
}
if (p.has_capability_flags()) {
  row.capabilities = CapabilityNames(p.capability_flags());
}
if (p.has_sched_group()) {
  row.sched_group = SchedGroupName(p.sched_group());
}
```

**Path 2 — reconstruction from track events.** The graph is also rebuilt from
`AndroidProcessStateChangedEvent` track events (`process_state_module.cc:181`).
If that track-event proto carries a sched-group field, read it there too, next to
the existing `proc_state` / `capabilities` handling at
`process_state_module.cc:213`, again going through `SchedGroupName`:

```cpp
if (p.has_cur_sched_group()) {
  row.sched_group = SchedGroupName(static_cast<int32_t>(p.cur_sched_group()));
}
```

If the track event has no such field, leave path 2 alone; track-event-sourced
snapshots will keep the column NULL, the correct "unknown" state. Both paths
share `EmitSnapshot` (`process_state_module.cc:129`), which copies whatever is in
the running `processes_` row map (a `std::map`, kept for deterministic ordered
emission) — so once the row is populated, emission needs no change.

## (e) UI view: surface it in `_ps_process`

The UI plugin projects the intrinsic tables onto the stable `_ps_*` relations in
`ui/src/plugins/com.android.ProcessState/relations.ts`. Because enum fields
already arrive as resolved names from the importer, `relations.ts` is a plain
rename/passthrough projection with no enum logic. Add the new column to the
`_ps_process` view (`relations.ts:30`):

```sql
CREATE PERFETTO VIEW _ps_process AS
SELECT snapshot_id, pid, uid, name, oom_score, proc_state, capabilities,
       persistent, adj_source_pid, sched_group
FROM __intrinsic_android_process_state_process
```

There is no longer any legacy/backward-compat alias path — the old
`android_process_state_*` alias relations were removed, so this is the only place
to touch.

## (f) UI display: show it in the panel

The whole explorer now lives in the timeline details panel
(`process_state_details_panel.ts`), not a separate page. Two display surfaces
pick up a new column:

- The **process-list grid**. Add the column to `DEFAULT_PROC_COLS`
  (`process_state_details_panel.ts:32`) to show it by default:

  ```ts
  const DEFAULT_PROC_COLS = [
    'pid', 'name', 'uid', 'oom_score', 'proc_state', 'capabilities',
    'sched_group', 'persistent', 'adj_source_pid',
  ];
  ```

  `DEFAULT_PROC_COLS` is filtered against `c.procCols` (the actual columns of
  `_ps_process`, captured at `process_state_controller.ts:147`) before use
  (`process_state_details_panel.ts:228`), so listing a column the view doesn't
  have is harmless — it's simply dropped. That filtering is also why the column
  had to be added to the view in step (e) first. No enum renderer is needed: the
  value is already the display string.

- The **per-process state card**. `buildStateCard`
  (`process_state_controller.ts:426`) renders rows like `{property: 'proc state',
  value: v('proc_state')}`. Add a row reading `v('sched_group')`. Because the
  controller selects `SELECT * FROM _ps_process`
  (`process_state_controller.ts:145`), the new column flows in with no further
  query change once the view exposes it.

## Checklist

- [ ] (a) `ProcessStateSnapshotDataSource.java`: add `P_SCHED_GROUP` constant
      (`FIELD_TYPE_INT32 | FIELD_COUNT_SINGLE | 9`) and `os.write(...)` in
      `writeProcessStateSnapshot`; write the proto-enum value (mirroring
      `processStateAmToProto` for `proc_state`); decide guarded vs unconditional.
- [ ] (b) `frameworks_base_trace_packet.proto`: add
      `optional int32 sched_group = 9;` to `ProcessStateSnapshot.Process`.
- [ ] Regen merged protos and `*.pbzero.h` (build picks them up; this also
      generates the `<Enum>_Name()` helper).
- [ ] (c) `tables.py`: add `C('sched_group', CppOptional(CppString()))` (string
      for an enum name; int for a numeric field) and a `tabledoc` entry.
- [ ] Rebuild to regenerate `tables_py.h`.
- [ ] (d) `process_state_module.cc`: add a `SchedGroupName` helper via
      `InternStripped` + `SchedGroupEnum_Name()`; read with `has_*` in the
      one-shot loop (line ~287) and, if applicable, the track-event path
      (line ~213).
- [ ] (e) `relations.ts`: add the column to the `_ps_process` view.
- [ ] (f) `process_state_details_panel.ts` `DEFAULT_PROC_COLS` and the state
      card in `process_state_controller.ts`.
- [ ] Load a trace with an `android.process_state_snapshot` packet and confirm
      the column renders in the details panel.

See also [provider bindings](02-add-provider-bindings.md) for how whole new
sub-messages and tables are wired, and the [source map](../reference/02-source-map.md)
for where every file lives.
