# Gaps and future work

The Process State Explorer's `dumpsys activity` snapshot path is deliberately
compact: it captures the process / service / provider graph and the oom-adj
result, resolving enum fields to names in the importer so the UI is a thin
projection. This page is the prioritized backlog — what is still missing, what
each item would take across the three layers (producer proto + producer walk,
importer table + parse, UI projection), and the user-visible payoff. Provider
bindings, the old top gap, are now done end to end (see
[how provider bindings are implemented](02-add-provider-bindings.md)) — the
backlog below is re-prioritized around what's left.

The three layers each item touches:

```mermaid
graph LR
  A["1. producer<br/>proto msg + AMS walk<br/>(frameworks/base)"]
  B["2. importer<br/>tables.py + process_state_module.cc"]
  C["3. UI projection<br/>relations.ts"]
  D["UI render<br/>(details panel / graph)"]
  A --> B --> C --> D
```

## P0 — Provider reconstruction in the track-event path

Providers are populated only from the one-shot `dumpsys activity` snapshot. The
importer's path 2 (`process_state_module.cc:181`) reconstructs a *series* of
snapshots from `AndroidProcessStateChangedEvent` /
`AndroidServiceStateChangedEvent` track events, but there is no
`AndroidProviderStateChangedEvent` with a bind/unbind lifecycle, so provider
edges vanish on any trace that has only the event stream (no t0 dumpsys packet).

- **Producer:** add a provider state-change track event (bind/unbind, with
  client pid, authority/provider key, stable flag) emitted from the
  content-provider connection code, paralleling the service state-change event.
- **Importer:** add a parse branch beside the service one
  (`process_state_module.cc:223`) that maintains `providers_` /
  `provider_bindings_` across events — interning a provider by (host, authority)
  on bind and erasing the binding on unbind, exactly as services are handled.
- **UI:** none — `relations.ts` and `process_graph.ts` already read the provider
  views and draw the edges.
- **Payoff:** provider edges (dashed) appear on the event-reconstructed snapshot
  series too, not just the single dumpsys snapshot — closing the only remaining
  asymmetry between the two paths.

## P1 — Foreground-service type in the importer / UI

`ProcessStateSnapshot.Service.foreground_service_type` is captured **on the
wire** — the producer writes it from `sr.foregroundServiceType`
(`ProcessStateSnapshotDataSource.java:226`) — but it stops there. The importer's
`SERVICE_TABLE` (`tables.py:91`) has no column for it, so the one-shot parse
(`process_state_module.cc:311`) drops it, and the `_ps_service` view
(`relations.ts:35`) never exposes it.

- **Producer/proto:** done — `foreground_service_type` is field 4 of `Service`.
- **Importer:** add a `foreground_service_type` column to `SERVICE_TABLE` (a
  bitmask; resolve it to FGS-type names with a `ForegroundServiceTypeNames`
  helper via `InternStripped`, the same pattern as `CapabilityNames`), and
  populate it in the `snapshot.services()` loop.
- **UI:** add the column to the `_ps_service` view and surface it in the service
  detail card.
- **Payoff:** the panel shows *which* FGS type (DATA_SYNC, LOCATION, CAMERA,
  SHORT_SERVICE, …) is holding a process up — the common follow-up once a
  foreground service binding is spotted.

## P1 — Per-process device-state fields (sched group, frozen, cached)

`ProcessStateSnapshot.Process` carries pid, uid, name, oom_score, proc_state,
capability_flags, persistent and adj_source_pid — all surfaced. Three
importance-relevant fields are still **not captured** at all: the scheduling
group, the frozen flag, and the cached-adj state.

- **Producer/proto:** add `sched_group`, `frozen`, `cached_adj` (or a cached
  flag) to `Process` and read them from `ProcessRecord` in the existing process
  loop. `sched_group` is an enum — write the proto-enum value.
- **Importer:** add columns to `PROCESS_TABLE` and populate in the Path-1 parse
  (and Path-2 if the track event carries them). Enums are resolved to names via
  an `InternStripped` helper, the same as `proc_state` / `capabilities`.
- **UI:** add the columns to the `_ps_process` view, `DEFAULT_PROC_COLS`, and the
  state card.
- **Payoff:** sched group and frozen/cached state become visible and
  sortable/filterable — high signal for debugging why a process is or isn't
  throttled. (See [add a field](01-add-a-field.md), which uses `sched_group` as
  its worked example.)

## P2 — UID grouping

There is no uid-level rollup. Processes sharing a uid can only be eyeballed in
the per-process grid; there is no aggregate view or `_ps_uid` relation.

- **Producer/proto:** add a `Uid { uid, ... }` repeated message (uid-level proc
  state / capability aggregates), or derive it in the importer from the existing
  per-process rows.
- **Importer:** add `__intrinsic_android_process_state_uid` (or compute the
  rollup in SQL) and project it.
- **UI:** add a `_ps_uid` view and a uid grouping affordance in the panel.
- **Payoff:** uid-level grouping/rollups (multiple processes sharing a uid
  analyzed together).

## P2 — Multiple-snapshot richness on the dumpsys path

The dumpsys path emits **one** snapshot at session start (`onStart` →
`scheduleEmit`, `ProcessStateSnapshotDataSource.java:308`). The importer's path 2
already reconstructs a *series* from the oom-adj event stream, advancing on the
`seq_id` and tagging each snapshot with an `OomChangeReasonEnum` reason — and the
panel's prev/next snapshot navigation and diff highlighting are built for a
series.

- **Producer:** emit periodic or change-triggered dumpsys snapshots (not just at
  session start), so the dumpsys path also produces a scrubbable series.
- **Importer/UI:** none — both already handle multiple snapshots and the
  per-snapshot `reason`; the panel's `goToSnapshot` already keeps the timeline
  slice selection and the panel in sync.
- **Payoff:** the dumpsys path gains the same multi-snapshot diff experience the
  event path enjoys, turning a single static graph into a timeline of importance
  changes.

## Priority summary

| Item | Layers touched | Already partly done? | Payoff |
| --- | --- | --- | --- |
| Provider reconstruction in event path (P0) | new track event + importer parse | Proto/importer/UI for the one-shot path done | Provider edges on event-only traces |
| FGS type surfacing (P1) | importer + UI | Yes — already on the wire | Which FGS holds a proc up |
| Per-process sched/frozen/cached (P1) | proto+walk, importer, UI | Pattern established | Throttling state visible |
| UID grouping (P2) | proto/importer + UI | No | uid rollups |
| Multiple dumpsys snapshots (P2) | producer only | UI/importer ready | Timeline + diff on dumpsys path |

The recurring theme is unchanged: the UI and importer are consistently ahead of
the capture, and enum naming now lives entirely in the importer. The cheapest win
is **FGS type** — already on the wire, needing only an importer column and a view
line. The biggest semantic win is **provider reconstruction in the event path**,
which needs a new platform track event to reach parity with the one-shot path.
