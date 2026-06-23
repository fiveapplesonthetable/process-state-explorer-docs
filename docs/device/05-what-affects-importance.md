# What affects importance — and what the explorer captures

A process's oom-adj / importance is the sum of many inputs that ActivityManager
evaluates on every adjuster pass. The Process State Explorer captures *most* of
the structural ones and leaves the rest unpopulated. This page enumerates the
factors, maps each to whether the dumpsys snapshot carries it and where it
surfaces, and is explicit about which fields are still absent on the one-shot
`dumpsys activity` path. For the conceptual background on oom-adj itself, see
[process importance background](../02-process-importance-background.md); for the
provider edges that close a previously-large gap, see
[content-provider bindings](04-provider-bindings.md).

## The mental model

ActivityManager computes each process's adj from "what is the process doing"
(itself top, persistent, running a foreground service…) plus "who is keeping it
alive" (bindings and provider references from more-important clients). The
explorer is fed a **compact snapshot** — just enough to draw the graph — so it
captures the structural drivers (persistent, the service *and* provider bindings,
the adj-source pid, the granted capabilities) and the *result* (`oom_score`,
`proc_state`), but not every finer per-process device-state field the richer
incremental event stream can record.

Since the redesign, the importer resolves the enum-valued fields to names before
they reach the UI, so the UI carries **no enum tables of its own** and
`relations.ts` is a plain rename projection (no `NULL`-padding, no `enums.ts`).
A factor is therefore either *captured* (a real column with data) or simply *not
in the snapshot* — there is no longer a layer of declared-empty placeholder
columns padded in by the UI.

## Factor → captured? → where

| Importance factor | Captured by dumpsys snapshot? | Where it lives |
| --- | --- | --- |
| Persistent process | **Yes** | proto `Process.persistent` (7) → `…process_state_process.persistent` → `_ps_process.persistent` |
| Top (foreground activity) | Indirect only | reflected in `oom_score` / `proc_state`; no dedicated top flag |
| Foreground service | **Yes** | per-service FGS type (below) + the binding FG flag; a process *running* an FGS also shows via `proc_state` (`FOREGROUND_SERVICE`) |
| FGS type (DATA_SYNC, LOCATION, CAMERA…) | **Yes** | proto `Service.foreground_service_type` (4), decoded by the importer from the service node |
| Service bindings (client → host) | **Yes** | proto `Service` (2) + `ServiceBinding` (3) → `_ps_service` / `_ps_service_binding` — see [service bindings](03-service-bindings.md) |
| `BIND_FOREGROUND_SERVICE` flag | **Yes** | proto `ServiceBinding.foreground` (3) → `_ps_service_binding.foreground` |
| Content-provider references | **Yes** | proto `Provider` (4) + `ProviderBinding` (5) → `_ps_provider` / `_ps_provider_binding` — see [provider bindings](04-provider-bindings.md) |
| Current proc state | **Yes** | proto `Process.proc_state` (5), `ProcessStateEnum` value → `_ps_process.proc_state` (resolved name, e.g. `BOUND_FOREGROUND_SERVICE`) |
| Capabilities (FG_LOCATION, FG_CAMERA, BFSL…) | **Yes** | proto `Process.capability_flags` (6), `ProcessCapabilityEnum` bitmask → `_ps_process.capabilities` (`" | "`-joined names) |
| adj source pid ("why alive") | **Yes** | proto `Process.adj_source_pid` (8) → `_ps_process.adj_source_pid` |
| oom_adj score | **Yes** | proto `Process.oom_score` (4) → `_ps_process.oom_score` |
| oom-adj change reason | Event path only | `_ps_snapshot.reason` (`OomChangeReasonEnum` name); `NULL` for a one-shot dumpsys snapshot |
| Sched group | No | not in the snapshot |
| Frozen / cached | No | not in the snapshot |
| Device state (awake, unlocking, shade…) | No | not in the snapshot |
| Special-process pids (home, heavy-weight, previous, dozing) | No | not in the snapshot |
| Idle allowlist | No | not in the snapshot |
| UID grouping | No | not in the snapshot |

## The captured factors, precisely

The producer's `Process` message
(`frameworks/base/services/core/java/com/android/server/am/ProcessStateSnapshotDataSource.java:184`–`199`)
writes `pid`, `uid`, `name`, `oom_score`, `proc_state`, `capability_flags`,
`persistent`, and `adj_source_pid`. Three points are worth calling out:

- **`oom_score` is written *unconditionally*** because oom_adj 0
  (`FOREGROUND_APP_ADJ`) is meaningful, and the importer reads it unconditionally
  for the same reason (`ProtoOutputStream` drops a zero-valued singleton on the
  wire, so an absent value unambiguously decodes to adj 0).
- **`proc_state` is normalised** through
  `ActivityManager.processStateAmToProto(...)` to a `ProcessStateEnum` value, so
  the snapshot and the incremental events share one encoding; the importer
  resolves it to a name (e.g. `BOUND_FOREGROUND_SERVICE`).
- **`capability_flags`** carries the `ProcessCapabilityEnum` bitmask, resolved to
  a `" | "`-joined name string (`"none"` if zero).

The structural "who keeps whom alive" edges — service bindings (with the
`BIND_FOREGROUND_SERVICE` flag and the per-service FGS type) and now provider
bindings (with the `stable` flag) — are captured via
`Service`/`ServiceBinding` and `Provider`/`ProviderBinding`. The adj-source pid
is the snapshot's single most useful "why is this process alive" hint for nodes
whose importance comes from being a binding *source*.

## What is still absent, and why

The remaining factors are simply **not in the `ProcessStateSnapshot` proto** —
there is no UI-side placeholder column padding them anymore; the projection in
`ui/src/plugins/com.android.ProcessState/relations.ts` selects exactly the
columns the importer produces:

```ts
CREATE PERFETTO VIEW _ps_process AS
 SELECT snapshot_id, pid, uid, name, oom_score, proc_state, capabilities,
        persistent, adj_source_pid
 FROM __intrinsic_android_process_state_process
```
(`relations.ts:30`–`33`)

So the finer per-process device-state inputs (sched group, frozen/cached state,
awake/unlocking/notification-shade, the special-process pids, the idle allowlist,
UID grouping) are not modelled on the dumpsys path at all. The `_ps_snapshot`
view carries only `id`, `ts`, and `reason`
(`reason` being the `OomChangeReasonEnum` name on the reconstruction path,
`NULL` on the one-shot dumpsys path).

## Takeaways for extenders

- The graph's structure (nodes, oom-score, proc-state, capabilities, service
  edges + FG flag + FGS type, provider edges + stable flag, "why alive" via
  adj-source) is real and trustworthy on the dumpsys path.
- Anything not listed above (sched group, frozen/cached, device state, special
  pids, UID grouping) is a *capture* gap — there is no column for it now; adding
  one means a producer + proto + importer + `relations.ts` change.
- The prioritized list of remaining gaps is in
  [gaps and future work](../guides/03-gaps-and-future-work.md).
