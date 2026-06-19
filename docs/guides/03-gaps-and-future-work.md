# Gaps and future work

The Process State Explorer's `dumpsys activity` path is deliberately compact: it
captures the graph structure and the oom-adj result, and leaves a set of richer
fields as empty placeholders. This page is the prioritized backlog — what is
missing, what each item would take across the three layers (producer proto +
producer walk, importer table + parse, UI projection), and the user-visible
payoff. Most items are small because the UI is already built for them; the work
is almost entirely in *capture*. See
[what affects importance](../device/05-what-affects-importance.md) for the full
factor inventory this draws from.

The three layers each item touches:

```mermaid
graph LR
  A["1. producer<br/>proto msg + AMS walk<br/>(frameworks/base)"]
  B["2. importer<br/>tables.py + module.cc"]
  C["3. UI projection<br/>dumpsys_source.ts"]
  D["UI render<br/>(usually already done)"]
  A --> B --> C --> D
```

## P0 — Content-provider bindings (biggest)

The single largest semantic gap: a whole class of "who keeps whom alive" edges
is invisible. See [provider bindings](../device/04-provider-bindings.md) for why
it matters.

- **Producer/proto:** add `Provider { id, owning_pid, authority }` and
  `ProviderBinding { client_pid, provider_id }` (or fold the client edge into a
  repeated field) to `ActivityManagerState` as fields 4/5; walk AMS's
  `mProviderMap` / `ContentProviderRecord` / `ContentProviderConnection` in
  `writeActivityManagerState`, mirroring the existing service/binding loop.
- **Importer:** add `__intrinsic_android_am_provider` and
  `__intrinsic_android_am_provider_binding` tables in `tables.py`, and a parse
  path in `activity_manager_module.cc` mirroring the service/binding parse.
- **UI:** replace the two `WHERE 0` placeholder relations in `dumpsys_source.ts`
  (`_ps_provider`, `_ps_provider_binding`) with `SELECT` projections of the new
  intrinsic tables. **No graph code changes** — `process_graph.ts` already
  queries them.
- **Payoff:** provider edges (dashed blue) light up automatically, explaining
  importance for hosts kept alive solely by provider references.
- **How-to:** [Add provider bindings](02-add-provider-bindings.md).

## P1 — Per-process device-state fields (sched group, capabilities, frozen/cached)

`_ps_process` declares `cur_sched_group`, `cur_capability`, `is_frozen`, and
`cached_adj` as `NULL`. The `enums.ts` renderers (`SCHED_GROUP`, `CAPABILITY`
bitmask) already fire on non-null values.

- **Producer/proto:** add `sched_group`, `capability`, `frozen`, `cached_adj`
  int fields to `Process`; read `pr.getCurrentSchedulingGroup()`,
  `pr.getCurCapability()`, the frozen flag, and the cached adj from
  `ProcessRecord` in the existing process loop.
- **Importer:** add the matching optional columns to
  `__intrinsic_android_am_process` and populate them in the Path-1 parse.
- **UI:** replace the four `NULL AS ...` literals in the `_ps_process` projection
  with the real columns.
- **Payoff:** capability flags (FG_LOCATION, BFSL…), sched group, and
  frozen/cached state appear in the details grid and become sortable/filterable —
  high signal for debugging why a process is or isn't throttled.

## P1 — Snapshot-level device-state fields

`_ps_snapshot` pads `is_awake`, `unlocking`, `expanded_notification_shade`,
`last_memory_level_normal`, `top_process_state`, `home_pid`, `heavy_weight_pid`,
`previous_pid`, `dozing_ui_pid`, `idle_allowlist_appids` with `0`/`NULL`.

- **Producer/proto:** add these to a snapshot-level section of
  `ActivityManagerState` (today the message has no top-level scalar fields — the
  snapshot row's only real column is `ts`, plus the event-path `reason`).
- **Importer:** add columns to `__intrinsic_android_am_snapshot` and populate.
- **UI:** swap the literal `0`/`NULL` projections for the real columns.
- **Payoff:** global device context (screen awake, keyguard, shade) and the
  special-role pids that frequently explain a tier — e.g. why a process is at the
  HOME or heavy-weight tier — become visible.

## P2 — Foreground-service type capture

`enums.ts` already has the full `FGS_TYPE` bitmask (DATA_SYNC, LOCATION, CAMERA,
SHORT_SERVICE, …) and the `fg_service_types` / `foreground_service_type`
renderer columns, but the AM snapshot carries no FGS-type field.

- **Producer/proto:** add `foreground_service_type` to `Service` (or to
  `Process`), read from the `ServiceRecord`'s current FGS type bitmask.
- **Importer:** add the column to `__intrinsic_android_am_service` and populate.
- **UI:** surface it in the `_ps_service` projection / service detail grid.
- **Payoff:** the grid shows *which* FGS type is holding a process up, the most
  common follow-up question once an FG service binding is spotted.

## P2 — UID grouping

`_ps_uid` is an empty `WHERE 0` placeholder. The legacy alias path maps it to
`android_process_state_uid`, so the contract exists.

- **Producer/proto:** add a `Uid { uid, ... }` repeated message (uid-level proc
  state / capability aggregates).
- **Importer:** add `__intrinsic_android_am_uid` and parse.
- **UI:** project it into `_ps_uid`.
- **Payoff:** uid-level grouping/rollups in the explorer (multiple processes
  sharing a uid analyzed together).

## P3 — Multiple-snapshot richness (event-path parity)

The dumpsys path emits **one** snapshot at t0 (`onStart` → `scheduleEmit`). The
importer's Path 2 already reconstructs a *series* of snapshots from
`process_state_changed_event` / `service_state_changed_event` track events,
advancing on the oom-adj `seq_id` and tagging each with an `OOM_ADJ_REASON`. The
UI's snapshot nav and diff mode are built for a series.

- **Producer:** emit periodic or change-triggered dumpsys snapshots (not just at
  session start), so the dumpsys path also produces a scrubbable timeline.
- **Importer/UI:** no change — both already handle multiple snapshots and the
  per-snapshot `reason`.
- **Payoff:** the dumpsys path gains the same "vs previous (auto)" / pinned diff
  experience the event path enjoys, turning a single static graph into a timeline
  of importance changes.

## Priority summary

| Item | Layers touched | UI already built? | Payoff |
| --- | --- | --- | --- |
| Provider bindings (P0) | proto+walk, importer, 1-line UI | Yes (graph + render + legend) | Whole missing edge class |
| Per-process device state (P1) | proto+walk, importer, UI literals | Yes (enum renderers) | Capabilities / sched / frozen visible |
| Snapshot device state (P1) | proto+walk, importer, UI literals | Yes (columns) | Global context + special pids |
| FGS type (P2) | proto+walk, importer, UI | Yes (FGS_TYPE renderer) | Which FGS holds a proc up |
| UID grouping (P2) | proto+walk, importer, UI | Partial (alias path) | uid rollups |
| Multiple snapshots (P3) | producer only | Yes (nav + diff) | Timeline + diff on dumpsys path |

The recurring theme: the UI is consistently ahead of the capture. Every item
above is a producer/proto/importer change feeding a column, renderer, or query
the UI already has. Start with provider bindings — biggest payoff, and the graph
code is done.
