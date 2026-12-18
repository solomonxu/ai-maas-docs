# Model Compression

[English](./09-model-compression.en.md) | [简体中文](./09-model-compression.md)

> Intended audience: Algorithm engineers, model engineers, tenant operators (storage governance requires a tenant admin or platform admin)
> Prerequisites: An available source Base Model or model Artifact is registered; for quantization/pruning, a ready calibration Dataset with `purpose=calibration` is prepared; at least one compatible compression runtime is online
> Verified version: Checked against the current repository code and APIs (2026-12)

## Overview

Model Compression converts an existing Base Model or model Artifact into a smaller, more deployment-friendly compressed Artifact. The entry points cover compression jobs, compression plans, plan templates, and the compression quality center. On success, a `quantized` Artifact with source `compression` is generated; it can be viewed and evaluated in "Model Artifacts" or deployed in "Inference Services".

The compression methods currently exposed in the console are:

| Method | UI Name | Target precision/form | Requires calibration Dataset | Description |
|---|---|---|---|---|
| `gptq` | GPTQ | W4A16 / INT4 | Yes | Recommended quantization method; uses the calibration set to estimate quantization error |
| `awq` | AWQ | W4A16 / INT4 | Yes | Uses the calibration set to estimate activation distribution and protect key channels |
| `gguf` | GGUF | Q4_K_M | No | Generates GGUF files used by llama.cpp / Ollama |
| `prune` | Pruning | SparseGPT 2:4 | Yes | Experimental capability; quality has not yet reached production commitment |

> The backend `CompressMethod` enum retains `distill` (distillation), but the current console creation entry, plan wizard, canvas steps, and real compression workers do not provide a usable distillation pipeline; real distillation is not yet implemented, so do not use `distill` in production jobs. This guide is based on the actually available `gptq`, `awq`, `gguf`, and `prune`.

"Compression jobs" are suitable for quick single-step execution; "Compression plans" are suitable for first orchestrating `TRANSFORM`, `EVALUATE`, `GATE`, and `REGISTER` into a chained flow in a template/wizard/canvas, then executing, retrying, and comparing it.


![Compression plans](../images/user-guide/en/compression-plans.png)

*Figure 1: Compression plans*

## Intended Audience and Prerequisites

- **Algorithm/model engineers**: Create compression jobs or plans, submit preflight, run, and view step logs and outputs.
- **Tenant admins/platform admins**: Manage plan template review and publication, import quality report snapshots, and perform storage governance cleanup.
- **Prerequisites**:
  1. The source Artifact/Base Model is in an available state; the creation dialog filters out LoRA adapter and GGUF artifacts, preferring a complete HF safetensors Artifact or an available Base Model.
  2. When using `gptq`, `awq`, or `prune`, a ready calibration Dataset must be selected; the Dataset purpose must be `calibration`, and its scan disposition must not be `block`/`quarantine`.
  3. An online worker is available for the corresponding compression backend: regular workers support `gptq`/`awq`/`prune`, while GGUF requires `model-compressor-gguf` to be enabled. If no compatible worker is available, preflight gives a warning and the job may remain `pending` until a node comes online and it is redispatched.
  4. If a plan includes `EVALUATE`, an existing evaluation task `evalTaskId` must be configured, or an evaluation golden set plus a running inference instance must be provided; if `REGISTER` promotes to `PROD`, the Artifact publication gate must also have been passed.

## Page Entry Points

Left navigation "Model Development → Model Compression"; the top of the page provides four tabs:

| Tab | Path | Purpose |
|---|---|---|
| Compression Jobs | `/compress` | Create quick compression jobs, filter jobs, view details, cancel jobs, compare plans |
| Compression Plans | `/compress/plans` | Manage draft/executed plans, archive, bulk-delete drafts, enter the plan wizard |
| Plan Templates | `/compress/templates` | View built-in/tenant templates, submit for review, review, archive, instantiate, compare versions and roll back |
| Quality Center | `/compress/quality` | View imported G0 blockers, golden-set evaluation, evidence, and Judge calibration snapshots |

Other related paths:

- Plan wizard: `/compress/plans/new`
- Free canvas: `/compress/plans/canvas`; edit an existing plan: `/compress/plans/:id/edit`
- Plan details: `/compress/plans/:id`; job details: `/compress/:id`
- Storage governance: `/settings/storage` (visible to admins)

## Steps

### 1. Prepare a Compression Calibration Set (as needed)

1. Register data in "Datasets → Register Dataset" or "Quick Import", and choose "Calibration" (`purpose=calibration`) as the data purpose.
2. UTF-8 JSONL is recommended, with each line containing at least a non-empty `text` field; `.json`, `.parquet`, and `.csv` are also supported, and the compressor supports automatic `.gz` decompression.
3. The recommended production calibration size is 512 entries, with 128–512 tokens per line; the calibration set must not overlap with the golden/evaluation set and must not contain keys, phone numbers, ID numbers, or customer data.
4. Wait for the Dataset status to become available (`available`/UI shows ready), and confirm the row count and file accessibility. For the complete reproducible flow, see Compression Calibration Set Preparation.

### 2. Create and Run a Quick Compression Job

1. Open `/compress` and click "Create Compression Job".
2. Fill in the **job name**: 3–64 characters of letters, digits, `_`, or `-`, e.g. `qwen2-gptq-calib512`.
3. In "Select Source", choose either a source Artifact or a Base Model (one of the two); the UI filters out `adapter` and `gguf` artifacts.
4. Select the compression method: `GPTQ`, `AWQ`, `GGUF`, or "Pruning".
5. When selecting `gptq`/`awq`/`prune`, you must select a "Calibration Dataset"; `gguf` does not require a calibration set.
6. Expand "Advanced Parameters" as needed:
   - Number of calibration samples: default `512`, range `1–4096`;
   - Max sequence length: default `512`, range `128–4096`;
   - Pruning sparsity ratio: default `0.5`, range `0–1`.
7. Observe the preflight summary at the bottom of the form; once preflight passes, click "Create and Run". The system first creates a compression plan using an idempotency key, then immediately starts the run and navigates to the plan details page.
8. If you want to continue orchestrating on an existing custom plan, click "Convert to Plan (Wizard)" to keep the current source, method, and parameters and enter the wizard; you can also click "Copy Plan" in the job list to create a new plan draft from an existing plan (only the definition is copied, not the run state, outputs, or results).

### 3. Create a Multi-step Plan in the Compression Plan Wizard

1. Go to `/compress/plans/new` and fill in the top steps: "Source and Template → Parameters → Confirm".
2. Select a built-in template:
   - `GPTQ Single Step`, `AWQ Single Step`, `GGUF Conversion`;
   - `Pruning + AWQ`;
   - `Pruning → AWQ / GGUF Branch` (the same pruning output branches into two edges);
   - `Pruning + AWQ + Evaluation Gate` (`EVALUATE → GATE → REGISTER`).
3. Select the source (Artifact or Base Model); all templates except pure GGUF require a calibration set.
4. Fill in parameters: plan name, number of calibration samples, max sequence length, max step attempts (`maxAttempts`, 1–5). Evaluation templates also require an existing `evalTaskId`, or an evaluation golden set + running inference instance, plus the Gate minimum `score` (default `0.8`) and evaluation timeout seconds (default `1800`).
5. You can choose "Create Draft" or "Create and Run"; for more complex topologies, click "Convert to Advanced DAG" to enter the free canvas.

### 4. Orchestrate a DAG with the Free Canvas

1. Open `/compress/plans/canvas`, select a plan template (blank canvas or a published template), and fill in the plan name and source/calibration set.
2. Add steps via buttons: `TRANSFORM`, `EVALUATE`, `GATE`, `REGISTER`; drag nodes, drag connections, or use the "Connect" button to establish dependencies.
3. Configure nodes in the right inspector:
   - `TRANSFORM`: `subtype` supports `gptq`/`awq`/`gguf`/`prune`; with multiple predecessors, `sourceStepKey` must be specified;
   - `EVALUATE`: fill in `evalTaskId` or "golden set + inference instance + scoring method/threshold", plus `evalTimeoutSeconds` and `maxAttempts`;
   - `GATE`: can bind a quality report, multi-metric threshold JSON, `requireGatePassed`, and required gate items `gate_items`;
   - `REGISTER`: configure the publication stage (default `STAGING`; `PROD` is subject to the publication gate) and Model Card fields.
4. Edge conditions support `always` (always), `on_success` (success), and `on_failure` (failure); failure branches execute after an upstream failure or cancellation.
5. Click "Validate" to run local validation and `/api/v1/compression-plans/preflight` preflight first; then click "Save", "Save and Run", or "Validate and Run".
6. The canvas persists its layout; it supports undo/redo, zoom, auto-layout, node copy, and leave protection; if a concurrent modification occurs on save, 409 is returned and you can reload the latest plan as prompted.

### 5. Run, Monitor, and View Step Logs

1. The plan details page `/compress/plans/:id` displays the step list, latest run, each step's status, progress, associated Job, outputs, metrics, and errors.
2. Plan statuses include `draft`, `validated`, `running`, `succeeded`, `failed`, `cancelled`; step execution statuses include `pending`, `queued`, `running`, `succeeded`, `failed`, `skipped`, `cancelled`.
3. While running, the page polls every 3 seconds; clicking "Logs" on a step first fetches a log snapshot, then appends updates in real time via SSE, supporting real-time step log viewing.
4. The action area offers actions by plan status: `draft`/`failed` can "Validate"; `draft`/`validated`/`failed`/`cancelled` can "Run"; non-`draft` and not running can "Copy as New Draft"; `succeeded` can "Save as Template"; only `draft` can "Edit"/"Delete"; while running can "Cancel Plan".
5. Quick job details `/compress/:id` can switch between the "Overview / Execution Plan" tabs to view method, target quantization, source, calibration set, progress (0–100), advanced parameters (`configJson`), error information, and the Artifact link on success; transitional states poll every 3 seconds. The backend job API does not provide deletion or a standalone logs endpoint.

### 6. Failure Retry, Cancellation, and Cleanup

1. **Job cancellation**: A job can be cancelled when it is `pending`/`queued`/`running`; both the job list and details page support single-job cancellation, and the list supports bulk cancellation. Finished jobs cannot be cancelled.
2. **Step retry**: When a plan step is `failed` or `cancelled`, click "Retry" in plan details to retry manually; when the step parameter `maxAttempts` is greater than 1, the executor automatically retries `TRANSFORM`/`EVALUATE` up to the limit. `EVALUATE` fails if it exceeds `evalTimeoutSeconds`.
3. **Copy/new plan**: After a job or plan fails, you can use "Copy Plan" or "Copy as New Draft" to modify the configuration and run again; the original run state and outputs are not copied.
4. **Draft deletion and archiving**: Only `draft` plans can be deleted (the list supports bulk-deleting drafts); archiving only affects visibility in the default list and is not equivalent to deleting jobs, artifacts, or storage objects. The plan list provides quick filters: "Default View / My Jobs / Failed Jobs / Recently Succeeded / Archived / All".
5. **Failed prefix and Artifact cleanup**: Admins can enter "Storage Governance" `/settings/storage` to view the storage overview, scan orphan directories under the compress prefix, and generate cleanup candidates (dry-run). Cleanup requests can be submitted for `failed_run_prefix` (only `failed`/`cancelled` jobs with no outputs) and `dev_artifact` (DEV artifacts with `source_type=compression`); requests first enter a 7-day buffer during which they can be cancelled, and after expiry references are checked again before physical deletion. Bulk/conditional cleanup skips blockers and compensates on mid-way failure; orphan prefixes are currently only counted and physical deletion is not available.

### 7. View and Import Quality Reports

The Quality Center `/compress/quality` is a read-only snapshot view, containing three tabs "Overview / Golden-Set Evaluation / Evidence and Gate" and a Judge calibration report drawer:

1. Select a gate profile (e.g. `D-029`) to view the required pass count, conditional pass/block counts, and Judge effective sample count.
2. "Overview" displays G0 blockers, Owner, status, conditions, and risk hints, and can open the "Judge Calibration Report" to view accuracy, FAIL recall, false-pass, McNemar required sample size, and threshold scan.
3. "Golden-Set Evaluation" displays golden-set metrics for each Artifact (n, baseline, candidate, diff, 95% CI, p01/p10, margin, conclusion), supports CSV export; historical reports not bound to a data asset are marked `legacyUnlinked`.
4. "Evidence and Gate" displays check item status, Owner, evidence summary, and import time, and supports export.
5. Quality reports are imported as snapshots by admins: `POST /api/v1/compress-quality/import` (platform admin or `TENANT_ADMIN`). You can use the script:

```bash
MAAS_TOKEN=<jwt> python3 deploy/scripts/import-compress-quality.py \
  --api http://localhost:18080 --profile D-029
```

For a long-running daemon, use `--internal --watch` to use the internal import token; the script reads the in-repo G0 tracker, public golden set, and Judge summary by default and imports idempotently. Job details provide a "Quality and Gate" entry when successful and an Artifact exists, navigating to the Quality Center with `artifactId`.

### 8. Plan Templates and Plan Comparison

1. After a plan succeeds (`succeeded`), click "Save as Template" in plan details, fill in the template name and code, and save it as a template draft; tenant admins can submit for review, platform admins can approve or reject (rejection returns it to `draft`), and after review approval it becomes `published`.
2. Template statuses include `draft`, `reviewing`, `published`, `archived`; template scope distinguishes `BUILTIN` and `TENANT`. Published templates can be "Instantiated" into a draft plan on the templates page; archived/draft templates cannot be instantiated in the UI.
3. "History" displays the version list; you can select the left/right versions to view definition differences, and tenant admins can roll back a historical version as a new draft version.
4. In the compression job list, select 2–5 compression jobs with an execution plan and click "Compare Plans"; only plans with the same source, same calibration set, and same quantization/evaluation dimensions can be directly compared. Results show duration, gate result, Artifact and size, metrics, and can be exported as PDF or CSV.

## Field and Parameter Reference

### Compression Job Fields

| Field | Description | Required | Default/Values |
|---|---|---|---|
| `name` | Job/plan name | Yes | 3–64 characters of letters, digits, `_`, `-` |
| `sourceArtifactId` / `sourceModelId` | Source Artifact or source Base Model | At least one | Choose one of the two |
| `method` | Compression method | Yes | `gptq`/`awq`/`gguf`/`prune` |
| `targetQuant` | Target quantization precision | API/backend supported | Quantization is fixed to `int4`; GGUF only `q4_k_m`; the API can still pass `int4`/`int8`/`fp16`, but the current quantization recipe is fixed to W4A16 |
| `calibrationDatasetId` | Calibration Dataset | Required for `gptq`/`awq`/`prune` | Status must be available and purpose must be `calibration` |
| `config.numCalibrationSamples` | Number of calibration samples | No | Default `512`, range `1–4096` |
| `config.maxSeqLength` | Max sequence length | No | Default `512`, range `128–4096` |
| `config.sparsityRatio` | Sparsity ratio (`prune`) | No | Default `0.5`, range `0–1` |
| `config.maskStructure` | Pruning mask structure (`prune`) | No | Fixed `2:4` |
| `config.quantType` | GGUF quantization type | No | Fixed `q4_k_m` |
| `config.maxAttempts` | Automatic step attempts | No | `1–5`, default `1` |
| `failFast` | API creation parameter: whether to fail immediately when there is no worker/dispatch fails | No | Default `false` |

### Compression Job Status and Response

| Status | Meaning | Available Actions |
|---|---|---|
| `pending` | Waiting to be scheduled/no compatible online worker | Cancel |
| `queued` | Assigned/queued to a compression worker | Cancel |
| `running` | Compression executing; `progress` is an integer 0–100 | Cancel |
| `succeeded` | Succeeded and registered a compressed Artifact; returns `outputArtifactId` | View Artifact, quality and gate |
| `failed` | Failed; `errorMessage` explains the reason | Copy plan and re-run |
| `cancelled` | Cancelled by user | Copy plan and re-run |

Main fields in job detail/list responses: `id`, `name`, `sourceModelId`, `sourceArtifactId`, `method`, `targetQuant`, `calibrationDatasetId`, `configJson`, `outputArtifactId`, `planId`, `status`, `progress`, `errorMessage`, `createdAt`. Responses do not include `finishedAt`/`resourceSpec`.

### Plan and Step Fields

| Field/Value | Description |
|---|---|
| `stepType` | `TRANSFORM` (compress/convert), `EVALUATE` (submit evaluation and wait for result), `GATE` (quality gate decision), `REGISTER` (register/promote Artifact) |
| `subtype` | The specific method of `TRANSFORM`: `gptq`/`awq`/`gguf`/`prune` |
| `params.maxAttempts` | Automatic step retry limit |
| `params.evalTaskId` / `evalSetId` + `inferenceInstanceId` | Two evaluation methods for `EVALUATE`; the former takes precedence |
| `params.evalTimeoutSeconds` | `EVALUATE` polling timeout, default `1800` seconds |
| `params.qualityReportId` / `thresholds` / `gateItems` / `requireGatePassed` | Quality report and threshold configuration available to `GATE` |
| `params.stage` | `REGISTER` publication stage, default `STAGING`; `PROD` must satisfy the Artifact publication gate |
| `condition` | Edge condition: `always`, `on_success`, `on_failure` |
| Canvas structural constraints | Must have exactly one entry step and it must be `TRANSFORM`; `EVALUATE`/`GATE` can have only one predecessor; `REGISTER` needs at least one predecessor; multi-predecessor `TRANSFORM`/`REGISTER` must specify a direct predecessor `sourceStepKey`; the DAG executes serially in topological order, with no parallel branches |

### Preflight Issue Codes

| `code` | Level | Meaning |
|---|---|---|
| `DEFINITION` | error | Definition structure is invalid (root node, cycle, conditional edges, ports, etc.) |
| `SOURCE_REQUIRED` | error | No source Artifact or Base Model specified |
| `SOURCE_UNAVAILABLE` | error | Source Artifact deleted/unavailable, or Base Model deprecated |
| `CALIBRATION_REQUIRED` | error | Contains an AWQ/GPTQ/prune step but no calibration set configured |
| `CALIBRATION_UNAVAILABLE` | error | Calibration set unavailable, purpose mismatch, or scan disposition is block/quarantine |
| `WORKER_UNAVAILABLE` | warning | No online compression worker for the corresponding method; the job may remain `pending` |

## Verify Result

1. Job details show `succeeded`, progress `100`, and an "Artifacts" section appears; click "View Artifact Details" to go to `/artifacts/{id}` and confirm the source is `compression` and type is `quantized`.
2. The new Artifact is visible in the "Model Artifacts" list and can be used for evaluation or inference deployment as needed.
3. In plan details all steps are `succeeded` (or produce the expected terminal state according to the `on_failure` branch); the `outputs.stage` of the `REGISTER` step is the expected `STAGING`/`PROD`, and the `GATE` step did not fail due to a gate failure.
4. Step logs can be viewed normally; failed steps show a clear error message, and retry produces a new `attempt` and continues execution.
5. In the corresponding profile in the Quality Center, the imported G0/golden-set/evidence/Judge snapshots are visible, and using "Refresh" confirms the data import time is updated.

## FAQ

- **"Calibration Dataset required" on creation or preflight `CALIBRATION_REQUIRED`**: `gptq`/`awq`/`prune` must select a Dataset whose status is available and `purpose=calibration`; `gguf` does not require a calibration set.
- **Preflight shows `WORKER_UNAVAILABLE` or the job stays `pending`**: There is currently no compatible online compression worker. Confirm the node is online and the reported `backends` include the corresponding method; GGUF requires `model-compressor-gguf` to be enabled.
- **Selecting `int8`/`fp16` but the result is still W4A16**: The current real GPTQ/AWQ recipe is fixed to W4A16, and the creation dialog also shows the fixed quantization form by method; bit-width expansion requires changing the recipe.
- **Cannot find "Retry" after a job fails**: The compression job API itself has no retry; open the related plan details to retry the failed step, or copy the plan and run again. If a plan step cannot be retried due to its state, you can copy it as a new draft.
- **Job details have no delete button/logs tab**: This matches the current design; jobs only support cancellation, and step logs are viewed in plan details. Data cleanup must be submitted by admins in Storage Governance and goes through the 7-day buffer.
- **Plan cannot be edited or deleted**: Only `draft` plans can be edited or deleted; executed plans can be copied as a new draft or archived. A canvas save encountering a concurrent modification prompts a reload (409).
- **Canvas validation reports a cycle/incompatible port/entry step not TRANSFORM**: Fix according to the validation list; `TRANSFORM` outputs `checkpoint`, `EVALUATE` outputs `eval_report`, `GATE` outputs `gate_report`/`artifact_ref`, and connections with incompatible port types are rejected.
- **Quality Center is empty or does not show the latest report**: The Quality Center only displays read-only snapshots imported by admins; check whether the profile is correct, whether the import script succeeded, and whether `/api/v1/compress-quality/import` was used.
- **Artifacts remain visible/are not deleted immediately after submitting cleanup in Storage Governance**: Cleanup requests enter a 7-day buffer during which they can be cancelled; on expiry, references are checked again, and if referenced the item is restored or marked blocked.

## Related Documents

- Compression Output Protocol and Invariants
- Compression API Error Codes and Idempotency
- Compression Calibration Set Preparation and Use
- [Model Artifacts](./06-model-artifacts.md)
- [Model Evaluation](./08-evaluation.md)
- Model Compression Phase 0 Execution Plan
- Compression 1b Closeout Record
- Storage Governance Plan (P1/P2/P3 Records)
- [Platform Troubleshooting](../ref/troubleshooting.md)
