# Training

[English](./05-training.en.md) | [简体中文](./05-training.md)

> Intended audience: Algorithm engineers and training job operators (tenant members with permission to view/create/control training jobs)
> Prerequisites: A registered and pulled usable Base Model; an imported and validated usable Dataset; for real GPU training, an online compute node, a reachable runtime image, and sufficient GPU memory/disk
> Verified version: Current OpenMaas mainline version (refer to what the console actually displays)

## Overview

Training jobs are created from an "available Base Model + available Dataset". The training orchestration service generates a job and dispatches it to a Runtime Worker for execution. The console provides a seven-step creation wizard, recipe-driven hyperparameter forms, resource and image selection, lifecycle controls such as pause/resume/cancel/retry, and real-time progress, metric curves, checkpoints, artifact files, status events, and log viewing.

After a training job succeeds, the platform automatically registers a model Artifact and writes back the artifact ID; afterward you can perform stage promotion, Model Card editing, and publication governance in [Model Artifacts](./06-model-artifacts.en.md). Before creation you can also use the read-only validation or open the `Validate` dialog in the wizard to check the configuration without persisting data or dispatching a job.


![Training job list](../images/user-guide/en/training.png)

*Figure 1: Training job list*

## Entry Points

- Sidebar "Training Jobs": `/training`;
- Create training job wizard: `/training/create`;
- Training job details: `/training/{id}` (enter from the list name, the details button, or status events);
- Training recipe details: `/training/trainers/{trainerId}` (enter from the "Recipe" link in the job details; shows capabilities, hyperparameter table, images, and known limitations);
- Engine job details: `/engines/jobs/{engineJobId}` (enter from the engine job ID under "Runtime Settings" in the job details).

## Steps

### 1. View and filter training jobs

1. Go to `/training`. The top tabs group jobs by status: `All`, `In progress` (`pending`/`queued`/`running`/`paused`), `Failed` (`failed`), and `Finished` (`succeeded`/`cancelled`/`abandoned`).
2. Use job name keyword search, training method filter (`lora`/`qlora`/`full`/`dpo`/`pretrain`), or click "Reset" to restore default conditions.
3. The list shows name, training method, Base Model, Dataset, status, run mode (e.g. `CPU · bf16`, `GPU · fp16`, `Dry-run`), progress, elapsed time, attempts (`retryCount/maxRetries`), auto retry, checkpoints, creation time, and row actions.
4. You can enable auto refresh and adjust the polling interval; running jobs prefer real-time updates over SSE, falling back to polling when disconnected (as fast as every 3 seconds when there are running jobs).
5. Click a job name or "Details" to enter the details page; the inline dropdown provides actions according to the current status, such as `Pause`, `Resume`, `Cancel`, `Retry`, `Abandon`, `Revive`, and `Edit`/`View Config`.

### 2. Create a training job (wizard)

Click "Create Training Job" to enter the wizard. The steps are: `Basic Info` → `Model Selection` → `Data Preparation` → `Training Orchestration` → `Resource Scheduling` → `Container Image` → `Job Output`. The right-hand summary panel summarizes the configuration in real time and indicates whether submission is allowed; at the bottom you can `Validate`, `Save Draft`, or `Cancel`, and on the last step click `Submit Job`.

1. **Basic Info**: Fill in the job name (required), description, and tags (comma-separated); click "Suggest Name" to generate `{model short name}-{method}-{yyyyMMdd}`. The creation mode supports server-side drafts: re-entering prompts "Restored the last unfinished training draft", where you can "Discard and create new" or continue editing.
2. **Model Selection**: Filter Base Models by name, modality, task type, parameter tier, weight format, and variant size; after selection, a summary of family/modality/task type/tier/size/context is shown. Model variant defaults to "Auto (schedulable variant)"; non-schedulable variants are grayed out and labeled; when no schedulable variant exists, you can jump to the variant page of the Base Model details to view the reason or allow it. If no suitable model is available, use "Go to Register" to open the prerequisites drawer.
3. **Data Preparation**: Select the training set (required), and optionally validation set, test set, and subset; filter datasets by modality/format/source/row count.
   - For non-training-version datasets, you can click "Materialize training version (80/10/10)" or materialize by subset recipe to generate a training-version dataset with `train`/`val`/`test` splits.
   - For training-version datasets, you can fill in the `train`/`val`/`test` split names; the page shows manifest completeness, row counts per split, cross-split duplicate file/row warnings, and recipe source.
   - Sampling can be enabled separately for the training/validation/test sets: by ratio (`0-1`, with `÷10`/`×10`) or by count, with policies `random`/`stratified` (training set) and a random seed; check "Materialize sampled dataset" to write sampling results to a derived dataset at path `derived/tenant-*/{datasetId}/{split}-sample-{ratio|count}-{yyyyMMdd}/`.
4. **Training Orchestration**: Select the training method (`lora`/`qlora`/`full`/`dpo`/`pretrain`) and training recipe (`Auto (by method)` or an explicit recipe). The hyperparameter form is driven by the selected recipe's `hyperparams` schema (including ranges, enums, default values, and method-linked display, such as LoRA's `lora_r`/`lora_alpha`/`lora_dropout`/`target_modules`). Set precision (`auto` or `bf16`/`fp16`/`fp32` etc. supported by the recipe), and optional `resumeFrom` (`latest` or a checkpoint S3 URI).
   - Checkpoints: you can enable "Save Checkpoints" and configure every N steps, every N epochs, retention count, and "Save optimizer state (recommended)". When optimizer state is disabled, the page warns that Loss may jump early in resumed training.
5. **Resource Scheduling**: You can specify a compute node or use "Auto assign (on-demand scheduling)", and select the vendor family (`nvidia`/`amd`/`huawei`/`intel`) and compute platform (`auto`/`cuda`/`rocm`/`cann`/`cpu`); set node count, GPU count, resource pool, priority, quiet timeout (seconds, minimum 60), whether retry is allowed, and maximum retry count. When a node is selected, its configuration is shown along with a model fit assessment (can host / may not be able to host).
6. **Container Image**: Shows the base image and default runtime image resolved by recipe/method/node. You can manually select a runtime image and content policy (e.g. `standard`/`full`) from static/dynamic candidates, click "Build..." to trigger a runtime image build and view progress and event logs; you can also manually enter a runtime image override (`imageOverride`) under advanced options.
7. **Job Output**: Fill in the output artifact name (default preview `{base}-finetune-{yyyyMMdd}`) and output subpath (only a custom suffix; the prefix is fixed by the system; duplicate names automatically get suffixes such as `-v2`).
8. Click `Submit Job` to create the job and jump to the details page. After creation, the job is queued by the scheduler and dispatched to an available node; upon success, a model Artifact is automatically registered.

### 3. Run modes (CPU / GPU / Dry-run)

- The run mode is controlled by the backend `backend`, with values `auto`, `gpu`, `cpu`, `dry-run`. In the wizard, "Compute Platform" maps `cpu` to a CPU request and `cuda`/`rocm`/`cann` to a GPU request; `auto` is detected automatically by the runtime backend.
- CPU mode does not require a GPU and is suitable for validation with small models and tiny datasets; GPU mode is suitable for real-scale training on ROCm/CUDA nodes.
- `dry-run` does not load a real model and is used for integration debugging, scheduling, and CI validation; after success, the list/details run mode shows `Dry-run`, and the artifact is a lightweight JSON manifest without `training_metrics.jsonl` (so "Full metrics" is unavailable). It can be specified via `backend=dry-run` (or `hyperparams.backend`) in the creation API.
- When there are no online compute nodes, the page shows a notice; check node status, image reachability, or runtime Worker mode configuration (see deployment environment variables such as `MAAS_TRAINING_CONTAINERIZED`).

### 4. Lifecycle operations

- `pending`/`queued`: can be cancelled;
- `running`: can be paused, manually checkpointed, or stopped to release resources (cancel); the pause dialog offers two modes:
  - `Keep resources (short pause)`: process and GPU memory are kept, resuming faster; after timeout it may automatically save a checkpoint and release resources;
  - `Save checkpoint and release resources`: releases the GPU and resumes later from the latest checkpoint.
- `paused`: can "Resume (same job)" to resume the same job, or cancel;
- `failed`: can "Retry" (re-enqueue, counted as an attempt) or "Abandon";
- `abandoned`: can "Revive" (re-enqueue).
- Availability of pause/resume/manual save is constrained by the training recipe's `capabilities.control` (the page shows the recipe control level badge and capability hints); unsupported recipes show the reason.
- Batch operations: selecting multiple rows shows a batch bar (resume/retry/revive/cancel/abandon, with applicable counts); after confirmation, operations execute item by item and summarize success/failure counts. Dangerous operations (cancel/abandon) require secondary confirmation.

### 5. View training details

The details page includes, from top to bottom: progress card, job info/runtime settings, training metrics, training checkpoints/training artifacts, status events, and detailed logs, with fixed anchor navigation and keyboard shortcuts (`[`/`]` switch to previous/next job, `r` refresh, and pressing `s` while running manually saves a checkpoint).

- **Progress card**: status, progress bar, current stage (`prepare-data`/`tokenize`/`model`/`lora`/`train`/`save`/`upload`/`cleanup`), step/total steps, estimated remaining time, error message, creation/completion time, and elapsed time.
- **Job info**: method, Base Model, Dataset, recipe, learning rate, batch size, epochs, max sequence length, gradient accumulation, run mode, precision, checkpoint path, and recipe control capabilities.
- **Runtime settings**: node, runtime image, runtime backend, GPU count, containerized, engine job ID, auto retry, attempts, quiet timeout; node, image, Base Model, Dataset, recipe, engine job, and artifact all provide hot links.
- **Training metrics**: shows latest values and trends of Loss, Learning Rate, and Grad Norm, as well as other metrics in the artifact `metricsJson` and validation/test split evaluation metrics; "View full metrics" opens a curve chart dialog, where clicking a metric point locates the log by step.
- **Training checkpoints**: lists valid checkpoints (step, epoch, source `runtime`/`scan`, size, file count, time, complete/weights-only flags); supports viewing checkpoint details and file list, copying URI, creating a new job from a specific checkpoint to resume, `Backfill from artifact scan`, and `Clean stale` (`stale` records). When the recommended storage threshold is exceeded, it prompts to reduce the retention count.
- **Training artifacts**: after successfully associating an artifact, shows the artifact name, status, format, size, and directory-style file browser, allowing file preview or jumping to artifact details; if no final artifact has been generated, shows the latest checkpoint files (intermediate artifacts, cannot be promoted).
- **Status events**: paginated display of `from → to`, reason (such as `dispatch`, `start`, `retry`, `resume`, `heartbeat_timeout`, `node_offline`), actor, and attempt count; the termination reason of terminal jobs comes from `errorMessage`.
- **Detailed logs**: `Live logs` are pushed by the runtime and auto-scroll (you can pause scrolling and search); `Historical logs` read persisted logs, supporting keyword search and pagination; the page shows the current source and line count and explains common warnings.

### 6. Edit, read-only, and copy

- Non-terminal jobs can click "Edit" from the list or details to enter the wizard; terminal jobs show read-only "View Config" mode.
- Field lock rules: once started, a job cannot change Base Model/Dataset/variant/output name and path; running jobs can only modify lightweight fields such as name, description, and tags, while scheduling fields such as node/GPU/priority/recipe/hyperparameters/checkpoints can only be changed when in `pending`/`queued`/`paused`/`failed`.
- "Copy as new job" in the details page or read-only mode pre-fills the wizard with the current configuration (appending `-copy` to the name) without copying status or artifacts.

## Field Reference

| Field | Description | Required | Default |
|---|---|---|---|
| Job name | Display name of the training job, max 128 characters | Yes | None |
| Base Model | Must be a pulled and usable Base Model; optional variant defaults to auto-selecting a schedulable variant | Yes | None |
| Dataset | Training data; training-version datasets must specify the `train` split, and validation/test sets or subsets can optionally be selected | Yes | None |
| Training method | `lora`/`qlora`/`full`/`dpo`/`pretrain` | No | `lora` |
| Training recipe | Auto-matched by method when empty; the recipe determines available hyperparameters, precision, image, and control capabilities | No | Auto |
| Hyperparameters | Defined by the recipe schema (e.g. `lr`, `epochs`, `per_device_batch_size`, `max_seq_len`, LoRA parameters, etc.) | No | Recipe default |
| Precision | `auto` or precision supported by the recipe (`bf16`/`fp16`/`fp32`, etc.) | No | `auto` |
| Checkpoints | Toggle, every N steps, every N epochs, retention count, save optimizer state | No | Enabled; every 100 steps, retain 3, save optimizer |
| Compute platform/Vendor | `auto`/`cuda`/`rocm`/`cann`/`cpu`, can be combined with vendor preference to filter nodes | No | `auto` |
| Node | Empty means auto-assignment; when a node is specified, the GPU upper limit uses the node's actual GPU count (otherwise 16) | No | Auto |
| Priority | Higher value means higher priority | No | `5` |
| Quiet timeout | Job heartbeat/quiet timeout override (seconds, minimum 60); empty uses phase policy | No | Empty |
| Auto retry/Max retries | Whether to auto retry and the maximum retry count | No | Enabled; `10` (backend default 3) |
| Runtime image | Auto-resolved or selected from candidates/build results/manual override | No | Auto by node and recipe |
| Output artifact name | Empty generates `{base}-finetune-{yyyyMMdd}` | No | Auto |
| Output subpath | Tail subpath only; `..` and absolute paths are forbidden | No | Empty |

## Verify Result

1. After submission, the new job appears in the list, with status moving from `pending` to `queued`/`running`; the details page continuously refreshes progress, stage, and step.
2. When the job completes, status is `succeeded` and progress is `100%`; "Training artifacts" on the details page shows the automatically registered artifact and can jump to artifact details; training metric charts and the checkpoint list have data.
3. If the job fails or is cancelled, status, `errorMessage`, and the status event timeline record the reason; based on this you can retry, abandon, or adjust the configuration and copy it as a new job.
4. Training artifacts enter the `/artifacts` list with stage `DEV` by default; for subsequent evaluation and promotion, see [Evaluation](./08-evaluation.en.md) and [Model Artifacts](./06-model-artifacts.en.md).

## FAQ

- **Prompt that Base Model or Dataset is unavailable during creation**: Confirm the Base Model has finished pulling and is usable, and the Dataset has completed upload/import and validation; external datasets must first be registered and imported via the platform Dataset feature.
- **Job stays `queued` or no node runs it**: Check online compute nodes, node vendor/compute platform match, resource pool and GPU count, and whether the runtime image is reachable or buildable on the node.
- **CPU training is very slow or times out**: Use tiny datasets and small models for CPU training; large-scale data should use GPU nodes.
- **Pause/resume or manual save says unsupported**: The current training recipe's control capabilities do not enable the corresponding capability; check the control capability badge on the details page or verify `capabilities.control` on the recipe details page.
- **No training metrics / full metrics unavailable**: `dry-run` artifacts do not include `training_metrics.jsonl`; real training jobs produce metrics progressively only after starting, and historical logs can also be used for troubleshooting.
- **Checkpoint shows "Storage missing"**: The record is stale and unrecoverable; click "Clean stale"; backfilling from artifact scan can recover checkpoint records for old artifacts. Space occupied by checkpoints is summarized on the details page.
- **List or API anomaly**: First confirm the gateway and training service are started and the current tenant and permissions are normal, then see [Platform Troubleshooting](../ref/troubleshooting.en.md).

## Related Documents

- [Base Models](./03-base-models.en.md) · [Datasets](./04-datasets.en.md) · [Model Artifacts](./06-model-artifacts.en.md) · [Evaluation](./08-evaluation.en.md)
- Training Job State Machine (ADR-0009) (Chinese)
- Trainer Control Contract (Chinese)
- Trainer Image Release and Node Pull Runbook
- [Deployment Environment Variables Specification](../ref/deploy-env.en.md)
- [Training and Inference Pipeline Operations Runbook](../ref/pipeline-operations-runbook.en.md)
- [Platform Troubleshooting](../ref/troubleshooting.en.md)
