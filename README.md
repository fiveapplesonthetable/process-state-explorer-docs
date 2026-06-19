# Process State Explorer — Engineering Documentation

A deep-dive into the **Process State Explorer**: an Android `dumpsys activity`
process/service graph viewer that runs entirely inside the Perfetto UI. It lets
you open an ActivityManager snapshot (or a reconstructed series of them) offline
and explore *why* each process has the importance (oom-adj) it does — the
service/provider binding graph, process state, and what changed between
snapshots.

The feature spans **three layers**:

```mermaid
flowchart LR
  A["Device producer<br/>(AOSP)<br/>android.activity_dumpsys"] -->|"TracePacket ext<br/>field 1002"| B
  B["trace_processor plugin<br/>activity_manager_importer<br/>__intrinsic_android_am_* tables"] -->|"SQL"| C
  C["UI plugin<br/>com.android.ProcessState<br/>_ps_* views"] --> D["Timeline track + details panel<br/>+ full-page explorer"]
```

1. **Device side** — a Perfetto `DataSource` in `frameworks/base` (AOSP) walks
   ActivityManager and writes a compact `ActivityManagerState` proto into the
   trace.
2. **trace_processor** — the `activity_manager_importer` plugin decodes that
   packet (and can *reconstruct* the graph from oom-adj track events) into
   `__intrinsic_android_am_*` intrinsic tables.
3. **UI** — the `com.android.ProcessState` plugin projects those tables onto
   `_ps_*` relations and renders the graph/tables/diff explorer.

## Start here

- **[Overview & data flow](docs/01-overview.md)** — the whole pipeline end to end.
- **[Process importance background](docs/02-process-importance-background.md)** —
  oom-adj, proc state, bindings, and what drives importance. Read this first if
  the domain is new to you.

## Device side (AOSP producer)

- [The producer](docs/device/01-producer.md) — `ActivityDumpsysDataSource`.
- [Proto schema](docs/device/02-proto-schema.md) — `ActivityManagerState`
  (field 1002) and its sub-messages.
- [Service bindings](docs/device/03-service-bindings.md) — how service edges are
  captured.
- [Provider bindings](docs/device/04-provider-bindings.md) — content-provider
  bindings (currently a gap: wired in the UI but not fed).
- [What affects importance](docs/device/05-what-affects-importance.md) — every
  factor and whether the snapshot captures it.

## trace_processor importer

- [Overview](docs/trace-processor/01-overview.md) — the plugin + module.
- [Tables](docs/trace-processor/02-tables.md) — the four
  `__intrinsic_android_am_*` tables.
- [Parsing](docs/trace-processor/03-parsing.md) — the two parsing paths
  (one-shot snapshot vs. track-event reconstruction) and the `ParseField`
  selective-decoding module API.

## UI plugin

- [Architecture](docs/ui/01-architecture.md) — plugin shape, the single shared
  controller, the timeline track.
- [Controller](docs/ui/02-controller.md) — `ProcessStateController`, the single
  source of truth.
- [LayeredGraph widget](docs/ui/03-layered-graph.md) — the generic SVG graph.
- [Process graph adapter](docs/ui/04-process-graph-adapter.md) — snapshot →
  graph model.
- [Page & panel](docs/ui/05-page-and-panel.md) — the two surfaces, scrubber, and
  seamless resize.
- [DataGrid, enums & views](docs/ui/06-datagrid-enums-views.md) — tables, enum
  name resolution, and the `_ps_*` SQL.
- [Diff mode](docs/ui/07-diff-mode.md) — follow-previous vs. pinned baseline,
  in-place deltas, graph diffing.

## Guides

- [Add a per-process field](docs/guides/01-add-a-field.md) — end to end across
  all three layers.
- [Add provider bindings](docs/guides/02-add-provider-bindings.md) — close the
  biggest current gap.
- [Gaps & future work](docs/guides/03-gaps-and-future-work.md) — the backlog.

## Reference

- [Glossary](docs/reference/01-glossary.md)
- [Source map](docs/reference/02-source-map.md) — every file, what it does.

---

### Conventions

Code is cited **repo-relative** to the perfetto tree (e.g.
`ui/src/plugins/com.android.ProcessState/page.ts`); the device producer is cited
to its AOSP path under `frameworks/base/`. Mermaid diagrams render natively on
GitHub.

> This documentation describes the feature as implemented on the
> `ams-on-upstream` branch of the perfetto fork. It is written for engineers who
> will extend the code.
