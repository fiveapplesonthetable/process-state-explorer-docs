# Source map

A file-by-file map of every source file in the Process State Explorer, grouped by
the three layers data flows through. Paths are repo-relative to the perfetto tree
except the device producer, which is cited at its AOSP path. Use this as the
"where is everything" index.

```mermaid
flowchart TD
  subgraph Device["Device (AOSP)"]
    P[ProcessStateSnapshotDataSource.java]
  end
  subgraph Proto["Proto schema (perfetto tree)"]
    PR[frameworks_base_trace_packet.proto]
  end
  subgraph TP["trace_processor plugin"]
    TBL[tables.py]
    MOD[process_state_module.cc/.h]
    IMP[process_state_importer.cc/.h]
    BG1[BUILD.gn]
  end
  subgraph Widget["components/widgets/charts_svg"]
    LG[layered_graph.ts/.scss]
  end
  subgraph UI["UI plugin (com.android.ProcessState)"]
    IDX[index.ts]
    SRC[relations.ts]
    CTL[process_state_controller.ts]
    PG[process_graph.ts]
    PANEL[process_state_details_panel.ts]
    TRK[process_state_track.ts]
    GH[grid_helpers.ts]
    SCSS[process_state.scss]
  end
  P --> PR --> TBL & MOD
  MOD --> SRC
  IMP --> MOD
  SRC --> CTL --> PG --> LG
  CTL --> PANEL & TRK
```

## Layer 1 — Device producer (AOSP)

| File | What it does |
| --- | --- |
| `frameworks/base/services/core/java/com/android/server/am/ProcessStateSnapshotDataSource.java` | The `android.process_state_snapshot` Perfetto data source. Walks `ActivityManagerService` under its lock and writes one `ProcessStateSnapshot` snapshot — processes (with `oom_score`, `proc_state` via `ActivityManager.processStateAmToProto()`, `capability_flags`), services, service bindings, providers, and provider bindings — as `TracePacket` extension field 1002, once at session start. |

## Layer 2 — Proto schema (perfetto tree)

| File | What it does |
| --- | --- |
| `protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_trace_packet.proto` | Defines the `ProcessStateSnapshot` message (`Process` / `Service` / `ServiceBinding` / `Provider` / `ProviderBinding` sub-messages; top-level repeated fields `processes` 1, `services` 2, `service_bindings` 3, `providers` 4, `provider_bindings` 5) and the `FrameworksBaseTracePacket` extension binding it to `TracePacket` as field `process_state_snapshot = 1002`. The shared shape both producer and importer agree on. |
| `protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_track_event.proto` | Defines `AndroidProcessStateChangedEvent` / `AndroidServiceStateChangedEvent` (and the provider state-changed event) track events — the inputs to the importer's reconstruction path. |
| `protos/third_party/android/frameworks/base/proto/tracing/BUILD.gn` | GN targets that compile the above protos, including the protozero stubs (and the generated `<Enum>_Name()` helpers) the importer depends on. |

## Layer 3 — trace_processor plugin (`process_state_importer`)

All under `src/trace_processor/plugins/process_state_importer/`.

| File | What it does |
| --- | --- |
| `tables.py` | Declares the **six** intrinsic tables — `__intrinsic_android_process_state_snapshot`, `_process`, `_service`, `_service_binding`, `_provider`, `_provider_binding` — and their columns/docs. Enum-valued columns (`proc_state`, `capabilities`, snapshot `reason`) store resolved name strings. Generated into `tables_py.h` by the `perfetto_tp_tables` GN rule. |
| `process_state_module.cc` | The `ProtoImporterModule` that fills those tables. Two paths: (1) decode a one-shot `ProcessStateSnapshot` packet and emit a snapshot immediately (the only path that populates providers / provider bindings); (2) reconstruct the graph from `AndroidProcessStateChangedEvent` / `AndroidServiceStateChangedEvent` track events, emitting a snapshot when the oom-adj `seq_id` advances. Resolves enum ints to names via `ProcessStateEnum_Name()` / `ProcessCapabilityEnum_Name()` / `OomChangeReasonEnum_Name()`. Shared `EmitSnapshot` writes the running model; keeps `std::map`s for deterministic ordered emission. |
| `process_state_module.h` | Declares `ProcessStateModule`: constructor (takes the six table pointers + context), `ParseField(const ParseFieldArgs&)`, and the running-model members (`processes_`, `services_`, `service_bindings_`, `providers_`, `provider_bindings_`, …, all `std::map`). |
| `process_state_importer.cc` | The plugin entry point. The `ProcessStateImporter` plugin owns the six intrinsic tables (lifetime = session), registers them as dataframes, and wires up a `ProcessStateModule`. Exposes `RegisterPlugin()`. |
| `process_state_importer.h` | Public header: declares `RegisterPlugin()` in the `perfetto::trace_processor::process_state_importer` namespace. |
| `BUILD.gn` | Build rules: `perfetto_tp_tables("tables")` for `tables.py`, and the `process_state_importer` source_set with its proto/importer deps. |

Plugin registration: `RegisterPlugin()` is called from
`src/trace_processor/trace_processor_impl.cc` (the central place plugins are
wired into trace_processor).

## Layer 3a — shared graph widget (`charts_svg`)

| File | What it does |
| --- | --- |
| `ui/src/components/widgets/charts_svg/layered_graph.ts` | The generic, self-contained data-driven SVG node-graph chart widget (moved out of the plugin to follow the `charts_svg` convention). Layered left-to-right layout, zoom/pan, hover/select, degree-based sizing, edges-on-focus, diff styling. Knows nothing about processes — fed `nodes` / `edges` / `layerLabels`, reports selection via callbacks. Reusable by any plugin. |
| `ui/src/components/widgets/charts_svg/layered_graph.scss` | The widget's styles (CSS classes `pf-lgraph-*`). |

## Layer 4 — UI plugin (`com.android.ProcessState`)

All under `ui/src/plugins/com.android.ProcessState/`.

| File | What it does |
| --- | --- |
| `index.ts` | Plugin entry (`PerfettoPlugin`, id `com.android.ProcessState`). On trace load, builds the `_ps_*` relations, and if there's process data registers the "Process state" timeline track and a workspace entry. Bails out (plugin inactive) when there's no data. No page or sidebar item. |
| `relations.ts` | `buildProcessState(engine)`: creates the six `_ps_*` views over `__intrinsic_android_process_state_*` — a plain rename projection (enum fields already arrive as resolved names). Returns the process-row count. The one seam between data origin and UI. (The legacy alias path has been removed.) |
| `process_state_controller.ts` | The single shared `ProcessStateController`: loads snapshots/processes, owns selection, diff mode, baseline tracking, and all detail-card data (state card, hosted services/providers, in/out/self bindings). `goToSnapshot(id)` = `setSnapshot` + `selectTrackEvent`, keeping the timeline slice highlight in sync. Backs the details panel. |
| `process_graph.ts` | Adapter from a snapshot to the generic `LayeredGraph` (imported from `components/widgets/charts_svg/layered_graph`): runs the service- and provider-edge SQL over `_ps_service_binding` / `_ps_service` / `_ps_provider` / `_ps_provider_binding`, maps oom-adj to the `BUCKETS` tier layers, builds nodes/edges, handles diff overlays. The only component that understands processes/tiers/bindings. |
| `process_state_details_panel.ts` | The whole explorer, in the timeline details panel (a `TrackEventDetailsPanel`): the graph plus a tabbed detail pane (process list + every binding/hosted table) laid out in a real `SplitPanel` with a `ResizeHandle` — responsive (side-by-side when short, stacked when tall). Snapshot nav is prev/next chevrons calling `controller.goToSnapshot(id)`; diff toggle + baseline picker live in the header. Holds `DEFAULT_PROC_COLS`. |
| `process_state_track.ts` | The timeline track: one slice per snapshot, spanning to the next snapshot, named from the snapshot `reason` and process count. The slice id is the snapshot id, so selecting a slice opens the details panel on that snapshot. |
| `grid_helpers.ts` | `gridSchema` / `gridCard`: build `DataGrid` schemas (pid-like columns become selection links) and wrap a grid in a titled card. |
| `process_state.scss` | Styles for the panel, detail cards, and the responsive `SplitPanel` layout (the graph widget's own styles live in `charts_svg/layered_graph.scss`). |

`enums.ts` and `page.ts` have been **deleted**: enum names are now resolved in the
importer (no UI enum maps), and the explorer lives entirely in the details panel
(no separate page / `/process_state` route).

## Cross-references

- The end-to-end recipe for one field: [add a field](../guides/01-add-a-field.md).
- How provider bindings are wired end to end (proto + importer + UI):
  [add provider bindings](../guides/02-add-provider-bindings.md).
- Terminology: [glossary](01-glossary.md).
