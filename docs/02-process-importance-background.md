# Process importance background

This page is the conceptual foundation the rest of the docs build on. It explains
how Android decides a process's *importance* — the model the Process State
Explorer visualizes. If you already know oom_adj, proc state, and the
binding/provider "adj source" mechanism, skim the enum tables and move on. The
concrete vocabulary used throughout the UI comes from the enum maps in
`ui/src/plugins/com.android.ProcessState/enums.ts`, which mirror the platform
enums exactly; the tables below quote those values directly so you can map a
number you see in a grid to its meaning.

## oom_adj — the one number that decides life and death

Every Android app process has an **oom_adj** score (also called the adjustment).
The kernel's Low Memory Killer (**lmkd**, the userspace Low Memory Killer Daemon
in modern Android) uses it to choose victims when memory runs low: higher adj =
less important = killed first. The persistent system process sits near the bottom
(most protected); empty cached apps sit at the top (killed first). The producer
records the live value as `cur_adj` and a short human tier label as `adj_tier`
(e.g. `"fg"`, `"svc"`, `"cch"`) per process
(`ActivityDumpsysDataSource.java:169`,
`protos/.../frameworks_base_trace_packet.proto:121`).

`cur_adj` is written *unconditionally* by the producer (and read unconditionally
by the importer) precisely because oom_adj 0 — `FOREGROUND_APP_ADJ` — is a
meaningful value. `ProtoOutputStream` omits zero-valued singleton fields on the
wire, so an absent int decodes as 0; a field whose 0 is meaningful must therefore
be treated carefully, which is why `cur_adj` is never elided.

ActivityManager doesn't pick the adj number directly; it computes it from a
**process state** (proc state), a **sched group**, and a set of
**capabilities**, all recomputed together whenever something changes. Those three
are the inputs; oom_adj is the output.

## PROCESS_STATE — what the process is doing

The proc state (`android.app.ProcessStateEnum`, recorded as `cur_proc_state`,
`ActivityDumpsysDataSource.java:179`) is the coarse "what role does this process
play right now" classification. It is ordered from most to least important; the
UI renders the raw int via the `PROCESS_STATE` map (`enums.ts:24`):

| Value | Name | Value | Name |
| --- | --- | --- | --- |
| -1 | UNKNOWN | 10 | SERVICE |
| 0 | PERSISTENT | 11 | RECEIVER |
| 1 | PERSISTENT_UI | 12 | TOP_SLEEPING |
| 2 | TOP | 13 | HEAVY_WEIGHT |
| 3 | BOUND_TOP | 14 | HOME |
| 4 | FOREGROUND_SERVICE | 15 | LAST_ACTIVITY |
| 5 | BOUND_FOREGROUND_SERVICE | 16 | CACHED_ACTIVITY |
| 6 | IMPORTANT_FOREGROUND | 17 | CACHED_ACTIVITY_CLIENT |
| 7 | IMPORTANT_BACKGROUND | 18 | CACHED_RECENT |
| 8 | TRANSIENT_BACKGROUND | 19 | CACHED_EMPTY |
| 9 | BACKUP | 20 | NONEXISTENT |

Note the entries that exist *only* because of an external reference: `BOUND_TOP`
(a process bound by the TOP process) and `BOUND_FOREGROUND_SERVICE` (bound with
`BIND_FOREGROUND_SERVICE`). These are the proc-state fingerprints of the binding
mechanism described below — a process that would otherwise be `SERVICE` or
`CACHED_*` gets promoted because someone is holding onto it.

## SCHED_GROUP — scheduling priority class

Alongside the adj, AMS assigns a CPU **sched group** (`ProcessList.SCHED_GROUP_*`),
which maps to a cgroup / scheduling tier. The explorer renders it via the
`SCHED_GROUP` map (`enums.ts:50`):

| Value | Name |
| --- | --- |
| 0 | BACKGROUND |
| 1 | RESTRICTED |
| 2 | DEFAULT |
| 3 | TOP_APP |
| 4 | TOP_APP_BOUND |
| 5 | FOREGROUND_WINDOW |

(The dumpsys snapshot does not carry sched group; `_ps_process.cur_sched_group`
is declared `NULL` there and only populated on the legacy path —
`dumpsys_source.ts:53`. It is documented here because it is a first-class input to
importance and appears in the legacy data.)

## Capabilities — what a foreground process is allowed to do

Process **capabilities** (`ActivityManager.PROCESS_CAPABILITY_*`) are a bitmask
of "while-in-use" grants that travel with importance — e.g. a foreground service
may keep location or microphone access. The explorer renders them as
`A | B` flag strings via the `CAPABILITY` bit list (`enums.ts:117`):

| Bit | Name | Bit | Name |
| --- | --- | --- | --- |
| 1<<0 | FG_LOCATION | 1<<5 | USER_RESTRICTED_NETWORK |
| 1<<1 | FG_CAMERA | 1<<6 | FG_AUDIO_CONTROL |
| 1<<2 | FG_MICROPHONE | 1<<7 | CPU_TIME |
| 1<<3 | POWER_RESTRICTED_NETWORK | 1<<8 | IMPLICIT_CPU_TIME |
| 1<<4 | BFSL (Background FGS Launch) | | |

`BFSL` (1<<4) is notable: it is the capability that lets a process start a
foreground service from the background — itself a function of who is keeping the
process important. Capabilities can be conferred *through* a binding, which is why
they matter for the graph view.

## persistent / top / foreground-service

Some importance comes straight from a process's own role rather than from
relationships:

- **persistent** — a `system` / persistent process (`persistent == 1`,
  `ActivityDumpsysDataSource.java:174`). These are pinned near the bottom of the
  adj range and are effectively never killed; the explorer flags them so you can
  tell the system backbone from app processes.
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
importance. The producer records each such edge as a `Binding` with
`client_pid`, `service_id`, and a `foreground` flag set exactly when
`BIND_FOREGROUND_SERVICE` is present in the connection flags
(`ActivityDumpsysDataSource.java:227`); the UI surfaces that flag as
`flag_foreground_service` (`dumpsys_source.ts:67`). The same effect exists for
**content providers**: a process holding a reference to another process's
provider keeps it alive. (Provider edges are not yet in the snapshot proto — see
the gap note in [the overview](01-overview.md) and
[add provider bindings](guides/02-add-provider-bindings.md).)

The single most useful field for "why is this process still alive?" is
**`adj_source_pid`** — the pid of the process keeping this one alive, i.e. the
**adj source** (`ActivityDumpsysDataSource.java:175`,
`tables.py:79`). AMS records, when it computes a process's adj, *which other
process* was the dominant reason — typically the client at the other end of a
binding or provider reference. Following `adj_source_pid` from a surprisingly
high-importance background process leads you to the client responsible, which is
exactly the chain the graph view draws as edges. `adj_source_pid` is 0 when the
process's importance comes from its own role rather than an external reference.

## oom_adj_reason — why a recompute happened

AMS doesn't recompute oom_adj continuously; it does so in response to discrete
events, each tagged with a **reason** (`ActivityManagerInternal.OOM_ADJ_REASON_*`).
The explorer renders it via the `OOM_ADJ_REASON` map (`enums.ts:60`):

| Value | Name | Value | Name |
| --- | --- | --- | --- |
| 0 | NONE | 14 | SYSTEM_INIT |
| 1 | ACTIVITY | 15 | BACKUP |
| 2 | FINISH_RECEIVER | 16 | SHELL |
| 3 | START_RECEIVER | 17 | REMOVE_TASK |
| 4 | BIND_SERVICE | 18 | UID_IDLE |
| 5 | UNBIND_SERVICE | 19 | STOP_SERVICE |
| 6 | START_SERVICE | 20 | EXECUTING_SERVICE |
| 7 | GET_PROVIDER | 21 | RESTRICTION_CHANGE |
| 8 | REMOVE_PROVIDER | 22 | COMPONENT_DISABLED |
| 9 | UI_VISIBILITY | 23 | FOLLOW_UP |
| 10 | ALLOWLIST | 24 | RECONFIGURATION |
| 11 | PROCESS_BEGIN | 25 | SERVICE_BINDER_CALL |
| 12 | PROCESS_END | 26 | BATCH_UPDATE_REQUEST |
| 13 | SHORT_FGS_TIMEOUT | | |

These reasons are exactly the events that change importance — note how
`BIND_SERVICE` / `UNBIND_SERVICE` and `GET_PROVIDER` / `REMOVE_PROVIDER` are the
binding and provider lifecycle events from the previous section.

In the **reconstruction path** ([parsing](trace-processor/03-parsing.md)), the
importer keeps a running AMS model and emits a fresh snapshot each time the
oom-adj `seq_id` advances; the triggering reason is stored in
`__intrinsic_android_am_snapshot.reason` and projected to
`_ps_snapshot.oom_adj_reason` (`tables.py:47`, `dumpsys_source.ts:42`). So in a
reconstructed trace the snapshot timeline is literally a timeline of "AMS
recomputed importance because X happened", and you can scrub from one
binding/provider event to the next and watch the graph and adj scores change. For
a one-shot `dumpsys activity` snapshot there is no triggering event, so `reason`
is unset (0 / `NONE`).

With this model in hand, the [device proto schema](device/02-proto-schema.md)
and [importer tables](trace-processor/02-tables.md) show exactly which of these
fields are carried on the wire and where they land.
