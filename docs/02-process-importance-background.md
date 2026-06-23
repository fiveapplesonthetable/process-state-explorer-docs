# Process importance background

This page is the conceptual foundation the rest of the docs build on. It explains
how Android decides a process's *importance* — the model the Process State
Explorer visualizes. If you already know oom_adj, proc state, and the
binding/provider "adj source" mechanism, skim the enum tables and move on. The
concrete vocabulary comes straight from the platform enums (`ProcessStateEnum`,
`ProcessCapabilityEnum`, `OomChangeReasonEnum`). The wire carries these as plain
ints, but they are **resolved to their names in the trace_processor importer**
(`process_state_module.cc`, via the generated `<Enum>_Name()` helpers), not in
the UI — so by the time a value reaches a grid it is already a string like
`BOUND_FOREGROUND_SERVICE`. The tables below quote those enum values directly so
you can map a name you see in a grid back to its meaning.

## oom_adj — the one number that decides life and death

Every Android app process has an **oom_adj** score (also called the adjustment).
The kernel's Low Memory Killer (**lmkd**, the userspace Low Memory Killer Daemon
in modern Android) uses it to choose victims when memory runs low: higher adj =
less important = killed first. The persistent system process sits near the bottom
(most protected); empty cached apps sit at the top (killed first). The producer
records the live value as the `oom_score` field per process (proto
`ProcessStateSnapshot.Process.oom_score`).

ActivityManager doesn't pick the adj number directly; it computes it from a
**process state** (proc state) and a set of **capabilities**, recomputed together
whenever something changes. Those are the inputs; oom_adj is the output.

## PROCESS_STATE — what the process is doing

The proc state (`android.app.ProcessStateEnum`, carried on the wire as the
`proc_state` int and stored as its resolved name) is the coarse "what role does
this process play right now" classification. It is ordered from most to least
important. The producer converts via `ActivityManager.processStateAmToProto()`
so the wire value is always an `android.app.ProcessStateEnum` (the 1000-based
enum, e.g. `PROCESS_STATE_TOP = 1002`), and the importer resolves it with
`ProcessStateEnum_Name()`. This is true for both the one-shot dumpsys path and
the track-event reconstruction path — `proc_state` is **unified on
`ProcessStateEnum`**, so the two never disagree. The grid shows the name
directly:

| Name | Name |
| --- | --- |
| PERSISTENT | SERVICE |
| PERSISTENT_UI | RECEIVER |
| TOP | TOP_SLEEPING |
| BOUND_TOP | HEAVY_WEIGHT |
| FOREGROUND_SERVICE | HOME |
| BOUND_FOREGROUND_SERVICE | LAST_ACTIVITY |
| IMPORTANT_FOREGROUND | CACHED_ACTIVITY |
| IMPORTANT_BACKGROUND | CACHED_ACTIVITY_CLIENT |
| TRANSIENT_BACKGROUND | CACHED_EMPTY |
| BACKUP | NONEXISTENT |

Note the entries that exist *only* because of an external reference: `BOUND_TOP`
(a process bound by the TOP process) and `BOUND_FOREGROUND_SERVICE` (bound with
`BIND_FOREGROUND_SERVICE`). These are the proc-state fingerprints of the binding
mechanism described below — a process that would otherwise be `SERVICE` or
`CACHED_*` gets promoted because someone is holding onto it.

## SCHED_GROUP — scheduling priority class

Alongside the adj, AMS also assigns a CPU **sched group** (`ProcessList.SCHED_GROUP_*`:
BACKGROUND, RESTRICTED, DEFAULT, TOP_APP, …), which maps to a cgroup / scheduling
tier. It is a first-class input to importance conceptually, but the
`ProcessStateSnapshot` proto does not carry it, so it is not surfaced by the
explorer; it is mentioned here only for completeness.

## Capabilities — what a foreground process is allowed to do

Process **capabilities** (`ProcessCapabilityEnum`) are a bitmask of "while-in-use"
grants that travel with importance — e.g. a foreground service may keep location
or microphone access. The wire carries them as the `capability_flags` int
bitmask; the importer decodes each set bit with `ProcessCapabilityEnum_Name()`
and joins the names into a `" | "`-separated string (`"none"` if zero), stored in
the `capabilities` column. Representative enum values:

| Name | Name |
| --- | --- |
| FOREGROUND_LOCATION | FOREGROUND_CAMERA |
| FOREGROUND_MICROPHONE | NETWORK |
| BFSL (Background FGS Launch) | FOREGROUND_AUDIO_CONTROL |

`BFSL` is notable: it is the capability that lets a process start a foreground
service from the background — itself a function of who is keeping the process
important. Capabilities can be conferred *through* a binding, which is why they
matter for the graph view.

## persistent / top / foreground-service

Some importance comes straight from a process's own role rather than from
relationships:

- **persistent** — a `system` / persistent process (`persistent == 1`). These are
  pinned near the bottom of the adj range and are effectively never killed; the
  explorer flags them so you can tell the system backbone from app processes.
- **top** — the process hosting the foreground activity (proc state `TOP`).
- **foreground service** — a process running an FGS (proc state
  `FOREGROUND_SERVICE`); these are protected so user-visible ongoing work (music,
  navigation) survives memory pressure.

## Bindings and providers — importance through relationships

This is the part that makes importance a *graph* and not just a per-process
property, and it is the central thing the explorer exists to show.

When process **A binds a service** hosted by process **B** (`bindService`), B's
importance is raised to at least A's — A is keeping B alive. If the binding uses
`Context.BIND_FOREGROUND_SERVICE`, B is pulled up to foreground-service
importance. The producer records each such edge as a `ServiceBinding` with
`client_pid`, `service_id`, and a `foreground` flag set exactly when
`BIND_FOREGROUND_SERVICE` is present in the connection flags; the UI surfaces
that flag as `foreground` on `_ps_service_binding`. The same effect exists for
**content providers**: a process holding a reference to another process's
provider keeps it alive. Provider edges are now first-class — a `ProviderBinding`
carries `client_pid`, `provider_id`, and a `stable` flag
(`ContentProviderConnection.stable`) — populated from the one-shot dumpsys path.

The single most useful field for "why is this process still alive?" is
**`adj_source_pid`** — the pid of the process keeping this one alive, i.e. the
**adj source** (`tables.py`, `proto Process.adj_source_pid`). AMS records, when it
computes a process's adj, *which other process* was the dominant reason —
typically the client at the other end of a binding or provider reference.
Following `adj_source_pid` from a surprisingly high-importance background process
leads you to the client responsible, which is exactly the chain the graph view
draws as edges. `adj_source_pid` is 0 when the process's importance comes from
its own role rather than an external reference.

## reason (OomChangeReasonEnum) — why a recompute happened

AMS doesn't recompute oom_adj continuously; it does so in response to discrete
events, each tagged with a **reason** (`OomChangeReasonEnum`). The importer
resolves the value with `OomChangeReasonEnum_Name()` and stores the name in the
snapshot's `reason` column. Representative values:

| Name | Name |
| --- | --- |
| NONE | SYSTEM_INIT |
| ACTIVITY | BACKUP |
| FINISH_RECEIVER | SHELL |
| START_RECEIVER | REMOVE_TASK |
| BIND_SERVICE | UID_IDLE |
| UNBIND_SERVICE | STOP_SERVICE |
| START_SERVICE | EXECUTING_SERVICE |
| GET_PROVIDER | RESTRICTION_CHANGE |
| REMOVE_PROVIDER | COMPONENT_DISABLED |
| UI_VISIBILITY | FOLLOW_UP |
| ALLOWLIST | RECONFIGURATION |
| PROCESS_BEGIN | SERVICE_BINDER_CALL |
| PROCESS_END | BATCH_UPDATE_REQUEST |
| SHORT_FGS_TIMEOUT | |

These reasons are exactly the events that change importance — note how
`BIND_SERVICE` / `UNBIND_SERVICE` and `GET_PROVIDER` / `REMOVE_PROVIDER` are the
binding and provider lifecycle events from the previous section.

In the **reconstruction path** ([parsing](trace-processor/03-parsing.md)), the
importer keeps a running AMS model and emits a fresh snapshot each time the
oom-adj `seq_id` advances; the triggering reason is stored as the
`OomChangeReasonEnum` name in `__intrinsic_android_process_state_snapshot.reason`
and projected straight through to `_ps_snapshot.reason` (`tables.py`,
`relations.ts:27`). So in a reconstructed trace the snapshot timeline is literally
a timeline of "AMS recomputed importance because X happened", and you can step
from one binding/provider event to the next and watch the graph and adj scores
change. For a one-shot `dumpsys activity` snapshot there is no triggering event,
so `reason` is NULL.

With this model in hand, the [device proto schema](device/02-proto-schema.md)
and [importer tables](trace-processor/02-tables.md) show exactly which of these
fields are carried on the wire and where they land.
