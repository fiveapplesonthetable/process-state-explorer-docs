# Guide: add a new per-process field end-to-end

This guide walks through adding one new per-process field across all three layers
of the Process State Explorer: the AOSP device producer, the proto schema, the
`activity_manager_importer` trace_processor plugin, and the UI plugin. The path a
single field travels is:

```mermaid
flowchart LR
  A["AOSP producer<br/>ActivityDumpsysDataSource"] -->|"TracePacket field 1002<br/>ActivityManagerState.Process"| B["proto schema<br/>frameworks_base_trace_packet.proto"]
  B --> C["importer<br/>tables.py column + parse in<br/>activity_manager_module.cc"]
  C -->|"__intrinsic_android_am_process"| D["UI view<br/>_ps_process in dumpsys_source.ts"]
  D --> E["UI display<br/>enums.ts + page.ts + controller"]
```

The worked example: surface **`cur_sched_group`**, the process's current
scheduling group (`ProcessList.SCHED_GROUP_*`), as an `int32`. The UI already has
an enum renderer and a state-card row for it, but the column is hard-coded to
`NULL` in `_ps_process` (see
`ui/src/plugins/com.android.ProcessState/dumpsys_source.ts:53`), so it always
renders blank. We'll wire it through so it shows real values.

The current proto has 8 `Process` fields, so the next free wire id is **9**.

## (a) AOSP producer: write the field

Add a field-id constant alongside the other `ActivityManagerState.Process`
constants in
`frameworks/base/services/core/java/com/android/server/am/ActivityDumpsysDataSource.java:84`.
The encoding is `ProtoStream type | count | field number`:

```java
private static final long P_CUR_PROC_STATE = FIELD_TYPE_INT32 | FIELD_COUNT_SINGLE | 8;
private static final long P_CUR_SCHED_GROUP = FIELD_TYPE_INT32 | FIELD_COUNT_SINGLE | 9;
```

Then write it inside the process loop in `writeActivityManagerState`
(`ActivityDumpsysDataSource.java:161`), next to the existing
`os.write(P_CUR_PROC_STATE, pr.getCurProcState())`:

```java
os.write(P_CUR_PROC_STATE, pr.getCurProcState());
os.write(P_CUR_SCHED_GROUP, pr.getCurrentSchedulingGroup());
os.end(t);
```

`getCurrentSchedulingGroup()` is the same getter the platform's
`ProcessStateSnapshotWriter` reads, so the value matches `dumpsys`.

**The ProtoOutputStream zero-omission gotcha.** `ProtoOutputStream` drops a
zero-valued singleton field on the wire. `SCHED_GROUP_BACKGROUND` is `0`, so a
backgrounded process's `cur_sched_group` is simply *absent* in the packet, and
the importer's `has_cur_sched_group()` returns false. That is fine here only
because the importer's column is optional and the value 0 is the same as "not
written" semantically — but if you ever need to distinguish "explicitly 0" from
"never set", you cannot, because the wire can't carry the difference. This is
exactly why `cur_adj` is written *and* read unconditionally: `oom_adj` 0 is
`FOREGROUND_APP_ADJ`, a meaningful value, so the producer always writes it and
the importer always populates it (treating absent as 0) rather than leaving it
NULL — see `ActivityDumpsysDataSource.java:169` and the comment at
`activity_manager_module.cc:215`. For `cur_sched_group`, value 0
(`BACKGROUND`) is benign, so the guarded `has_*` read below is acceptable. Decide
per field.

## (b) Proto: add the field

Add the field to `ActivityManagerState.Process` in
`protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_trace_packet.proto:129`.
The highest existing field number is 8 (`cur_proc_state`), so use 9:

```proto
// Current process state (ActivityManager.PROCESS_STATE_*). Decoded to a
// name in the UI.
optional int32 cur_proc_state = 8;
// Current scheduling group (ProcessList.SCHED_GROUP_*). Decoded in the UI.
optional int32 cur_sched_group = 9;
```

Keep the wire id identical to the `P_CUR_SCHED_GROUP` constant in step (a) — the
producer hand-writes field ids and never links against generated stubs, so the
two are only kept consistent by you.

**Regen the merged proto.** The trace_processor build consumes a merged
descriptor, so after editing the `.proto` run the proto generator (`gen_merged_protos`)
and regenerate the zero-copy stubs the importer includes
(`frameworks_base_trace_packet.pbzero.h`). A normal `tools/ninja` build of
`trace_processor_shell` picks these up.

## (c) Importer table: add the column

Add the column to `ANDROID_AM_PROCESS_TABLE` in
`src/trace_processor/plugins/activity_manager_importer/tables.py:53`. It's an
optional int, so use `CppOptional(CppInt32())`, mirroring `cur_proc_state`:

```python
C('cur_proc_state', CppOptional(CppInt32())),
C('cur_sched_group', CppOptional(CppInt32())),
```

Add a matching `tabledoc` entry in the `columns={...}` dict so the generated
documentation stays complete:

```python
'cur_sched_group': 'Current scheduling group (SCHED_GROUP_*).',
```

The C++ row struct (`tables::AndroidAmProcessTable::Row`) and the
`__intrinsic_android_am_process` SQL columns are generated from this Python into
`tables_py.h` by the `perfetto_tp_tables("tables")` GN rule (see
`BUILD.gn:21`). You do **not** edit a `.h` by hand — rebuild to regenerate it.

## (d) Importer parse: read it in both paths

`activity_manager_module.cc` has **two parsing paths**, and a field that exists
in both event sources must be read in both, or it'll be NULL for one of them.

**Path 1 — the one-shot `ActivityManagerState` snapshot** (`dumpsys activity`).
In the `ams.processes()` loop at `activity_manager_module.cc:209`, read the new
field guarded by `has_*` (because of the zero-omission gotcha) and assign it to
the row:

```cpp
if (p.has_cur_proc_state()) {
  row.cur_proc_state = p.cur_proc_state();
}
if (p.has_cur_sched_group()) {
  row.cur_sched_group = p.cur_sched_group();
}
```

**Path 2 — reconstruction from track events.** The graph is also rebuilt from
`process_state_changed_event` track events (`activity_manager_module.cc:110`).
If the corresponding track-event proto
(`AndroidProcessStateChangedEvent`) carries a sched-group field, read it there
too, next to the existing `cur_proc_state` handling at line 138:

```cpp
if (p.has_cur_sched_group()) {
  row.cur_sched_group = p.cur_sched_group();
}
```

If the track event has no such field, leave path 2 alone; track-event-sourced
snapshots will keep the column NULL, which is the correct "unknown" state. Note
that both paths share `EmitSnapshot` (`activity_manager_module.cc:64`), which
copies whatever is in the running `processes_` row map — so once the row is
populated, emission needs no change.

## (e) UI view: surface it in `_ps_process`

The UI plugin projects the intrinsic tables onto the `_ps_*` relations. In
`dumpsys_source.ts:53`, `cur_sched_group` is currently a `NULL` placeholder:

```sql
SELECT snapshot_id, pid, uid, name AS process_name, cur_adj,
  adj_tier AS adj_type, persistent, adj_source_pid, cur_proc_state,
  NULL AS cur_sched_group, NULL AS cur_capability,
  NULL AS is_frozen, NULL AS cached_adj
FROM __intrinsic_android_am_process
```

Replace the `NULL AS cur_sched_group` placeholder with the real column:

```sql
SELECT snapshot_id, pid, uid, name AS process_name, cur_adj,
  adj_tier AS adj_type, persistent, adj_source_pid, cur_proc_state,
  cur_sched_group, NULL AS cur_capability,
  NULL AS is_frozen, NULL AS cached_adj
FROM __intrinsic_android_am_process
```

The legacy `ALIAS_SQL` path (`dumpsys_source.ts:84`) does a `SELECT *` from the
older `android_process_state_process` table, so if that table already has a
`cur_sched_group` column the legacy path needs no change.

## (f) UI display: column + state card

Two things already exist for this field, which is why it was a NULL placeholder
rather than a missing column:

- The **enum renderer**. `cur_sched_group` is already listed in
  `SCHED_GROUP_COLS` in `enums.ts:197`, and `ENUM_RENDERERS` maps every entry to
  `scalar(SCHED_GROUP, v)` (`enums.ts:220`). So any grid showing the column will
  render `2` as `DEFAULT`, etc., automatically. If you were adding a *new* enum
  column, you'd add a `*_COLS` list and a matching map here.
- The **state card row**. `buildStateCard` in `process_state_controller.ts:445`
  already renders a "sched group" row via `schedGroupName(p['cur_sched_group'])`
  (line 457). Because the controller selects `SELECT *, process_name AS name FROM
  _ps_process` (`process_state_controller.ts:137`), the new column flows in with
  no controller change once the view exposes it.

What's left is optional: to show it in the **process list grid by default**, add
it to `DEFAULT_PROC_COLS` in `page.ts:33`:

```ts
const DEFAULT_PROC_COLS = [
  'pid', 'name', 'uid', 'cur_adj', 'adj_type', 'cur_proc_state',
  'cur_sched_group', 'persistent', 'adj_source_pid',
];
```

`DEFAULT_PROC_COLS` is filtered against `c.procCols` (the actual columns of
`_ps_process`, captured at `process_state_controller.ts:140`) before use
(`page.ts:347`), so listing a column that doesn't exist in the view is harmless —
it's simply dropped. That filtering is also why the column had to be added to the
view in step (e) before it can appear in the grid.

## Checklist

- [ ] (a) `ActivityDumpsysDataSource.java`: add `P_CUR_SCHED_GROUP` constant
      (`FIELD_TYPE_INT32 | FIELD_COUNT_SINGLE | 9`) and `os.write(...)` in
      `writeActivityManagerState`; decide guarded vs unconditional write.
- [ ] (b) `frameworks_base_trace_packet.proto`: add
      `optional int32 cur_sched_group = 9;` to `ActivityManagerState.Process`.
- [ ] Regen merged protos and `*.pbzero.h` (build picks them up).
- [ ] (c) `tables.py`: add `C('cur_sched_group', CppOptional(CppInt32()))` and a
      `tabledoc` entry.
- [ ] Rebuild to regenerate `tables_py.h`.
- [ ] (d) `activity_manager_module.cc`: read with `has_cur_sched_group()` in the
      one-shot loop (line ~209) and, if applicable, in the track-event path
      (line ~138).
- [ ] (e) `dumpsys_source.ts`: replace `NULL AS cur_sched_group` with the real
      column in `_ps_process`.
- [ ] (f) `enums.ts` (only if a new enum) and `page.ts` `DEFAULT_PROC_COLS` /
      the state card in `process_state_controller.ts` (already present for
      `cur_sched_group`).
- [ ] Load a trace with an `android.activity_dumpsys` snapshot and confirm the
      column renders.

See also [add provider bindings](02-add-provider-bindings.md) for adding whole
new sub-messages and tables, and the [source map](../reference/02-source-map.md)
for where every file lives.
