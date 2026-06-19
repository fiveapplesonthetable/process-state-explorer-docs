# Process State Explorer — overview

The **Process State Explorer** is a Perfetto UI feature for viewing Android's
ActivityManager (AMS) process/service graph offline — the same data you'd get
from `dumpsys activity`, but as a navigable timeline of snapshots with a graph
view, a process list, binding/service tables, and a diff mode. It is built from
a device-side Perfetto producer, a trace_processor importer plugin, and a UI
plugin. This page explains what the feature is, the problem it solves, and how
data flows across those three layers. Subsequent pages drill into each layer.

## The problem

On Android, whether a process lives or dies under memory pressure is decided by
its **oom_adj** score, which the system recomputes from a tangle of inputs:
whether the process is persistent, hosts the top activity, runs a foreground
service, holds capabilities, and — critically — whether some *other* process is
keeping it alive by **binding** one of its services or referencing one of its
content providers. That last part is what makes importance hard to reason about:
a low-importance background app can be pinned high because the system UI bound a
service it hosts. The "why is this process still alive?" question is a graph
question, and the answer (the **adj source**) is buried in AMS state.

`dumpsys activity` exposes that state, but only as a one-shot text dump on a live
device — awkward to capture at the right moment, impossible to scrub through
time, and not correlated with the rest of a Perfetto trace. The Process State
Explorer brings the same graph into Perfetto so you can inspect it offline,
alongside scheduling, memory, and every other track, and step through a series of
snapshots. The conceptual model behind importance — proc state, sched group,
capabilities, and the binding/provider "adj source" mechanism — is covered in
[process importance background](02-process-importance-background.md).

## End-to-end architecture

Three layers, each owned by a different part of the stack:

```mermaid
flowchart TD
  subgraph Device["AOSP device (system_server)"]
    AMS[ActivityManagerService<br/>process/service/binding state]
    DS["android.activity_dumpsys<br/>ActivityDumpsysDataSource.java"]
    AMS -->|"walk under mAms lock"| DS
    DS -->|"TracePacket.activity_manager_state<br/>(field 1002)"| TRACE[(Perfetto trace)]
  end

  subgraph TP["trace_processor"]
    IMP["activity_manager_importer plugin<br/>(activity_manager_module.cc)"]
    TBL["__intrinsic_android_am_snapshot<br/>__intrinsic_android_am_process<br/>__intrinsic_android_am_service<br/>__intrinsic_android_am_binding"]
    IMP --> TBL
  end

  subgraph UI["Perfetto UI plugin (com.android.ProcessState)"]
    SRC["dumpsys_source.ts<br/>_ps_* views"]
    CTRL["ProcessStateController"]
    SURF["timeline track + details panel<br/>+ full page (#!/process_state)"]
    SRC --> CTRL --> SURF
  end

  TRACE --> IMP
  TBL --> SRC
```

### Layer 1 — device producer

`ActivityDumpsysDataSource` is a Perfetto `DataSource` registered in
system_server under the data-source name `android.activity_dumpsys`
(`ActivityDumpsysDataSource.java:64`). When a tracing session that enables it
starts, the instance's `onStart` posts the write onto a dedicated handler
thread (`ActivityDumpsysDataSource.java:245`), then `writeActivityManagerState`
walks AMS under the `mAms` lock and emits one `TracePacket` whose
`activity_manager_state` extension (field **1002**) carries the snapshot
(`ActivityDumpsysDataSource.java:140`). The producer writes raw `ProtoStream`
field ids rather than generated stubs, so it builds on older trees with no
vendored AMS proto. The wire shape is defined by the perfetto proto
`ActivityManagerState` — `Process`, `Service`, and `Binding` sub-messages
(`protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_trace_packet.proto:115`).

### Layer 2 — trace_processor importer

The `activity_manager_importer` plugin decodes field 1002 into four intrinsic
tables defined in
`src/trace_processor/plugins/activity_manager_importer/tables.py`: one row per
snapshot in `__intrinsic_android_am_snapshot`, with `__intrinsic_android_am_process`,
`__intrinsic_android_am_service`, and `__intrinsic_android_am_binding`
referencing it by `snapshot_id`. These are typed columns (pid, uid, name,
`cur_adj`, `adj_tier`, `persistent`, `adj_source_pid`, `cur_proc_state`, etc.),
not args-table key/value pairs, so the UI reads them without a pivot. See
[the importer tables](trace-processor/02-tables.md).

### Layer 3 — UI plugin

`ui/src/plugins/com.android.ProcessState/dumpsys_source.ts` is a thin projection
of those intrinsic tables onto the `_ps_*` relations the explorer reads:
`_ps_snapshot`, `_ps_process`, `_ps_service`, `_ps_binding`
(`dumpsys_source.ts:38`). `index.ts` activates the plugin only when
`buildProcessState` finds process rows (`index.ts:40`), then registers the
timeline track, the `#!/process_state` page, and a sidebar entry
(`index.ts:44`). A single `ProcessStateController` backs both surfaces — the
light timeline details panel and the full page — so a selection in one is
already reflected in the other. See [the UI architecture](ui/01-architecture.md).

## How data arrives — two paths

The intrinsic tables can be populated two ways (both handled in the importer,
[parsing](trace-processor/03-parsing.md)):

1. **One-shot dumpsys snapshot.** The `android.activity_dumpsys` producer emits a
   single `ActivityManagerState` packet, anchoring the graph at t0. A directory
   of dumps (the `--in-dir` series) yields multiple snapshot rows that become a
   scrubable timeline; one dump is the single-snapshot case
   (`dumpsys_source.ts:33`).
2. **Reconstruction from oom-adj track events.** The importer keeps a running
   AMS model from `process_state_changed_event` / `service_state_changed_event`
   track events and emits a snapshot each time the oom-adj `seq_id` advances. In
   that path `__intrinsic_android_am_snapshot.reason` records the
   `OOM_ADJ_REASON` that triggered the recompute; it is unset (0) for one-shot
   dumps (`tables.py:47`).

## Legacy fallback

If a trace has no `ActivityManagerState` snapshot — either an older trace, or a
trace_processor build without the `activity_manager_importer` plugin so the
intrinsic table doesn't exist — `buildProcessState` falls back to aliasing the
legacy `android_process_state_*` tables (produced by the older
`android.process_state` data source) under the same `_ps_*` names, so old traces
keep working unchanged (`dumpsys_source.ts:84`). The dumpsys path declares the
device-state columns the legacy tables have but the snapshot lacks (e.g.
`cur_sched_group`, `cur_capability`, `is_frozen`) as `NULL` so the explorer's
projections resolve and render empty either way (`dumpsys_source.ts:53`).

> **Known gap.** `ActivityManagerState` carries `Process`, `Service`, and
> `Binding` only — **there is no provider message**, so content-provider
> bindings are not in the snapshot. The UI's `_ps_provider` and
> `_ps_provider_binding` are empty placeholder relations (`... WHERE 0`,
> `dumpsys_source.ts:74`). Closing that across all three layers is the subject of
> [add provider bindings](guides/02-add-provider-bindings.md).

## Where things live

| Layer | Responsibility | Path |
| --- | --- | --- |
| Device producer | Walk AMS, emit `activity_manager_state` (field 1002) | `frameworks/base/services/core/java/com/android/server/am/ActivityDumpsysDataSource.java` |
| Wire proto | `ActivityManagerState` shape | `protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_trace_packet.proto` |
| TP importer | Decode → `__intrinsic_android_am_*` tables | `src/trace_processor/plugins/activity_manager_importer/` (`tables.py`, `activity_manager_module.cc`) |
| UI source | Project intrinsic tables → `_ps_*` views | `ui/src/plugins/com.android.ProcessState/dumpsys_source.ts` |
| UI enums | Render AMS int enums as names | `ui/src/plugins/com.android.ProcessState/enums.ts` |
| UI plugin | Track, page, panel, controller | `ui/src/plugins/com.android.ProcessState/` (`index.ts`, `page.ts`, `process_state_controller.ts`, ...) |

## Where to go next

- [Process importance background](02-process-importance-background.md) — the
  conceptual foundation: oom_adj, proc state, sched group, capabilities, and the
  binding/provider adj-source mechanism.
- Device layer: [producer](device/01-producer.md),
  [proto schema](device/02-proto-schema.md),
  [service bindings](device/03-service-bindings.md),
  [provider bindings](device/04-provider-bindings.md),
  [what affects importance](device/05-what-affects-importance.md).
- Trace processor: [overview](trace-processor/01-overview.md),
  [tables](trace-processor/02-tables.md), [parsing](trace-processor/03-parsing.md).
- UI: [architecture](ui/01-architecture.md), [controller](ui/02-controller.md),
  [layered graph](ui/03-layered-graph.md),
  [process graph adapter](ui/04-process-graph-adapter.md),
  [page and panel](ui/05-page-and-panel.md),
  [datagrid/enums/views](ui/06-datagrid-enums-views.md),
  [diff mode](ui/07-diff-mode.md).
- Guides: [add a field](guides/01-add-a-field.md),
  [add provider bindings](guides/02-add-provider-bindings.md),
  [gaps and future work](guides/03-gaps-and-future-work.md).
- Reference: [glossary](reference/01-glossary.md),
  [source map](reference/02-source-map.md).
