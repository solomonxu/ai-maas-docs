# GPU Governance

[English](./04-gpu-governance.en.md) | [简体中文](./04-gpu-governance.md)

> Audience: platform administrators, tenant administrators, and GPU operations personnel
> Prerequisites: `scheduler-service` and the GPU collection pipeline have been deployed; nodes/gpu-agent have reported GPU snapshots; access to the `gpu` module APIs and pages; corresponding webhook/wecom/email channels have been configured for alert delivery
> Risk level: High (policy changes, freeing VRAM, cancelling queue entries, orphan acknowledgement, process termination, break-glass, and alert rule changes)
> Verified version: checked against the current repository code and governance docs (2026-12-15)

## Overview

GPU governance is provided by the frontend `/gpu` page (three tabs: Resources / Leases / Events), the admin panel "GPU Policies" page (`/admin/policies`), and `scheduler-service`. Core resource semantics are divided into three layers:

- **`gpu_lease` (Lease)**: VRAM budget admission and ownership record, supporting `TASK` (released when the task ends), `RESIDENCY` (held while a model is resident), and `WORKER_BASE` (basic process reservation); states include `QUEUED`, `RESERVED`, `RUNNING`, `RELEASING`, `ORPHANED`, `RELEASED`, `CANCELLED`, `EXPIRED`.
- **`gpu_allocation` (Allocation/Observation)**: evidence of actual task/process usage, used to display task context, actual VRAM, and release events; no longer serves as a second task state machine.
- **`gpu_device` (Physical device)**: device-level actual `used/free`, utilization, temperature, power, container/PID snapshots, and device-level unmanaged baseline reported by gpu-agent.

The page also shows three metrics: "Actual usage", "VRAM budget", and "Unmanaged VRAM". Budget comes from active leases; actual usage comes from device-level reports and worker/task context; unmanaged is the difference after subtracting active lease budgets, device baseline, and known resident usage from actual used VRAM (alerts only, does not automatically kill processes).

**QoS and failure domain boundaries**: Leases are a hard VRAM constraint; interactive demand (`/internal/gpu/qos/demands`) is a soft signal that can drive batch tasks to yield at safe points or influence admission, but does not grant VRAM, and the GPU page currently provides no separate demand panel. ROCm has no MIG, so no GPU hard partitioning is done; a single GPU runs only one training/evaluation task at a time, while online inference/image/translation share VRAM and admission through leases. The scheduler currently has no multi-replica HA; on failure new tasks default to fail-closed (break-glass is limited to statically reserved budget and still checks actual free).


![GPU governance](../images/admin-guide/en/gpu-governance.png)

*Figure 1: GPU governance*

## Entry Points

- Frontend navigation: **Infrastructure → GPU Governance** `/gpu?section=resources|leases|events`; legacy routes `/gpu/allocations` redirect to `/gpu?section=leases`, and `/gpu/events` redirect to `/gpu?section=events`.
- "Resources" tab: cluster GPU cards, governance observability, runtime residency, device detail hover panel (realtime/trend/processes), idle unload policy dialog, GPU alerts dialog, break-glass dialog.
- "Leases" tab: active leases/queue, unmanaged usage, recently ended; lease detail drawer (overview/timeline/process evidence).
- "Events" tab: events aggregated by operation, raw event audit, event detail panel, export raw events CSV.
- Admin panel: `/admin/policies` (GPU Policies, proxying the scheduler's `/api/v1/gpu-policies`).
- Main APIs:
  - Cluster/devices: `GET /api/v1/gpus`, `GET /api/v1/gpus/latest`, `GET /api/v1/gpus/{nodeId}/{deviceIndex}`, `GET /api/v1/gpus/{nodeId}/{deviceIndex}/metrics`, `GET /api/v1/gpus/metrics-summary`
  - Usage/unmanaged: `GET /api/v1/gpu-usage`, `GET /api/v1/gpu-usage/unmanaged`, `PUT /api/v1/gpu-devices/{nodeId}/{deviceIndex}/unmanaged-allowance`
  - Leases: `GET /api/v1/gpu-leases`, `GET /api/v1/gpu-leases/page`, `GET /api/v1/gpu-leases/{id}`, `GET /api/v1/gpu-leases/{id}/timeline`, `POST /api/v1/gpu-leases/{id}/cancel`, `POST /api/v1/gpu-leases/{id}/ack`, `POST /api/v1/gpu-leases/ack-orphans`
  - Allocations/events: `GET /api/v1/gpu-allocations`, `POST /api/v1/gpu-allocations/{id}/release`, `GET /api/v1/gpu-events`, `GET /api/v1/gpu-events/groups`, `GET /api/v1/gpu-observability`
  - Policies: `GET /api/v1/gpu-policies`, `GET/PUT /api/v1/gpu-policies/{scope}`
  - Alerts: `GET/POST /api/v1/gpu-alert-rules`, `PUT/DELETE /api/v1/gpu-alert-rules/{id}`, `GET /api/v1/gpu-alert-events`
  - Break-glass: `GET/POST/DELETE /api/v1/gpu-break-glass`
  - Process termination: `POST /api/v1/gpu/kill-process`

## Steps

### 1. View the resource view and per-device details

1. Go to "GPU Governance → Resources". The top shows online nodes/total and online GPU count, actual VRAM usage, active leases (including queued/releasing/needs-acknowledgement summary), and items requiring action; the top buttons provide Global Idle Unload Policy, GPU Alerts (with a firing count badge), and Break-glass.
2. Click "Governance Observability" to expand the last 24 hours: lease health (queued/allocated/running/release-pending/needs-acknowledgement and total), model file cache hit rate (cumulative worker hit/miss, not GPU VRAM or KV cache; shows `—` when there are no samples), runtime unloading (idle/Guard and worker count), anomalies (release discrepancies and unmanaged).
3. The toolbar supports search by node name/ID, online/offline filter, vendor filter, sort by utilization/VRAM%/temperature/default, and trend range 5m/15m/30m/60m.
4. Node cards are grouped by online/offline: online nodes show state labels for each GPU (such as in use/idle/not loaded/offline/asleep `cold`), utilization and short VRAM trend, VRAM `used/total`, allocated budget and active lease count, orphan budget/unmanaged hints, and task summary (at most 3 entries, with task ID copy); offline nodes are collapsed.
5. Click "Details" on a card to open the per-device hover panel:
   - **Realtime**: vendor/architecture, utilization, temperature, power, VRAM, state, unmanaged baseline and "Manage baseline", occupying container/task table (container, runtime, task, PID, VRAM); silently refreshes every 10 seconds, and prompts that data may be stale when older than 60 seconds.
   - **Trend**: 5m/1h/24h time ranges, showing utilization/VRAM% and temperature/power curves (temperature reference line at 85℃).
   - **Processes**: lists PID and VRAM by container, and allows "Terminate" for that container's occupying process (sends `TERM`, with secondary confirmation).
6. Process termination requires the `gpu:kill` permission. The backend only allows terminating PIDs belonging to the current running allocation/device report for that `(nodeId, deviceIndex)`, and rejects `pid<=1`; the global switch `maas.gpu.kill.enabled` (default `true`) can disable it, and the operation writes a `gpu_event(type=kill)` audit entry.

### 2. Free runtime resident VRAM

1. When imagegen-worker has a model loaded, the Resources page shows a "Runtime Residency" section: each worker displays node, model, busy/idle, resident/peak VRAM, last used, idle reclamation TTL, idle countdown, corresponding resident lease state and budget; while busy, release is disabled with the message "Task running, cannot release for now".
2. Click "Free resident VRAM" for a single worker or "Free all idle resident", confirm to call the imagegen unload API and wait up to about 30 seconds for unload confirmation; the result shows cluster actual VRAM and resident VRAM before/after release, and explicitly warns when unconfirmed.
3. This action unloads the model/frees VRAM and is not the same as lease state acknowledgement; lease closure is completed by the runtime reporting `resident_unloaded` or by release reconciliation. See ADR-0021 for related policy and implementation.

### 3. Manage leases, queue, and unmanaged usage

1. Go to "GPU Governance → Leases". Top cards: active leases (including basic reservation), queued, needs action (release-pending/needs acknowledgement), unmanaged; clicking a card quickly filters. The lower views are "Leases and Queue", "Unmanaged Usage", and "Recently Ended".
2. Lease list status filters: active/queue (`ACTIVE`), `QUEUED`, `RESERVED`, `RUNNING`, `RELEASING`, `ORPHANED`, `RELEASED`; supports server-side search by task, Worker, node, container, PID, and task context title; column settings can show/hide device usage, resource cost, and running/heartbeat columns.
3. Table fields include state (with reason subtext, such as release unconfirmed/waiting for reconciliation/task ended · model resident), task (title/subtitle/phase and progress; marked stale if not updated for over 2 minutes), node/GPU (hostname + full node ID copyable), VRAM budget, actual usage/utilization (source: task report/allocation report/not reported/not applicable), device usage, resource cost (budget/actual GiB·h, observation only, not billing), running/heartbeat (highlighted if heartbeat is older than 2 minutes), end time (history page).
4. `WORKER_BASE` basic leases are aggregated by node+GPU as "Basic Process Reservation", showing worker count/total budget/device actual, with task actual marked "Not applicable"; expand to see each worker's budget, state, and heartbeat.
5. Available actions:
   - `QUEUED` leases can be "Cancel queue", which only cancels admission that has not yet started and does not affect running tasks.
   - `ORPHANED` leases can be "Mark as released" (single or batch), requiring a reason and secondary confirmation; **this only updates lease state to `RELEASED` and writes a `lease_ack` audit entry; it does not terminate processes**.
   - Click a task or "Details" to open the right drawer: overview (task, Worker, runtime, type, node/GPU, budget/actual/device usage, release observation and baseline, priority, PID, container, latest reconciliation, etc.), task context (collapsible prompt, progress, duration and resource consumption, open task details), process evidence, timeline (`requested → queued → promoted → reserved → load_started → loaded → release_requested → released`, etc., with evidence).
6. "Unmanaged Usage" lists containers without leases (`NO_LEASE`), unknown PIDs (`UNKNOWN_PID`), total-only differences (`NO_CONTAINER`), and known residents (`KNOWN_RESIDENT` / `RESIDENT_UNLEASED`, such as transitional imagegen states not yet connected to leases); click "View device" to open the per-device panel or set a baseline.
7. Release confirmation flow: after a worker requests release, the lease enters `RELEASING`; the scheduler reconciles against the release baseline and sets `RELEASED` once actual VRAM drop reaches the threshold (default 256 MiB); if still unconfirmed after timeout (imagegen 60s, translation/default 120s), it becomes `ORPHANED`. Reconnection/heartbeat loss exceeding the threshold also marks orphans. When the runtime reports `resident_unloaded` with `leaseId`, it can directly close the lease as `RELEASED`. If a newer active lease appears for the same task/worker, `GPU_ORPHAN_SUPERSEDE_ENABLED` (default `true`) can automatically close old orphans; `GPU_ORPHAN_AUTO_ACK_ENABLED` (default `false`) can automatically mark as released based on an age threshold.

### 4. View scheduling events

1. Go to "GPU Governance → Events". By default events are aggregated by operation (same lease/correlation/task/worker merged within a 30-second window, so one unload can collapse into a single "Model unloaded" row); switch to "Raw" to view all raw events.
2. The toolbar supports search by object/Worker/node/model (300ms debounce), event type filter (allocation, release, idle unload, idle timeout unload, wakeup, manual release, Guard unload, cache eviction, release discrepancy, model residency started, model unloaded, lease lifecycle, offline), time range (24h/7d/30d/90d/all), current/archived events, reset, and "Export raw events CSV" (up to 5000 rows).
3. The list shows event/phase, object (identifies image generation/training/compression/inference/translation residency/basic process reservation by taskId prefix, etc.), node/GPU, VRAM evidence (resident/peak/observed/actual drop/baseline/budget), reason/source, and time.
4. Click "Details" to open the event detail panel to view related object, VRAM evidence, raw `detail` JSON, copy event ID, view the corresponding lease, and navigate previous/next across pages.

### 5. Configure GPU policies

1. Click "GPU Idle Unload Policy (Global)" at the top of the Resources page: configure idle unload threshold `idleTtlSeconds` (seconds, `0`=disabled), "Wake on request" `wakeOnRequest` (default off), and "Max concurrent cold starts" `maxConcurrentWakeups` (default 2, minimum 1); changes take effect for newly issued/re-woken endpoints after saving, and the page notes they take effect on service restart.
2. In "Admin Panel → GPU Policies" finer scopes can be managed:
   - `scope`: `global` / `runtime` / `endpoint`; when not global, `scopeKey` can be filled (such as `model-server` or a runtime/endpoint key);
   - Platform administrators can fill tenant ID; tenant administrators are automatically limited to their own tenant;
   - Fields also include "Allow releasing training VRAM" `unfreeTraining` (default off).
3. Precedence: `endpoint` exact match (falls back to `runtime` if no match) → `runtime` → `global` → built-in defaults (`idleTtl=0`, `wakeOnRequest=false`, `maxConcurrentWakeups=2`, `unfreeTraining=false`).
4. Manual release of training tasks is protected by `unfreeTraining`: when disabled, `POST /api/v1/gpu-allocations/{id}/release` is rejected; after retries fail for `manual_release`, it records `manual-unconfirmed` and writes an event.

### 6. Manage GPU alerts

1. Click "GPU Alerts" on the Resources page to open a minimizable hover panel with "Rules" and "Events" tabs.
2. New/edit rule fields: name, metric, comparator (`>`, `>=`, `<`, `<=`), threshold, duration seconds (default 60), severity (`info` / `warning` / `critical`), channel (`webhook` / `wecom` / `email`), target (URL or comma-separated emails), scope (`all` / `node` / `device`), node ID, device index, and enable switch.
3. Currently selectable metrics on the page: `temp_c`, `util_percent`, `memory_utilization`, `power_w`, `vram_used_bytes`, `idle_unload_count`, `cache_eviction_count`, `guard_unload_count`, `observed_mismatch_count`, `known_resident_count`; idle unload/cache eviction are normal operational metrics, and the page notes they are not recommended for alerting. The backend allowlist also supports `lease_timeout_count` and `orphaned_count` (not currently listed in the UI dropdown, but configurable via API).
4. Trigger semantics are "sustained satisfaction": it triggers only when all raw samples within the `durationSeconds` window satisfy the comparison condition; if no longer satisfied within the window, it closes as `resolved`. Disabling or deleting a rule automatically sets events still in firing to `resolved`.
5. The Events tab can filter by all/`firing`/`resolved`, showing state, severity, node/GPU, metric, value, message, and time. Email subject/body support environment label, structured context, explicit deep links, and recovery notifications; related variables: `MAAS_WEB_BASE_URL` (must be the frontend address, not 18080), `MAAS_GPU_RUNBOOK_URL`, `MAAS_ENV_LABEL`.
6. The known-residency default rule `910005` (`known_resident_count > 0` for 300 seconds, warning) must have `channel/target` configured in a new environment via the alert page or `PUT /api/v1/gpu-alert-rules/910005`. The audit summary is disabled by default and can be enabled with `GPU_AUDIT_REPORT_ENABLED`, `GPU_AUDIT_REPORT_CRON`, `GPU_AUDIT_REPORT_CHANNEL`, `GPU_AUDIT_REPORT_TARGET`; event details can be exported as CSV from the Events page. Alert silence windows/maintenance periods and routing by severity are not currently implemented.

### 7. Use Break-glass

1. Click "Break-glass" at the top of the Resources page, fill in the reason, static budget (MiB, range 1 to `GPU_BREAK_GLASS_MAX_BUDGET_MB` default 8192, page step 512, default 4096), and validity duration (5/10/15 minutes, backend maximum 15 minutes), then click "Open window".
2. While the window is active, it shows operator, reason, used/static budget, and remaining time; it can be "Close early". New leases within the window may only use the statically reserved budget and still validate device actual free; opening/closing writes `gpu_event` audits (`break_glass_open`/`break_glass_close`). Opening a new window for the same tenant automatically closes the old window.

### 8. Set device-level unmanaged baseline and QoS observation

1. In the per-device details "Realtime" tab, click "Manage baseline", fill in baseline (MiB, `0` clears) and reason; after setting, usage is refreshed and a `device_allowance` audit event is written. The baseline is only for administrator-confirmed iGPU/system reservations and does not hide container-level unmanaged processes.
2. Interactive QoS: interactive paths such as translation/imagegen register demand and heartbeat, and imagegen/training yield at safe points; demand does not deduct VRAM, does not perform admission, and cannot replace leases. Currently it is only reflected in internal APIs and task context; the GPU page has no separate QoS tab.
3. GPU workload operations guard: any new GPU service must be registered and integrated with `GpuLeaseClient`; run:
   ```bash
   bash deploy/scripts/check-gpu-workloads.sh
   ```

## Field Reference

| Field/State | Description | Default/Values | Risk |
|---|---|---|---|
| Lease state `state` | Budget admission lifecycle | `QUEUED/RESERVED/RUNNING/RELEASING/ORPHANED/RELEASED/CANCELLED/EXPIRED` | Cancel only `QUEUED`; acknowledge only `ORPHANED` and does not kill processes |
| `leaseType` / `leaseKind` | Lease semantics | `TASK` / `RESIDENCY` / `WORKER_BASE` | Basic reservation represents admission budget, not actual task usage |
| `requiredMb` / `actualMb` / `deviceUsedMb` | Budget/actual/device usage | Based on lease and reports | Not reported shows "Not reported", not treated as 0 |
| `reason` | Release reason (`manual`, `manual-unconfirmed`, `idle_ttl`, `not_reported`, etc.) | Written by runtime/scheduler | Affects cold state detection and event audit |
| Unmanaged reason | `NO_LEASE` / `UNKNOWN_PID` / `NO_CONTAINER` / `KNOWN_RESIDENT` | Computed from usage | Alerts only, does not automatically terminate processes |
| `idleTtlSeconds` | Idle unload threshold (seconds) | `0` (disabled) | Shorter values increase cold starts; too small may affect experience |
| `wakeOnRequest` / `maxConcurrentWakeups` | Request auto wake-up and concurrent cold-start limit | `false` / `2` | Too high concurrency may instantly exhaust VRAM |
| `unfreeTraining` | Whether releasing training VRAM is allowed | `false` | When enabled, training can be manually released (still requires deployment/process confirmation) |
| `gpu_break_glass` budget/duration | Time-limited static reserved budget | Max 8192 MiB / 900 seconds | Fault scenarios only, still validates actual free; audit trail |
| Alert rule metric/threshold/duration/channel | Threshold and notification configuration | Duration 60 seconds, severity warning, channel webhook | Normal operational metrics are unsuitable for alerting; misconfiguration may cause noise |
| `GPU_UNMANAGED_THRESHOLD_MB` / `_CHECK_INTERVAL_MS` / `_THROTTLE_MS` | Unmanaged alert threshold/check/throttle | `1024` / `60000` / `300000` | Too low a threshold causes frequent alerts |
| `GPU_LEASE_HEARTBEAT_STALE_MS` / `GPU_ORPHAN_*` | Heartbeat loss and orphan supersede/auto-ack | `180000`; supersede on, auto-ack off | Auto-ack only changes lease state and does not mean the process has exited |
| `MAAS_WEB_BASE_URL` / `MAAS_ENV_LABEL` | Alert email frontend link and environment label | Empty | Must be the frontend address; links contain no token |
| `maas.gpu.kill.enabled` | GPU process termination switch | `true` | Termination is irreversible and requires `gpu:kill` permission |

Permission notes: GPU query/state/events/alerts/break-glass reads are annotated `gpu:read`; policy reads/writes use `quota:read`/`quota:update` (the admin proxy requires an administrator role); manual release `POST /gpu-allocations/{id}/release` is annotated `gpu:release`; cancel queue, orphan acknowledgement, unmanaged baseline, alert rules, and break-glass writes are annotated `gpu:update`; process termination is annotated `gpu:kill`. Note that the permission catalog (`GET /api/v1/admin/permissions`) currently lists only `read` and `release` for the `gpu` module; if permission-level interception is enabled, first verify whether the role permission JSON includes the `update`/`kill` required for administrative actions, otherwise 403 will occur.

## Verification

- The top statistics on the Resources page match the cluster cards; GPU states change with reports, and offline nodes are collapsed; per-device realtime refresh, 5m/1h/24h trend charts work, and the Processes page shows container/PID evidence.
- Lease page state filters/search/pagination work; after cancelling a `QUEUED` lease, its state becomes `CANCELLED` without affecting other running tasks; after acknowledging an `ORPHANED` lease it becomes `RELEASED`, and `orphan_acked` appears in the timeline/events; batch acknowledgement only processes `ORPHANED`.
- After freeing resident VRAM, the worker becomes unloaded (or an unconfirmed unload prompt appears), with before/after VRAM comparison shown; the corresponding lease shows `resident_unloaded`/`released` in the timeline.
- After adjusting the global idle unload policy, the page badge shows "Enabled(Ns)"; when endpoint idle reaches the threshold it enters `cold` and shows the `idle_ttl` release reason; when `wakeOnRequest` is enabled, requests can wake it.
- After saving alert rules, `firing`/`resolved` records appear in the "Events" tab; disabling a rule automatically resolves firing events; unmanaged/orphan/device baseline operations write the corresponding `gpu_event`; break-glass open/close writes audit events.
- Running `bash deploy/scripts/check-gpu-workloads.sh` finds no unregistered GPU workload; unmanaged entries in `GET /api/v1/gpu-usage` can be attributed to containers/PIDs or baselines; event CSV export preserves audit fields.

## Risk and Rollback

- **Cancel queue** only affects leases that have not started; do not use "Mark as released" as a substitute for terminating processes—it does not free actual VRAM or stop tasks, and mis-marking loses budget tracking. Review process evidence and device usage before acknowledging.
- **Terminate process** is irreversible and may interrupt tasks; use only when confirming the PID belongs to a running allocation on that device and the business permits it, and retain event audit records.
- **Free resident VRAM** causes the next request to cold start (possibly 60–90 seconds); busy workers should not be released; if release is unconfirmed, refresh/view leases and events rather than repeatedly force-killing.
- **Policy thresholds/auto wake-up** change endpoint behavior and cold-start frequency; if misconfigured, restore the previous values or set `idleTtlSeconds=0` to disable, and restart related services as required by deployment.
- **break-glass** is limited to fault scenarios; excessive budget/duration amplifies overcommit risk; close early after use and review audits.
- **Orphan auto-ack/auto-supersede**: by default supersede is on and auto-ack is off; auto-ack only changes state and does not kill processes, and is not recommended when process exit cannot be confirmed; disable as needed and handle manually.
- **Unmanaged baseline** is only for iGPU/system reservations; setting it too large may mask real unmanaged usage; set to 0 to clear and inspect container processes.
- **Scheduler has no HA**: during failures new tasks may fail (fail-closed), and existing leases and static pre-authorization provide limited protection; after recovery check orphans and unmanaged entries to avoid duplicate usage.
- **Alert configuration**: configure webhook/wecom/email targets first and validate with a test rule; wrong notification targets or alerts on normal metrics produce noise—disable/delete rules promptly.

## Related Documents

- Resource Governance and Failure Domain Isolation (ADR-0017)
- Worker Model Residency and Idle Reclamation (ADR-0021)
- GPU Governor Lease Lifecycle
- GPU Interactive QoS Shared Kernel
- GPU Task Context Protocol
- GPU Governance Automation Record
- GPU Orphan Lease Automatic Closure
- GPU Lease and Queue UX P0
- GPU Alert Email P0+P1
- [Deployment Environment Variables Specification](../ref/deploy-env.md)
- [Troubleshooting](../ref/troubleshooting.md)
- [Nodes and Runtime](./03-nodes-and-runtime.md)
