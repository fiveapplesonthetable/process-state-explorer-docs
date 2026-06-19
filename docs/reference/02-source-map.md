# Source map

A file-by-file map of every source file in the Process State Explorer, grouped by
the three layers data flows through. Paths are repo-relative to the perfetto tree
except the device producer, which is cited at its AOSP path. Use this as the
"where is everything" index.

```mermaid
flowchart TD
  subgraph Device["Device (AOSP)"]
    P[ActivityDumpsysDataSource.java]
  end
  subgraph Proto["Proto schema (perfetto tree)"]
    PR[frameworks_base_trace_packet.proto]
  end
  subgraph TP["trace_processor plugin"]
    TBL[tables.py]
    MOD[activity_manager_module.cc/.h]
    IMP[activity_manager_importer.cc/.h]
    BG1[BUILD.gn]
  end
  subgraph UI["UI plugin (com.android.ProcessState)"]
    IDX[index.ts]
    SRC[dumpsys_source.ts]
    CTL[process_state_controller.ts]
    PG[process_graph.ts]
    LG[layered_graph.ts]
    PAGE[page.ts]
    PANEL[process_state_details_panel.ts]
    TRK[process_state_track.ts]
    EN[enums.ts]
    GH[grid_helpers.ts]
    SCSS[process_state.scss]
  end
  P --> PR --> TBL & MOD
  MOD --> SRC
  IMP --> MOD
  SRC --> CTL --> PG --> LG
  CTL --> PAGE & PANEL & TRK
```

## Layer 1 — Device producer (AOSP)

| File | What it does |
| --- | --- |
| `frameworks/base/services/core/java/com/android/server/am/ActivityDumpsysDataSource.java` | The `android.activity_dumpsys` Perfetto data source. Walks `ActivityManagerService` under its lock and writes one `ActivityManagerState` snapshot — processes, services, bindings — as `TracePacket` extension field 1002, once at session start, off a dedicated `HandlerThread`. Hand-writes proto field ids (no generated stubs). |

## Layer 2 — Proto schema (perfetto tree)

| File | What it does |
| --- | --- |
| `protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_trace_packet.proto` | Defines the `ActivityManagerState` message (`Process`/`Service`/`Binding` sub-messages) and the `FrameworksBaseTracePacket` extension binding it to `TracePacket` as field `activity_manager_state = 1002`. The shared shape both producer and importer agree on. |
| `protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_track_event.proto` | Defines `AndroidProcessStateChangedEvent` (field 2012) and `AndroidServiceStateChangedEvent` (field 2014) track events — the inputs to the importer's reconstruction path. |
| `protos/third_party/android/frameworks/base/proto/tracing/BUILD.gn` | GN targets that compile the above protos, including `frameworks_base_trace_packet_zero` / `frameworks_base_track_event_zero` (the protozero stubs the importer depends on). |

## Layer 3 — trace_processor plugin (`activity_manager_importer`)

All under `src/trace_processor/plugins/activity_manager_importer/`.

| File | What it does |
| --- | --- |
| `tables.py` | Declares the four intrinsic tables — `__intrinsic_android_am_snapshot`, `_process`, `_service`, `_binding` — and their columns/docs. Generated into `tables_py.h` by the `perfetto_tp_tables` GN rule. |
| `activity_manager_module.cc` | The `ProtoImporterModule` that fills those tables. Two paths: (1) decode a one-shot `ActivityManagerState` packet and emit a snapshot immediately; (2) reconstruct the graph from `process_state_changed_event` / `service_state_changed_event` track events, emitting a snapshot when the oom-adj `seq_id` advances. Shared `EmitSnapshot` writes the running model. |
| `activity_manager_module.h` | Declares `ActivityManagerModule`: constructor (takes the four table pointers + context), `ParseField(const ParseFieldArgs&)`, `OnEventsFullyExtracted`, and the running-model members (`processes_`, `services_`, `bindings_`, `current_ts_`, `current_seq_id_`, …). |
| `activity_manager_importer.cc` | The plugin entry point. The `ActivityManagerImporter` plugin owns the four intrinsic tables (lifetime = session), registers them as dataframes (`RegisterDataframes`), and wires up an `ActivityManagerModule`. Exposes `RegisterPlugin()`. |
| `activity_manager_importer.h` | Public header: declares `RegisterPlugin()` in the `activity_manager_importer` namespace. |
| `BUILD.gn` | Build rules: `perfetto_tp_tables("tables")` for `tables.py`, and the `activity_manager_importer` source_set with its proto/importer deps. |

Plugin registration: `RegisterPlugin()` is called from
`src/trace_processor/trace_processor_impl.cc` (the central place plugins are
wired into trace_processor).

## Layer 4 — UI plugin (`com.android.ProcessState`)

All under `ui/src/plugins/com.android.ProcessState/`.

| File | What it does |
| --- | --- |
| `index.ts` | Plugin entry (`PerfettoPlugin`, id `com.android.ProcessState`). On trace load, builds the `_ps_*` relations, and if there's process data registers the `/process_state` page, the "Process state" timeline track, and a sidebar menu item. Bails out (plugin inactive) when there's no data. |
| `dumpsys_source.ts` | `buildProcessState(engine)`: creates the `_ps_*` views over `__intrinsic_android_am_*` (the intrinsic path), or aliases the legacy `android_process_state_*` tables (fallback). Includes the empty `_ps_provider` / `_ps_provider_binding` / `_ps_uid` placeholders. The one seam between data origin and UI. |
| `process_state_controller.ts` | The single shared `ProcessStateController`: loads snapshots/processes, owns selection, diff mode, baseline tracking, and all detail-card data (state card, hosted services/providers, in/out/self bindings). Feeds both the page and the details panel. |
| `process_graph.ts` | Adapter from a snapshot to the generic `LayeredGraph`: runs the service- and provider-edge SQL over `_ps_binding`/`_ps_service`/`_ps_provider`, maps oom-adj to the `BUCKETS` tier layers, builds nodes/edges, handles diff overlays. The only component that understands processes/tiers/bindings. |
| `layered_graph.ts` | Generic data-driven SVG graph widget: layered left-to-right layout, zoom/pan, hover/select, degree-based sizing, edges-on-focus, diff styling. Knows nothing about processes — fed `nodes`/`edges`/`layerLabels`, reports selection via callbacks. |
| `page.ts` | The full-page explorer (`/process_state`): the graph plus a snapshot scrubber, the whole process list (`DataGrid`), every binding/hosted detail card, and diff mode. Pure view over the controller. Holds `DEFAULT_PROC_COLS`. |
| `process_state_details_panel.ts` | The inline timeline details panel (a `TrackEventDetailsPanel`): a light peek — the graph plus the clicked process's state card or edge detail — that links to the full page. Shares the controller's selection state. |
| `process_state_track.ts` | The timeline track: one slice per snapshot, spanning to the next snapshot, named `"<reason> (<process count>)"`. The slice id is the snapshot id, so selecting a slice opens the details panel on that snapshot. Builds a `CASE` that humanizes `oom_adj_reason` from the single `OOM_ADJ_REASON` enum. |
| `enums.ts` | Display maps for the AMS enums the producer records as raw ints (`PROCESS_STATE`, `SCHED_GROUP`, `OOM_ADJ_REASON`, `CAPABILITY`, `FGS_TYPE`, …). Exports `ENUM_RENDERERS` (column → cell renderer) and per-enum name helpers. Raw values stay in the table; these only drive display. |
| `grid_helpers.ts` | `gridSchema` / `gridCard`: build `DataGrid` schemas (pid-like columns become selection links) and wrap a grid in a titled card. |
| `process_state.scss` | Styles for the page, panel, graph (node/edge/diff classes), scrubber, and detail cards. |

## Cross-references

- The end-to-end recipe for one field: [add a field](../guides/01-add-a-field.md).
- Closing the provider gap across all four files that need it:
  [add provider bindings](../guides/02-add-provider-bindings.md).
- Terminology: [glossary](01-glossary.md).
