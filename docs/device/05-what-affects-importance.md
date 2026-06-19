# What affects importance — and what the explorer captures

A process's oom-adj / importance is the sum of many inputs that ActivityManager
evaluates on every adjuster pass. The Process State Explorer captures *some* of
them and renders the rest as empty columns. This page enumerates the factors,
maps each to whether the dumpsys snapshot carries it and where it surfaces, and
is explicit about which UI columns are declared `NULL`/`0` in
`dumpsys_source.ts` only because the one-shot `dumpsys activity` snapshot does
not contain them. For the conceptual background on oom-adj itself, see
[process importance background](../02-process-importance-background.md); for the
single biggest missing factor, see
[content-provider bindings](04-provider-bindings.md).

## The mental model

ActivityManager computes each process's adj from "what is the process doing"
(itself top, persistent, running a foreground service…) plus "who is keeping it
alive" (bindings and provider references from more-important clients). The
explorer is fed a **compact snapshot** — just enough to draw the graph — so it
captures the structural drivers (persistent, the bindings, the adj-source pid)
and the *result* (`cur_adj`, `adj_tier`, `cur_proc_state`), but not the many
finer per-process device-state fields that the richer
`android.process_state` data source records. Those fields still exist as UI
columns (the grid schema and enum renderers in
`ui/src/plugins/com.android.ProcessState/enums.ts` are shared across both data
sources), they are simply unpopulated on the dumpsys path.

## Factor → captured? → where

| Importance factor | Captured by dumpsys snapshot? | Where it lives |
| --- | --- | --- |
| Persistent process | Yes | proto `Process.persistent` (6) → `__intrinsic_android_am_process.persistent` → `_ps_process.persistent` |
| Top (foreground activity) | Indirect only | reflected in `cur_adj` / `adj_tier` / `cur_proc_state`; no dedicated top flag, and `_ps_snapshot.top_process_state` is `NULL` |
| Foreground service | Partial | the **binding** FG flag is captured (below); whether a process is *running* an FGS shows only via `cur_proc_state` (`FOREGROUND_SERVICE`) |
| FGS type (DATA_SYNC, LOCATION, CAMERA…) | No | `FGS_TYPE` enum + `fg_service_types`/`foreground_service_type` columns exist in `enums.ts`, but the AM snapshot carries no FGS-type field |
| Service bindings (client → host) | **Yes** | proto `Service` (2) + `Binding` (3) → `_ps_service` / `_ps_binding` — see [service bindings](03-service-bindings.md) |
| `BIND_FOREGROUND_SERVICE` flag | **Yes** | proto `Binding.foreground` (3) → `_ps_binding.flag_foreground_service` |
| Content-provider references | **No** | `_ps_provider` / `_ps_provider_binding` are empty `WHERE 0` placeholders — see [provider bindings](04-provider-bindings.md) |
| Current proc state | Yes | proto `Process.cur_proc_state` (8) → `_ps_process.cur_proc_state` (rendered via `PROCESS_STATE`) |
| adj source pid ("why alive") | **Yes** | proto `Process.adj_source_pid` (7) → `_ps_process.adj_source_pid` |
| oom_adj score + tier label | Yes | proto `Process.cur_adj` (4) + `adj_tier` (5) → `_ps_process.cur_adj` / `adj_type` |
| oom-adj change reason | Event path only | `_ps_snapshot.oom_adj_reason` from `reason` (rendered via `OOM_ADJ_REASON`); `0`/NONE for a one-shot dumpsys snapshot |
| Sched group | No (column exists) | `_ps_process.cur_sched_group` declared `NULL` |
| Capabilities (FG_LOCATION, BFSL…) | No (column exists) | `_ps_process.cur_capability` declared `NULL`; `CAPABILITY` renderer present |
| Frozen / cached | No (columns exist) | `_ps_process.is_frozen` and `cached_adj` declared `NULL` |
| Device state (awake, unlocking, shade…) | No (columns exist) | `_ps_snapshot.is_awake` / `unlocking` / `expanded_notification_shade` declared `0` |
| Special-process pids (home, heavy-weight, previous, dozing) | No (columns exist) | `_ps_snapshot.home_pid` / `heavy_weight_pid` / `previous_pid` / `dozing_ui_pid` declared `NULL` |
| Idle allowlist | No (column exists) | `_ps_snapshot.idle_allowlist_appids` declared `NULL` |
| UID grouping | No (relation empty) | `_ps_uid` is an empty `WHERE 0` placeholder |

## The captured factors, precisely

The producer's `Process` message
(`frameworks/base/services/core/java/com/android/server/am/ActivityDumpsysDataSource.java:76`–`84`)
writes `pid`, `uid`, `name`, `cur_adj`, `adj_tier`, `persistent`,
`adj_source_pid`, and `cur_proc_state`. `cur_adj` is written *unconditionally*
because oom_adj 0 (`FOREGROUND_APP_ADJ`) is meaningful, and the importer reads it
unconditionally for the same reason (`ProtoOutputStream` drops a zero-valued
singleton on the wire, so an absent value unambiguously decodes to adj 0). The
two structural "who keeps whom alive" edges — service bindings and the
`BIND_FOREGROUND_SERVICE` flag — are captured via `Service`/`Binding`. The
adj-source pid is the snapshot's single most useful "why is this process alive"
hint for nodes whose importance comes from being a binding *source*.

## The declared-empty fields, and why

`ui/src/plugins/com.android.ProcessState/dumpsys_source.ts` projects the
intrinsic tables onto the `_ps_*` views, and pads each view with the columns the
richer `android.process_state` schema has but the snapshot lacks. They are filled
with `NULL` (or `0`) **so the explorer's shared projections resolve and render
empty** rather than throwing on a missing column:

```ts
CREATE PERFETTO VIEW _ps_snapshot AS
 SELECT id, ts, COALESCE(reason, 0) AS oom_adj_reason, 0 AS is_awake, 0 AS unlocking,
   0 AS expanded_notification_shade, 0 AS last_memory_level_normal,
   NULL AS top_process_state, NULL AS home_pid, NULL AS heavy_weight_pid,
   NULL AS previous_pid, NULL AS dozing_ui_pid, NULL AS idle_allowlist_appids
 FROM __intrinsic_android_am_snapshot
```

```ts
CREATE PERFETTO VIEW _ps_process AS
 SELECT snapshot_id, pid, uid, name AS process_name, cur_adj,
   adj_tier AS adj_type, persistent, adj_source_pid, cur_proc_state,
   NULL AS cur_sched_group, NULL AS cur_capability,
   NULL AS is_frozen, NULL AS cached_adj
 FROM __intrinsic_android_am_process
```

So the per-snapshot device-state fields (`is_awake`, `unlocking`,
`expanded_notification_shade`, `last_memory_level_normal`, `top_process_state`,
`home_pid`, `heavy_weight_pid`, `previous_pid`, `dozing_ui_pid`,
`idle_allowlist_appids`) and the per-process fields (`cur_sched_group`,
`cur_capability`, `is_frozen`, `cached_adj`) are present as columns but never
carry data on the dumpsys path. The enum machinery for them is already wired:
`enums.ts` maps `cur_sched_group` through `SCHED_GROUP`, `cur_capability` through
the `CAPABILITY` bitmask, `top_process_state` through `PROCESS_STATE`, and so on
— these renderers fire automatically the moment a column is non-null.

## Takeaways for extenders

- The graph's structure (nodes, tiers, service edges, FG flag, "why alive" via
  adj-source) is real and trustworthy on the dumpsys path.
- Anything rendered blank — sched group, capabilities, frozen/cached, device
  state, special pids, UID grouping, provider edges, FGS type — is a *capture*
  gap, not a UI gap: the column/renderer already exists.
- Closing any one of them is a producer + proto + importer change feeding an
  already-built UI column. The prioritized list is in
  [gaps and future work](../guides/03-gaps-and-future-work.md).
