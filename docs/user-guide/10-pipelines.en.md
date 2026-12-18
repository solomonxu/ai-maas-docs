# Pipelines

[English](./10-pipelines.en.md) | [简体中文](./10-pipelines.md)

> Intended audience: Algorithm engineers, model engineers, tenant operators; approval and cost rule configuration requires the corresponding administrative permissions
> Prerequisites: Corresponding resources such as Base Models, Datasets, Artifacts, or evaluation golden sets are prepared; training/inference runtimes are online; `MAAS_PIPELINE_EXECUTOR_ENABLED=true` (enabled by default)
> Verified version: Checked against the current repository code and APIs (2026-12)

## Overview

Pipelines connect "Base Model / Dataset / Model Artifact → Training → Artifact → Inference Service → Model Evaluation" into a controlled path. It is not an arbitrary DAG; instead, it generates a fixed stage sequence by fixed path type and reuses or creates corresponding domain resources at each stage.

Pipelines cover the following closed loops:

- Unified preflight and run-bound preflight, surfacing resource, license, training compatibility, runtime, and image issues early;
- Create draft → preflight snapshot → start (enqueue) → stage execution → success/failure/cancellation;
- Retry failures from the failed stage (default max 3 times) or copy the configuration to "Re-run";
- Stage resources, GPU ownership, real-time logs (SSE), log search, and archive restoration;
- Pipeline templates (definition save/reuse/version/visibility) and scheduled/Webhook triggers;
- Cost center, monthly budget, historical cost estimation, and optional approval rules.


![Pipeline runs](../images/user-guide/en/pipeline-runs.png)

*Figure 1: Pipeline runs*

## Intended Audience and Prerequisites

- **Business/algorithm users**: Create pipelines, view preflight and run details, cancel, retry, re-run, and view logs and resources.
- **Admins**: Configure cost centers, approval rules, template sharing, and run approvals.
- **Prerequisites**:
  1. Prepare resources by path: training paths need an available Base Model and Dataset; deployment paths need an available Base Model or registered Artifact; evaluation paths also need an evaluation golden set.
  2. Corresponding runtime components are online (training stages need a training runtime such as `model-trainer`, inference stages need an inference runtime), and image/engine capabilities are available.
  3. Dataset scan status must not be `blocked`; the training Dataset `taskType` must match the training method (LoRA/QLoRA/SFT require an SFT Dataset), and the modality must be text.
  4. The pipeline executor is enabled: `MAAS_PIPELINE_EXECUTOR_ENABLED=true` (compose defaults to `true`). Approval rules are disabled by default and automatic rules are only enabled when `MAAS_PIPELINE_APPROVAL_ENABLED=true`.

## Page Entry Points

Left navigation "Model Development → Pipelines"; the home path `/pipeline` provides path cards, recent runs, and new/auto-trigger entries. The full set of pages is as follows:

| Page | Path | Purpose |
|---|---|---|
| Pipelines Home | `/pipeline` | Select a path, view recent runs, enter new/triggers |
| New Pipeline | `/pipeline/new` | Select target, resources, and pipeline definition, then create preflight and start |
| Run Records | `/pipeline/runs` | Filter by name/status/path/date/creator, configure columns, paginate |
| Run Details | `/pipeline/runs/:runId` | Approval, start, cancel, retry, stages, resources, logs |
| Unified Preflight | `/pipeline/preflight` | Manually enter IDs for unified preflight; view lineage, baseline, run records |
| Auto Triggers | `/pipeline/triggers` | Create/delete Cron and Webhook triggers and view Webhook addresses |
| Cost Centers and Budgets | `/pipeline/cost-centers` | Department/project tree, monthly budgets, approval rules |

## Steps

### 1. Run Unified Preflight (Optional but Recommended)

1. Open `/pipeline/preflight`.
2. Enter `baseModelId`, `datasetId`, `artifactId` (optional), and `nodeId` (optional), select the inference engine `vllm`, `ollama`, or `llama-cpp`, and click "Start Preflight".
3. The page calls `POST /api/v1/pipeline/preflight` and displays the `PASS`/`WARN`/`BLOCK` conclusion with item-by-item check explanations.
4. The page can also display full-chain lineage (Base Model → Dataset → Training → Artifact → Inference → Evaluation), associated evaluation tasks, recent runs, archive records, and the most recent successful run baseline (TTFT p95, throughput, average cost).
5. Conclusion meanings: `BLOCK` must be fixed first; `WARN` only indicates risk and does not block; `PASS` can proceed.

### 2. Create and Start a Pipeline

1. Open `/pipeline/new` (or enter from a home path card; the URL preselects the path via `path`). The page automatically saves a draft locally (`maas.pipeline.newDraft`) and prompts for confirmation before leaving.
2. **Select target (path type)**: Choose one of the 5 paths above; the page automatically determines which resources are needed based on the path.
3. **Select resources**: Search by name or ID; select Base Model, Dataset, Model Artifact, and evaluation golden set. Optionally fill in the cost-attribution department/project (cost center code or ID), queue priority (`0–100`, default `0`), and check whether "requires admin approval before start".
4. **Pipeline definition**:
   - Select the training template `LoRA`, `QLoRA`, `Full`, or `DPO` (written to `templateKey` and training configuration);
   - You can save the current configuration as a template: fill in a name and select visibility `PRIVATE`, `TENANT` (tenant-shared), or `GLOBAL` (platform-shared, manageable only by platform admins);
   - You can apply an existing template, update the selected template, or delete a template;
   - Triggers reference the complete pipeline definition saved here, not a temporary form.
5. Observe the "This Run" summary on the right and the automatic preflight preview (`POST /api/v1/pipeline/preflight`, without creating a run).
6. Click "Create and Preflight": creates a draft run and executes run-bound preflight (`POST /api/v1/pipeline/runs/{runId}/preflight`). Preflight returns a snapshot `snapshotId`, planned nodes, planned images, and check items.
7. If preflight has any `BLOCK`, the start button is disabled; if the run is in `PENDING` approval status, it prompts that approval is required before starting. Clicking "Start Run" calls `/start`, and on success navigates to run details.

### 3. Handle Preflight and Approval

1. **Run-bound preflight check items** include:
   - Base Model exists and is `available`; commercial/missing license gives `WARN`;
   - Dataset exists and is `available`; `scanStatus=blocked` is `BLOCK`, unknown scan is `WARN`;
   - Artifact status is `registered`/`available`, and its `baseModelId` matches the selected Base Model;
   - Whether online nodes exist for the training runtime and inference runtime;
   - Training compatibility: the current image does not support Qwen3 (switch to Qwen2.5 or upgrade transformers ≥ 4.51), LoRA/QLoRA/SFT require `taskType=sft`, non-text modality, image and node architecture mismatch (Jetson/arm64/AMD hint or block);
   - Engine capability: the selected engine must be enabled; LoRA `adapter` artifacts only support `vLLM`;
   - Planned node is online; disk space under 5GiB gives `WARN`; inability to select a node or resolve the training image is `BLOCK`;
   - Evaluation path without a selected golden set is `BLOCK`.
2. The start API verifies the preflight snapshot has not changed; if you re-run preflight, you must start with the new `preflightSnapshotId`.
3. If approval is requested or an approval rule matches, the run `approvalStatus` is `PENDING`. Authorized users click "Approve" or "Reject" in run details and can add a note; the same approver cannot approve twice at the same approval level; multi-level rules must satisfy the count requirement level by level. After rejection the run cannot be started.

### 4. Monitor Runs, Stages, and Resources

1. In `/pipeline/runs`, filter by keyword, status (`QUEUED`/`RUNNING`/`SUCCEEDED`/`FAILED`/`CANCELLED`), path type, creation date, and creator; column settings and pagination are supported.
2. Open `/pipeline/runs/:runId`:
   - The top shows run status, current stage, current node, approval status/level, and created/started/finished times;
   - The stage bar shows each stage's `stageName`, status, duration, whether reused (`reused`), attempt count `attempt`, and execution node in order;
   - The evaluation summary card shows the associated evaluation task and results;
   - "Live Resources" shows the GPU ownership, actual VRAM usage, and device list for this run (if there is no ownership, it explains it may have been released or not yet scheduled);
   - "Logs" appends in real time via SSE (`GET /api/v1/pipeline/runs/{runId}/logs/stream`) by default; you can search logs (`/logs/search`, pausing the live stream) and return to the live stream, or "Restore Archive" (`/logs/restore`) to restore archived logs.
3. Page action buttons appear by status:
   - `PENDING` approval: Approve / Reject;
   - Preflighted and not blocked by approval: Start;
   - Non-terminal: Cancel (for a running run this requests cancellation, handled by the cancellation scheduler);
   - `FAILED`: Retry (shows remaining attempts);
   - "Re-run" can be used based on permissions to copy the configuration, create a new run, and automatically preflight.

### 5. Cancel, Retry, and Re-run

1. **Cancel**: Click Cancel on a non-terminal run. Stages not yet run/queued are set to `CANCELLED`, and the run enters `CANCELLED`; for a running run, a cancellation request is submitted and the executor subsequently cancels and finishes it.
2. **Retry**: Only `FAILED` runs can be retried; starting from the first failed stage, that stage and subsequent failed stages with sequence numbers greater than or equal to it are reset, while originally successful stages are not re-executed; each retry increments `retryCount`, with a default limit `maxRetry=3`; when attempts are exhausted the UI prompts "Retry attempts exhausted, please use Re-run".
3. **Re-run**: Calls `POST /api/v1/pipeline/runs/{runId}/rerun`, copies the original run configuration to create a new run and automatically preflights; it is not limited by the original run's retry count, the new run name appends `-rerun`, and the original record is unaffected.

### 6. Configure Pipeline Templates and Auto Triggers

1. Pipeline definitions saved in `/pipeline/new` appear in the selectable list on the "Auto Triggers" page. Only definitions with complete resources (all fields required by the path are present) can be used to create triggers; incomplete definitions list the missing fields and provide a "Go Complete" link.
2. Go to `/pipeline/triggers`:
   - Select a complete pipeline definition and fill in the trigger name;
   - Select type `WEBHOOK` or `CRON`;
   - `CRON` uses a Spring 6-field expression: `second minute hour day month weekday`, e.g. `0 0 2 * * *`;
   - After creation, the list displays type, next/last trigger time, and the full Webhook address (`POST /api/v1/pipeline/triggers/webhook/{token}`, no login token required).
3. A trigger only saves a pipeline reference and a configuration snapshot at creation. When triggered, the system creates a run, executes run-bound preflight, and automatically starts when preflight is not `BLOCK`; if the run is `PENDING` due to approval, starting is rejected and an error is returned. After deleting a trigger, it is no longer scheduled/accepted for that token.

### 7. Configure Cost Centers, Budgets, and Approval Rules

1. Open `/pipeline/cost-centers`.
2. In the cost center area, create a department (`DEPARTMENT`) or project (`PROJECT`): fill in type, code (e.g. `dept-ml` / `project-alpha`), name, and parent (projects can be under a department). The project cost center ID can be entered as the cost-attribution project when creating a pipeline.
3. Select the budget month, view "Actual/Budget/Remaining" for each center, fill in the monthly budget (yuan) for each cost center, and save.
4. When `MAAS_PIPELINE_APPROVAL_ENABLED=true`, the page shows the automatic approval rule area: you can create rules by filling in the name, applicable path (all allowed), minimum estimated cost `minEstimatedCny`, number of approvers `requiredApprovals`, level JSON (default `[{"role":"TENANT_ADMIN","count":1}]`), and enabling it; rules match the run at creation time by path and estimated cost, and matching runs are set to pending approval. The page allows viewing the rule list and deleting rules.
5. Cost and estimation are optional: on run creation, estimated cost and duration are generated based on the most recent successful run history; billed cost can be generated after the run finishes. Unit prices default to 0 via deployment environment variables (`MAAS_PIPELINE_GPU_HOURLY_CNY`, `MAAS_PIPELINE_TOKEN_PER_1K_CNY`, `MAAS_PIPELINE_STORAGE_GB_MONTH_CNY`, etc.); when unconfigured, the status pipeline is unaffected.

## Field and Parameter Reference

### Path Types and Stages

| `pathType` | Page Name | Stage Order | Core Resources Required |
|---|---|---|---|
| `TRAIN_DEPLOY` | Train and Deploy | `BASE_MODEL` → `DATASET` → `TRAINING` → `ARTIFACT` → `INFERENCE` | Base Model, Dataset |
| `TRAIN_ONLY` | Train Only, Produce Artifact | `BASE_MODEL` → `DATASET` → `TRAINING` → `ARTIFACT` | Base Model, Dataset |
| `DEPLOY_ARTIFACT` | Deploy Existing Artifact | `ARTIFACT` → `INFERENCE` | Model Artifact |
| `DEPLOY_BASE` | Deploy Base Model Directly | `BASE_MODEL` → `INFERENCE` | Base Model |
| `EVAL_ARTIFACT` | Evaluate Artifact | `ARTIFACT` → `INFERENCE` → `EVALUATION` | Model Artifact, evaluation golden set |

### Run and Stage Statuses

| Object | Status Values | Description |
|---|---|---|
| Run `status` | `DRAFT`, `PREFLIGHTED`, `QUEUED`, `RUNNING`, `SUCCEEDED`, `FAILED`, `CANCELLED` | The last three are terminal; creation starts as `DRAFT`, preflight moves it to preflighted, start enqueues it |
| Stage `status` | `PENDING`, `RUNNING`, `SUCCEEDED`, `FAILED`, `SKIPPED`, `CANCELLED` | Reused stages are not re-executed and are marked `reused` |
| Preflight `status` | `PASS`, `WARN`, `BLOCK` | `BLOCK` forbids starting; `WARN` only hints and requires no extra confirmation |
| Approval `approvalStatus` | `NOT_REQUIRED`, `PENDING`, `APPROVED`, `REJECTED` | `PENDING`/`REJECTED` forbid starting |

### New/Run Fields

| Field | Description | Required | Default |
|---|---|---|---|
| `pathType` | Path type | Yes | None (UI defaults to `TRAIN_DEPLOY`) |
| `name` | Run name | No | Auto-generated as `pipeline-<pathType>-...` when omitted |
| `templateKey` | Training template key | No | UI defaults to `lora`; `qlora`/`full`/`dpo` optional |
| `baseModelId` / `datasetId` / `artifactId` / `evalSetId` | Referenced run resources | Required by path | None |
| `priority` | Queue priority | No | `0`, limited to `0–100` |
| `departmentId` / `projectId` | Cost-attribution department/project | No | Empty |
| `requiresApproval` | Whether admin approval is required before start | No | `false` |
| `engine` | Inference engine | No | UI defaults to `vllm`; preflight page can select `ollama`/`llama-cpp` |
| `training` | Training configuration (method, hyperparameters, image overrides, node, etc.) | No | UI generates a base configuration from the template |
| `deploy` | Deployment configuration | No | UI defaults to `{ "gpuCount": 1 }` |
| `evaluation` | Evaluation configuration | No | Empty |

Run responses also include: `runId`, `preflightStatus`, `preflightSnapshotId`, `currentStage`, `approvalLevel`/`approvalTotalLevels`, `retryCount`/`maxRetry`, `canRetry`/`retryRemaining`, `canRerun`, `errorCode`/`errorMessage`, `stages`, `resources`, `costEstimateJson`/`costActualJson`.

### Template, Trigger, and Cost Fields

| Field/Object | Description |
|---|---|
| Template `visibility` | `PRIVATE` only creator; `TENANT` same tenant; `GLOBAL` read-only visible to all tenants (managed by platform admins) |
| Template `version` | Template updates automatically increment the version; the platform supports rollback/version management |
| Trigger `triggerType` | `CRON` or `WEBHOOK`; `webhookToken` is an unguessable token |
| Trigger `pipelineId` | Associated saved complete pipeline definition |
| Trigger `nextRunAt` / `lastRunAt` | Next/last trigger time |
| Cost center `type` | `DEPARTMENT` or `PROJECT`; `code`, `name`, `parentId` |
| Budget `periodMonth` / `amountCny` | Monthly budget (`yyyy-MM`, unit yuan) |
| Approval rule | `name`, `pathType`, `minEstimatedCny`, `requiredApprovals`, `levelsJson`, `enabled` |

### Key Environment Variables

| Variable | Default | Description |
|---|---|---|
| `MAAS_PIPELINE_EXECUTOR_ENABLED` | `true` | Whether the pipeline executor is enabled |
| `MAAS_PIPELINE_EXECUTOR_MAX_CONCURRENT` | `1` | Concurrent runs per replica |
| `MAAS_PIPELINE_APPROVAL_ENABLED` | `false` | Whether automatic approval rules are enabled |
| `MAAS_PIPELINE_LEASE_SECONDS` / `MAAS_PIPELINE_HEARTBEAT_SECONDS` | `60` / `20` | Executor database lease and heartbeat |
| `MAAS_PIPELINE_POLL_INTERVAL_MS` | `5000` | Executor polling interval |
| `MAAS_PIPELINE_GPU_HOURLY_CNY` and other cost unit prices | `0` | Cost billing unit prices |

## Verify Result

1. Run details show `status=SUCCEEDED`, and all stages on the stage bar are `SUCCEEDED` or in the expected reused/skipped state.
2. Verify resource write-back by path: training completion produces and registers an Artifact; deployment paths produce an inference endpoint; evaluation paths produce an evaluation task visible in the evaluation summary. You can click resource links in details to navigate to the corresponding pages.
3. In run details "Live Resources", the corresponding GPU ledger/actual usage is visible (if released or not yet scheduled, an explicit hint is shown); logs can append in real time, be searched, and be restored after archiving.
4. Failure path: the stage shows `FAILED` with `errorCode`/`errorMessage`; clicking retry increments `retryCount` and re-executes failed stages; when attempts are exhausted, use "Re-run" to generate a new `runId`.
5. After a trigger fires, the new run appears in the run list; the cost centers/budgets page shows actual and budget for the corresponding month; when approval is enabled, run details show approval status and levels.

## FAQ

- **Preflight blocked by `BLOCK`**: Fix resources based on the check items; common ones include Base Model/Artifact/Dataset missing or unavailable, Artifact/Base Model mismatch, no online training/inference runtime, engine not enabled, LoRA Artifact with a non-vLLM engine, LoRA/QLoRA with a non-SFT Dataset, Qwen3 Base Model incompatible with the current training image, no available training node/unable to resolve image.
- **Run stays at `QUEUED`**: Confirm `MAAS_PIPELINE_EXECUTOR_ENABLED=true`, executor replicas are alive, database lease fields are normal (`lease_until`/`available_at`), and check whether the runtime required by the run is still online.
- **Approval stuck or cannot start**: When `approvalStatus=PENDING`, an authorized user must approve; if rejected as `REJECTED`, you need to create/re-run again. Automatic approval rules only match and take effect when `MAAS_PIPELINE_APPROVAL_ENABLED=true`.
- **Retry button disabled**: Only `FAILED` can be retried, max 3 times by default; when exhausted use "Re-run", or first troubleshoot non-transient issues such as image/model compatibility (repeated retries usually do not help).
- **Does preflight `WARN` require extra confirmation**: Currently `WARN` only hints at risk and requires no extra confirmation; only `BLOCK` forbids starting.
- **Historical logs not found**: Hot logs are archived after the retention days; click "Restore Archive" in run details, or call `POST /api/v1/pipeline/runs/{runId}/logs/restore`. You can also search via `/logs/search`.
- **Trigger create button disabled/reports missing fields**: Triggers can only reference pipeline definitions with complete resources; complete the resources in `/pipeline/new` or by clicking "Go Complete", save the template, and then create the trigger.
- **Custom cost is 0**: Deployment unit prices default to 0; billed cost is only generated after configuring `MAAS_PIPELINE_GPU_HOURLY_CNY` and other unit prices according to the deployment environment.

## Related Documents

- [AI Pipeline Unified Preflight](../ref/pipeline-preflight.md)
- AI Pipeline Minimal Closed-Loop Runbook
- [Pipeline Operations Runbook](../ref/pipeline-operations-runbook.md)
- Pipeline Architecture Decision (ADR-0027)
- P0-A Pipeline Platform Foundation
- P0-D Pipeline Production Closeout
- P2 Pipeline Approval
- [Model Training](./05-training.md)
- [Inference and OpenAI Access](./07-inference-and-openai.md)
- [Platform Troubleshooting](../ref/troubleshooting.md)
