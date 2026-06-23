# Process State Explorer — overview

The **Process State Explorer** is a Perfetto UI feature for viewing Android's
ActivityManager (AMS) process / service / provider graph offline — the same data
you'd get from `dumpsys activity`, but as a navigable timeline of snapshots with
a graph view, a process list, service- and provider-binding tables, and a diff
mode. It is built from a device-side Perfetto producer, a trace_processor
importer plugin, and a UI plugin. This page explains what the feature is, the
problem it solves, and how data flows across those three layers. Subsequent pages
drill into each layer.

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
snapshots. The conceptual model behind importance — proc state, capabilities,
and the binding/provider "adj source" mechanism — is covered in
[process importance background](02-process-importance-background.md).

## End-to-end architecture

Three layers, each owned by a different part of the stack:

```mermaid
flowchart TD
  subgraph Device["AOSP device (system_server)"]
    AMS[ActivityManagerService<br/>process/service/provider state]
    DS["android.process_state_snapshot<br/>ProcessStateSnapshotDataSource.java"]
    AMS -->|"walk under mAms lock"| DS
    DS -->|"TracePacket.process_state_snapshot<br/>(field 1002)"| TRACE[(Perfetto trace)]
  end

  subgraph TP["trace_processor"]
    IMP["process_state_importer plugin<br/>(process_state_module.cc)"]
    TBL["__intrinsic_android_process_state_snapshot<br/>_process · _service · _service_binding<br/>_provider · _provider_binding"]
    IMP --> TBL
  end

  subgraph UI["Perfetto UI plugin (com.android.ProcessState)"]
    SRC["relations.ts<br/>_ps_* views"]
    CTRL["ProcessStateController"]
    SURF["timeline track + details panel<br/>(SplitPanel, no separate page)"]
    SRC --> CTRL --> SURF
  end

  TRACE --> IMP
  TBL --> SRC
```

### Layer 1 — device producer

`ProcessStateSnapshotDataSource` is a Perfetto `DataSource` registered in
system_server under the data-source name `android.process_state_snapshot`. When a
tracing session that enables it starts, it walks AMS under the `mAms` lock and
emits one `TracePacket` whose `process_state_snapshot` extension (field **1002**)
carries the snapshot. It converts proc state through
`ActivityManager.processStateAmToProto()` so the wire value is an
`android.app.ProcessStateEnum`, and emits processes (with `oom_score`,
`proc_state`, `capability_flags`), services, service bindings, and — new in this
design — providers and provider bindings. The wire shape is defined by the
perfetto proto `ProcessStateSnapshot`, modeled on the incremental
`Android{Process,Service,Provider}StateChangedEvent` track events
(`protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_trace_packet.proto`).

### Layer 2 — trace_processor importer

The `process_state_importer` plugin decodes field 1002 into **six** intrinsic
tables defined in
`src/trace_processor/plugins/process_state_importer/tables.py`: one row per
snapshot in `__intrinsic_android_process_state_snapshot`, with
`__intrinsic_android_process_state_process`, `_service`, `_service_binding`,
`_provider`, and `_provider_binding` referencing it by `snapshot_id`. These are
typed columns (pid, uid, name, `oom_score`, `proc_state`, `capabilities`,
`persistent`, `adj_source_pid`, etc.), not args-table key/value pairs, so the UI
reads them without a pivot. Enum-valued fields are **resolved to names in the
importer** via the generated `<Enum>_Name()` helpers
(`ProcessStateEnum_Name` / `ProcessCapabilityEnum_Name` /
`OomChangeReasonEnum_Name`), so `proc_state` is stored as e.g.
`"BOUND_FOREGROUND_SERVICE"` and `capabilities` as
`"FOREGROUND_CAMERA | FOREGROUND_MICROPHONE"` — the UI keeps no enum tables of
its own. See [the importer tables](trace-processor/02-tables.md).

### Layer 3 — UI plugin

`ui/src/plugins/com.android.ProcessState/relations.ts` is a thin projection of
those intrinsic tables onto the `_ps_*` relations the explorer reads:
`_ps_snapshot`, `_ps_process`, `_ps_service`, `_ps_service_binding`,
`_ps_provider`, `_ps_provider_binding` (`relations.ts:25`). Because enum fields
already arrive as resolved names, this is a plain rename projection with no enum
logic of its own. `index.ts` activates the plugin only when `buildProcessState`
finds process rows (`index.ts:40`), then registers just the timeline track and a
workspace entry (`index.ts:43`) — there is no separate page or sidebar item. A
single `ProcessStateController` backs the timeline details panel, which is the
whole explorer surface. See [the UI architecture](ui/01-architecture.md).

## How data arrives — two paths

The intrinsic tables can be populated two ways (both handled in the importer,
[parsing](trace-processor/03-parsing.md)):

1. **One-shot dumpsys snapshot.** The `android.process_state_snapshot` producer
   emits a single `ProcessStateSnapshot` packet, anchoring the graph at t0. A
   directory of dumps (the `--in-dir` series) yields multiple snapshot rows that
   become a scrubbable timeline; one dump is the single-snapshot case. **Providers
   and provider bindings are populated only from this one-shot path** (the
   incremental provider track event has no bind/unbind lifecycle).
2. **Reconstruction from oom-adj track events.** The importer keeps a running
   AMS model from `AndroidProcessStateChangedEvent` /
   `AndroidServiceStateChangedEvent` track events and emits a snapshot each time
   the oom-adj `seq_id` advances. In that path
   `__intrinsic_android_process_state_snapshot.reason` records the
   `OomChangeReasonEnum` name that triggered the recompute; it is NULL for
   one-shot dumps (`tables.py`). `proc_state` is unified on `ProcessStateEnum`
   (1000-based values) across both paths, so the two never disagree on naming.

Provider bindings are now wired end to end (proto + importer + UI), populated
from the one-shot dumpsys path; the reconstruction path still omits them.

## Where things live

| Layer | Responsibility | Path |
| --- | --- | --- |
| Device producer | Walk AMS, emit `process_state_snapshot` (field 1002) | `frameworks/base/services/core/java/com/android/server/am/ProcessStateSnapshotDataSource.java` |
| Wire proto | `ProcessStateSnapshot` shape | `protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_trace_packet.proto` |
| TP importer | Decode → `__intrinsic_android_process_state_*` tables (resolve enums to names) | `src/trace_processor/plugins/process_state_importer/` (`tables.py`, `process_state_module.cc`, `process_state_importer.cc`) |
| UI source | Project intrinsic tables → `_ps_*` views | `ui/src/plugins/com.android.ProcessState/relations.ts` |
| Graph widget | Generic layered SVG node-graph | `ui/src/components/widgets/charts_svg/layered_graph.ts` |
| UI plugin | Track, panel, controller, graph adapter | `ui/src/plugins/com.android.ProcessState/` (`index.ts`, `process_state_details_panel.ts`, `process_state_controller.ts`, `process_graph.ts`, ...) |

## Where to go next

- [Process importance background](02-process-importance-background.md) — the
  conceptual foundation: oom_adj, proc state, capabilities, and the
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
