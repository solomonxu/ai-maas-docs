# Evaluation

[English](./08-evaluation.en.md) | [简体中文](./08-evaluation.md)

> Intended audience: Algorithm engineers, model quality evaluators, and model publication governance personnel
> Prerequisites: A model Artifact to evaluate; a running inference instance (for automatic generation calls); a registered usable golden eval set (JSONL with fields `input`/`expected`)
> Verified version: Current OpenMaas mainline version (refer to what the console actually displays)

## Overview

Model evaluation uses a golden eval set to automatically evaluate model Artifacts: the evaluation service asynchronously calls the specified inference instance's OpenAI-compatible interface to generate replies, calculates the hit rate and pass status according to the configured scoring method and gate threshold, and writes results to the job details; upon success, the evaluation summary is written back to the corresponding artifact (`evalSummaryJson`, containing `score`, `gatePassed`, `evalSetId`, `metrics`), serving as the release gate basis for promotion to `PROD`.

Current version:

- The evaluation type is fixed to automatic evaluation (`auto`); manual/A-B/regression types are future capabilities;
- Supported scoring methods are `exact`, `contains`, `choice`;
- Evaluation job statuses are `pending` / `running` / `succeeded` / `failed` / `cancelled`, with no cancel entry currently;
- The backend does not store sample-level scoring details; the details page only shows summary metrics and gate results.


![Model evaluation tasks](../images/user-guide/en/model-evaluation.png)

*Figure 1: Model evaluation tasks*

## Entry Points

- Sidebar "Model Evaluation": `/eval` (contains two tabs, "Evaluation Jobs" and "Golden Eval Sets", supporting the URL parameter `tab=tasks|sets`);
- Evaluation job details: `/eval/{id}` (enter from the job name or "Details");
- "Quick Evaluation" on the artifact details page: clicking "Quick Evaluation" in [Model Artifacts](./06-model-artifacts.en.md) locks the current artifact and opens the Create Evaluation Job dialog; entering from `/eval?artifactId={id}` also automatically opens the creation dialog with the artifact prefilled.

## Steps

### 1. Register a golden eval set

1. Switch to the "Golden Eval Sets" tab on `/eval` and click "Register Golden Eval Set".
2. Fill in code (required), name (required), task type (optional `sft`/`dpo`/`qa`), version (default 1), sample count (optional), and `sha256` checksum (optional).
3. Fill in the evaluation data source (choose one; prefer platform dataset):
   - **Platform dataset ID**: must be a dataset imported via the platform Dataset feature with status `available`; datasets whose scan disposition is `block`/`quarantine` cannot be used as evaluation sets; the system automatically takes the dataset's storage address, and falls back to the dataset checksum when the checksum is empty.
   - **S3 address of JSONL**: when not bound to a platform dataset, fill in `s3://...`, supporting direct pointing to a JSONL file or a dataset version prefix ending with `/` (reads the entry/file list in `manifest.json` and verifies checksum and row count).
4. Click "Register". If the same `code` + `version` already exists, a conflict error is returned; a new golden eval set defaults to status `active`. The list supports name/code keyword search, showing code, name, task type, version, sample count, platform dataset, storage address, status, and creation time.
5. Golden eval set content format: each record is one line of JSON containing at least `input` (user input sent to the model) and `expected` (expected answer), for example:

```json
{"input":"问题：...","expected":"答案"}
```

> The golden eval set is used for model quality and gate evaluation, which is different from the compression calibration set (see Compression Calibration Set Preparation); external data must first be imported via platform Datasets before binding.

### 2. Create an evaluation job

Click "Create Evaluation Job" on the "Evaluation Jobs" tab, or click "Quick Evaluation" on the artifact details page:

1. **Basic Info**: Fill in the job name (required, max 128 characters); after selecting an artifact, if the name is empty, a default name is generated as `eval-{artifact name}-{yyyyMMdd}`.
2. **Evaluation Target**:
   - **Model Artifact**: required; select from the artifact list (locked to the current artifact in quick evaluation).
   - **Inference instance**: required; only lists inference instances in status `running`, and when the instance has an artifact bound, it must match the selected artifact; dropdown items show the instance name and the Worker it resides on ("Unassigned" when unassigned). The page warns that evaluation occupies the selected Worker and may affect other inference tasks on that Worker during the period, and lists links to stopped inference instances with the same artifact so they can be started first.
   - **Golden eval set**: required; only lists usable golden eval sets that are not `archived`, showing name, sample count, and task type; if the list is empty, you can jump to the "Golden Eval Sets" page to register.
3. **Advanced Parameters (optional)**:
   - Evaluation type: currently fixed displayed as "Automatic evaluation" (`auto`), cannot be switched;
   - Scoring method (default `exact`):
     - `exact`: exactly matches `expected` after normalization (trimming leading/trailing whitespace, lowercasing);
     - `contains`: model output (lowercased) contains `expected` (after normalization);
     - `choice`: takes the first `A`/`B`/`C`/`D` option letter in the model output (ignoring leading whitespace, parentheses, quotes, Markdown symbols, etc.) and compares with `expected`;
   - Gate threshold (default `0.8`, range 0–1): `gatePassed=true` when the final score ≥ threshold.
4. Click "Create" to submit; the job is immediately created in `pending` status and starts executing asynchronously; after creation from the normal entry, the dialog closes and the list refreshes, while quick evaluation automatically jumps to the job details `/eval/{id}` after creation.

### 3. View evaluation progress and results

The evaluation job list supports name keyword search, status filtering (`pending`/`running`/`succeeded`/`failed`/`cancelled`), and pagination; the list shows job name, evaluation type, artifact, inference instance, golden eval set, score (percentage), gate (passed/failed), status, and creation time. Auto refresh accelerates when there are in-progress jobs.

Enter the evaluation details `/eval/{id}`:

- **Job info**: evaluation type, artifact (resolved display name), inference instance, golden eval set, scoring method, creation time, completion time, elapsed time;
- **Evaluation results**:
  - When `pending`/`running` and there are no results yet, shows "Evaluation in progress; results will be shown when finished";
  - During execution, partial results are written back according to progress, and the page shows "Partial results: evaluated hits/total";
  - After completion, shows total score (percentage, two decimal places), hit count (`hits/total`), scoring method, gate threshold (percentage), and gate result (passed/failed/not set);
  - The page notes that the backend does not provide sample-level scoring details;
- **Error message**: only shown in `failed` status with an error summary.

Evaluation execution details:

- The evaluation service calls the inference instance's internal endpoint address `{endpointUrl}/chat/completions` sample by sample according to the golden eval set (request `model` is fixed to `local`, `messages` contains only the current sample's `input`); a single request failure is retried; the default single-request timeout is controlled by deployment configuration `maas.eval.inference-timeout-seconds` (default 60 seconds);
- Single-sample hit definition is per the scoring method; total score `score = hits / total`, kept to 4 decimal places for display and gate judgment;
- If all samples' inference requests fail, the job is set to `failed` and records the last error; partial failures do not fail the job but include the error count in the summary metrics;
- After the job succeeds, the evaluation summary is written back to the artifact on a best-effort basis: `{"score":..., "gatePassed":..., "evalSetId":..., "metrics":"..."}`, used by the artifact release gate and governance panel.

### 4. Use evaluation results as release gate

After the evaluation succeeds and writes back, open the corresponding [Model Artifacts](./06-model-artifacts.en.md) details page:

- "Evaluation summary" shows fields such as `score` and `gatePassed`;
- Only artifacts whose evaluation summary contains a numeric `score` and `gatePassed=true`, and whose Model Card is complete, are allowed to be promoted to `PROD`;
- If evaluation failed or is missing, the governance panel shows a missing blocker, and you can click "Quick Evaluation" to recreate an evaluation job.

## Field Reference

### Golden eval set

| Field | Description | Required | Default |
|---|---|---|---|
| `code` | Golden eval set code, unique together with `version` | Yes | None |
| `name` | Golden eval set name | Yes | None |
| `taskType` | Task type, optional `sft`/`dpo`/`qa` | No | None |
| `version` | Version number, unique under the same code | No | `1` |
| `rowCount` | Sample count (for display) | No | Empty |
| `datasetId` | Platform dataset ID; the dataset must be available and not blocked/quarantined by scan | Choose one | Empty |
| `storageUri` | S3 address or version prefix of JSONL; required when `datasetId` is not filled | Choose one | Empty |
| `checksum` | `sha256` checksum; takes the dataset checksum when bound to a dataset and not filled | No | Empty |
| `status` | `active`/`archived` | Maintained by system | `active` |

### Evaluation job

| Field | Description | Required | Default |
|---|---|---|---|
| `name` | Job name, max 128 characters | Yes | Auto-generated suggested name |
| `artifactId` | ID of the model Artifact to evaluate | Yes | None |
| `inferenceInstanceId` | Online inference instance ID (must be running and match the artifact) | Yes | None |
| `evalSetId` | Golden eval set ID (not archived) | Yes | None |
| `evalType` | Evaluation type, currently fixed `auto` | No | `auto` |
| `method` | Scoring method: `exact`/`contains`/`choice` | No | `exact` |
| `threshold` | Gate threshold (0–1); `gatePassed=true` when `score >= threshold` | No | `0.8` |
| `score` | Hit rate `hits/total` (0–1, 4 decimal places) | Generated by result | Empty |
| `gatePassed` | Whether the gate is passed | Generated by result | Empty |
| `metricsResultJson` | Result metrics JSON: `total`, `hits`, `errors`, `method`, `threshold` | Generated by result | Empty |

## Verify Result

1. After creation, the evaluation job appears in the list, status moving from `pending` to `running`; the details page shows partial progress while running and status is `succeeded` when finished.
2. The details page shows total score, hit count, scoring method, gate threshold, and gate result; score calculation matches `hits / total`, and gate result matches `score >= threshold`.
3. Open the corresponding artifact details; the evaluation summary now shows the score and `gatePassed`, and the operation records have a new `EVAL_SUMMARY_UPDATE`; when passed, the governance panel no longer reports missing evaluation, and the artifact can be promoted to `PROD`.
4. If the inference instance is unavailable or the golden eval set cannot be read, the evaluation job status is `failed`, and the error message on the details page shows the failure reason.

## FAQ

- **No inference instances in the dropdown**: Only instances in `running` status are listed; if an endpoint with an artifact is used, the endpoint artifact must also match the selected artifact. Start/create a matching inference instance first.
- **Golden eval set list is empty or registration fails**: Confirm code and name are filled in, and at least one of `datasetId` and `storageUri` is filled; when binding a platform dataset, the dataset status must be `available` and not dispositioned `block`/`quarantine` by scan; duplicate `code` + `version` reports a conflict.
- **Evaluation fails with all inference requests failed**: Check whether the inference instance is still running, whether the endpoint address is reachable, whether the Worker is occupied by other tasks, the model context length, and request timeout; view inference endpoint logs if necessary.
- **Evaluation score is 0 or the gate is not passed**: Check whether the model's actual output matches `expected` under the selected scoring method (`exact` requires exact match after normalization; `choice` recognizes only the first A/B/C/D); you can also adjust the threshold or use a more suitable golden eval set, but the release gate still requires final `gatePassed=true`.
- **Evaluation in progress cannot be cancelled**: The current version does not provide an API or button to cancel evaluation jobs; wait for the job to finish or have operations handle it.
- **No per-sample results on the details page**: The backend does not store sample-level scoring details, only summary results; to locate issues, sample and verify through the inference chat page.
- **Evaluation passed but still cannot be promoted to `PROD`**: The release gate checks both the evaluation summary and the Model Card; complete the Model Card according to the artifact details governance panel prompts.

## Related Documents

- [Model Artifacts](./06-model-artifacts.en.md) · [Inference and OpenAI Access](./07-inference-and-openai.en.md) · [Datasets](./04-datasets.en.md)
- Compression Calibration Set Preparation and Use
- Model Card and Release Gate Design (Chinese)
- Training Records and Reproduction Templates (Chinese)
- [Platform Troubleshooting](../ref/troubleshooting.en.md)
