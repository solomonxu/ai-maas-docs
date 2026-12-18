# Base Models

[English](./03-base-models.en.md) | [简体中文](./03-base-models.md)

> Intended roles: algorithm engineers, training staff, tenant administrators, and platform administrators; read-only accounts can view but cannot perform write operations (depending on role permissions and the permission-level interception toggle).
> Prerequisites: You have logged in; at least one available base model puller (`model-puller`) and object storage; if automatic post-pull scanning is needed, an online `model-scanner` (base model post-pull scan) runtime is also required.
> Verified version: OpenMaas v0.2.1.

## Overview

Base models are the starting point of the fine-tuning pipeline. The platform supports registering model metadata from sources such as HuggingFace / ModelScope, creating pull tasks to download weights into object storage, and automatically (or manually) executing post-pull scan analysis after a successful pull to generate model variants that can be scheduled as needed. Only base models whose status is "Ready" (backend status `available`, meaning `modelUri` has been written) can be used for subsequent training, pipelines, or inference deployment.


![Base model list](../images/user-guide/en/base-models.png)

*Figure 1: Base model list*

## Page Entry Points

- Left navigation "Data & Assets → Base Models": `/base-models`.
- Secondary tabs at the top of the list page: **Base Models** (`/base-models`) and **Pull Tasks** (`/pull-tasks`).
- Base model details: `/base-models/{id}`, with three tabs: "Overview / Scan Analysis / Model Variants".
- Pull task details: `/pull-tasks/{id}`.

## Steps

### 1. Browsing and Filtering Base Models

1. Enter the "Base Models" list; the table columns are: Name (including series and parameter tier/provider), Source (HF/MS badge), Weight Format, Size, Status, Last Pull, Updated At, Actions.
2. Use the toolbar filters:
   - Keyword search: search by name/repository (case-insensitive);
   - Source: All, HuggingFace, ModelScope;
   - Status: Registered, Ready, Offline, Deprecated;
   - Series: All, Qwen, Llama, DeepSeek, GLM;
   - "Reset" clears all filters.
3. Click column headers to sort by name, size, status, or update time; use the refresh control in the top-right to control auto-refresh on/off, refresh frequency, and manual refresh.
4. The "Asset Health" toggle in the toolbar (on by default, state remembered) shows global statistics for the last 7 days: number of base models, variants, quarantined, blocked, pending confirmation, scan jobs, and P50/P95 scan duration; it does not change with the current filters.
5. A `⚠` next to the status column indicates that the model has been scanned but currently has no schedulable variants (blocked/quarantined or pending confirmation).

**Status Reference**

| Status Value | UI Label | Meaning |
|---|---|---|
| `registered` | Registered | Only metadata is registered; not yet pulled or pull incomplete |
| `available` | Ready | Weights are stored in object storage and `modelUri` is written; usable for training/inference |
| `offline` | Offline | Marked offline or source unreachable; unavailable |
| `deprecated` | Deprecated | Discontinued; cannot be used for new jobs |

### 2. Registering a Base Model

1. Click "Register Base Model" in the top-right of the page, view prompts such as "This source repository is already registered", and fill in the form. The create dialog supports automatic draft saving; reopening it after closing or refreshing restores the draft (cleared after successful submission).
2. **Basic Information**:
   - Model source repository: HuggingFace, ModelScope, Internal / Local Upload, Other;
   - Model ID: Required for HuggingFace/ModelScope, in the format `org/model` (placeholder example `deepseek-ai/DeepSeek-V4.1-Flash`); after entering a valid repository shape, source metadata is queried automatically and duplicate registration is detected;
   - Query source: Manually trigger source metadata query (available only for HuggingFace / ModelScope);
   - Revision: Defaults to `main`; after querying the source, branches/tags are loaded for selection;
   - Model name: Required, up to 128 characters; automatically synchronized with the model ID until manually edited;
   - Model series: Qwen, Llama, DeepSeek, GLM, Mistral, Gemma, Other; extracted from model ID keywords when not manually selected;
   - Provider: Can be auto-filled from the source;
   - Mirror URL: Displayed read-only, automatically composed from the source and model ID to the model page URL (HuggingFace/ModelScope).
3. After a successful source query, the name, series, provider, parameter tier, context length, weight format, quantization method/bits, file size, license, commercial use, description, tags, etc. are auto-filled and a summary preview is shown.
4. Expand "More Specs and Compliance Info" to fill in:
   - Model specs: parameter tier (with candidate list), file size (read-only, from source), context length;
   - Format and quantization: quantization method (None/GPTQ/AWQ/BitsAndBytes/GGUF/FP16/BF16), quantization bits, weight format (Safetensors/PyTorch (.bin)/GGUF), base model puller (auto-assigned or specify a node; offline nodes are marked);
   - Metadata and compliance: license, commercial use (unchecked by default), tags, description;
   - Advanced options: mirror endpoint (defaults by source to `https://hf-mirror.com` or `https://modelscope.cn`), exact parameter count, layers, KV heads, head dimension, hidden dimension, Tokenizer.
5. Constraints and prompts:
   - A quantization method must be selected when the weight format is GGUF;
   - A prompt is shown when the parameter tier clearly does not match the file size;
   - If the same source + repository + revision is already registered, a duplicate card is shown, with options "Open Existing" or "Pull Again"; new registration cannot be submitted in the duplicate state.
6. Choose the submission method based on source:
   - HuggingFace / ModelScope: Click "Register Only" to save metadata only, or click "Register and Pull" to create the model and immediately dispatch a pull task;
   - Internal / Local Upload or other sources: Only registration records are supported (the button is "Register Only" / "Register Base Model").
7. After successful submission, you are redirected to the Pull Tasks page or the base model details page; if "Register and Pull" fails, the message "Model registered, but failed to create pull task" is shown, and you can pull again later on the details page.

### 3. Pulling Weights

1. Click "Pull" in a list row, or click "Pull" in the details page header. When pulling from a row, the source and repository ID come from the registration information and are locked and cannot be modified.
2. Select a **Base Model Puller**:
   - "Auto Select (Recommended)" is the default, recommending a puller based on online nodes, in-flight tasks, and remaining node disk;
   - The dropdown is grouped by "Online Nodes" and "Offline Nodes", showing node/container, online status, queue, and remaining disk;
   - After selecting a specific puller, its CPU/memory/GPU, container status, live CPU/memory metrics, in-flight tasks, and latest heartbeat are shown; offline pullers block submission.
3. Fill in or confirm:
   - Source and repository ID;
   - Click "Query Size" (or move out of the input box to query automatically) to estimate the download size, showing estimated size, file count, and large files; a prominent warning is shown if it exceeds 1GiB; submission is blocked if the target node has insufficient remaining disk;
   - Revision/commit: Select from the branch/tag dropdown or enter manually; leaving the default branch blank uses the default branch;
   - View the model summary (parameter tier, context length, weight format) and the read-only target path (in the form `s3://maas-models/base-models/tenant-{tenant}/{org}/{model}/{revision}/`).
4. Expand "Advanced Options (File Filters)" to set the source endpoint, include file patterns (e.g. `*.safetensors, *.json`), exclude file patterns (e.g. `*.bin, *.h5`), and Token Secret reference.
5. Check "I understand, continue pulling" and click "Confirm Pull". After the pull task is created, you are redirected to `/pull-tasks?focus=<taskId>`.
6. Track progress on the Pull Tasks page or in "Last Pull" on the base model details page (status, percentage, downloaded/total, file count, rate and remaining time, reused bytes, retry count).

**Pull Task Status and Actions**

| Status | UI Label | Allowed Actions |
|---|---|---|
| `pending` | Pending | Pause, Cancel, Delete |
| `running` | Downloading | Pause, Cancel, Delete |
| `paused` | Paused | Resume, Cancel, Delete |
| `succeeded` | Succeeded | Delete |
| `failed` | Failed | Retry (reuse the original task, keeping staging for resumption); failed tasks are retried automatically, showing "Auto-retrying" next to the status |
| `cancelled` | Cancelled | Run Again (create a new task) |
| `abandoned` | Abandoned | Run Again (create a new task) |

- The Pull Tasks list displays base model name, source, progress, status, and start time; click the base model name to enter details.
- Pull task details show a progress overview (downloaded/total, elapsed time, file count, rate/remaining, retry count, source and repository revision), timeline, file list, and event log, with auto-scroll support; polled every 2 seconds while in progress and stopped in terminal states.
- Deleting a pull task deletes only the task record; in-progress tasks are cancelled first, and already pulled files are unaffected.

### 4. Post-pull Scan Analysis and Variant Confirmation

1. After a successful pull, post-pull scanning is triggered automatically by default (controlled by a deployment toggle); you can also click "Start Analysis" in a list row or on the "Scan Analysis" tab of the details page. If the model has not been pulled yet (no `modelUri`), manual analysis shows "Not pulled yet, cannot analyze".
2. The "Scan Analysis" page shows scan job status, progress, summary counts (total/ready/pending confirmation/failed/quarantined/blocked), failed variant list, stage labels for each variant, event timeline, and expandable scan history (historical reports can be viewed).
3. Scan job actions:
   - **Re-analyze**: After confirmation, re-creates/reuses the scan job; reports and variant data are overwritten and updated (historical events are retained);
   - **Cancel**: Cancels a pending/running scan job;
   - **Backfill Report**: When the job fails, variants and summary can be backfilled again from `_scan_report.json`;
   - If the scan runtime is offline, the job remains pending and is redispatched once the node comes online.
4. The "Model Variants" page shows weight variants identified by scanning (switchable between card/list views and detailed/compact density):
   - Top status filters: All, Needs Attention, Failed, Pending Confirmation, Ready, Blocked, Quarantined;
   - Supports variant search, sorting by variant/status/size, "Pin Needs Attention", "Export CSV", "Legend", and select all on the current page;
   - Card field groups include basic fields (variant name, schedulable, status, disposition, size, revision), quantization and architecture (architecture, precision, quantization, parameter count, context, layers, heads, hidden dimension, graph optimization), compliance and security (license declaration, license status, security level, file count), compatible engines, lineage, storage path, and confirmation time.
   - Variant status meanings: `ready` Ready, `warn` Pending Confirmation, `failed` Failed, `blocked` Blocked, `quarantined` Quarantined, `abandoned` Abandoned; intermediate scan states such as `pulled/verifying/scanning/metadata_extracting/compliance_checking` also appear during scanning.
   - Variant dispositions: `allow` Allow, `warn` Pending Confirmation, `block` Block, `quarantine` Quarantine. Schedulable conditions are `ready`, or `warn` that has been manually confirmed and allowed; when an unschedulable variant exists, the card shows the "Unschedulable" reason.
5. Manual variant actions:
   - Pending confirmation (`warn`) variants can be "Allow" or "Reject"; after allowing they become schedulable, and after rejecting they are set to `blocked` and excluded from scheduling;
   - Blocked/quarantined variants can be "Rescan" or "Disable" (permanent disable results in the terminal state `abandoned`, which cannot be restored);
   - Supports batch allow, batch rescan, batch disable, and "Compare" after selecting at least 2 items;
   - "Details" opens the scan details dialog, including overview (stages), integrity check, security scan, files, report, SBOM, provenance, and event timeline; you can view raw text, download individual files, copy JSON, or "Export All" as a ZIP package.
   - In scan details you can view the primary error/cause and suggested actions; for `warn`, enter an allow note and confirm; for failed/blocked/quarantined, rescan or permanently disable.

### 5. Viewing Details, File Preview, and Editing Metadata

1. The details page header shows actions based on status: when ready, "Train with this base", "Deploy Directly", "Pull", "Edit Info", "Delete"; when not ready, "Pull", "Edit Info", "Delete". The header also provides previous/next record navigation and Back.
2. The overview bar persistently shows status, size, weight format, update time, and status conclusion (e.g. "Usable for training/inference", "Not pulled yet, please pull first").
3. The "Overview" tab includes basic information, last pull (progress, error cause, view logs, pause/resume/retry/cancel), storage and verification (`modelUri` storage address, checksum, size, created/updated time), **File Preview**, and all pull records.
4. The file preview area lazily loads by directory hierarchy, supporting breadcrumbs, refresh, copy path, and the "System Files" toggle (showing sidecar files such as `_scan`, reports, SBOM, provenance); it auto-refreshes while a pull is in progress. Click a file to open the common preview dialog, supporting text/structured/code/table/Markdown, images/PDF/audio-video, read-only archive browsing, and Parquet preview; unsupported types show a notice with options to open in a new tab/download. See File Preview Format Matrix.
5. Click "Edit Info" to modify name, series, provider, parameter tier, modality, task type, model specs (exact parameter count/context/layers/KV heads/head dimension/hidden dimension/Tokenizer), license, commercial use, tags, description, and chat template; **source, repository ID, revision, weight format, and quantization are locked after registration** to avoid inconsistency with already pulled files.

### 6. Deleting a Base Model

- Registration records can be deleted from a list row, the details page, or batch operations. Deletion removes only the platform registration record; downloaded files are unaffected.
- If an in-progress pull task exists, the server returns a conflict (`40902`); cancel the task before deleting.

## Field and Parameter Reference

| Field/Option | Description |
|---|---|
| Model ID | Source repository identifier; HuggingFace/ModelScope in the form `org/model` |
| Revision (revision/commit) | Branch, tag, or commit; blank uses the default branch, locked after registration |
| Model source repository | `hf` / `modelscope` / `local` (internal or local upload) / `other` |
| Weight format | `safetensors` / `bin` / `gguf`; a quantization method must be selected for GGUF |
| Base model puller | Auto-assigned or specify an online `model-puller`; offline nodes cannot be used for submission |
| Target path | Displayed read-only, automatically generated from tenant, repository, and revision |
| File patterns | Include/exclude patterns separated by commas, whitespace, or newlines; blank means all / no exclusions |
| Token Secret reference | References only a secret name; never passes a plaintext token |
| Variant status | `ready/warn/failed/blocked/quarantined/abandoned` and intermediate scan states |
| Schedulable | `ready` or confirmed `warn` variants can enter training/inference scheduling |

## Verify Result

- The list status changes to "Ready", Last Pull shows `succeeded 100%`, and `modelUri` and the checksum are shown in "Storage and Verification" on the details page.
- The overview bar conclusion is "Usable for training/inference", and "Train with this base" and "Deploy Directly" appear in the header.
- File preview lists downloaded weights and configuration files; if the pull fails, Last Pull shows the failure reason and logs can be viewed.
- The scan job completes successfully (`succeeded`), and variant records appear on the Model Variants page; variants requiring manual confirmation become schedulable after being allowed, while blocked/quarantined variants do not enter scheduling.

## FAQ

- **Status still "Registered" after pulling?** Training/inference requires the base model to be "Ready". Confirm that the last pull status is `succeeded`; if it failed, check the error message and pull task logs, and verify that the puller is online and that source network/mirror sites and object storage are working properly.
- **"Confirm Pull" button is not clickable?** Check whether "I understand, continue pulling" is checked; the button is disabled while estimating, when repository ID is not filled in, when the selected puller is offline, or when the target node has insufficient disk.
- **Pulling a model returns 403 or cannot access a private repository?** Configure the HF Token or ModelScope Token in "Settings → Access Tokens" and restart `model-puller` for it to take effect; see [Deployment Environment Variable Reference](../ref/deploy-env.en.md) for mirror site and token configuration.
- **ModelScope pull fails?** Confirm that the source is ModelScope and the repository ID is correct, and that the deployment runtime has the required dependencies/endpoint installed and configured; if necessary, specify the source endpoint in advanced options.
- **Why does the scan job stay pending or not analyze automatically?** If `model-scanner` is offline, created scan jobs remain `pending` and are automatically redispatched once that runtime comes online in "Runtime Components"; if the automatic scan toggle is disabled in the deployment, no job is created after a successful pull, and you can manually click "Start Analysis" in "Scan Analysis".
- **Message "Not pulled yet, cannot analyze"?** Post-pull analysis relies on the persisted `modelUri`; complete the weight pull first.
- **Variant shows as unschedulable?** Check the variant card reason and scan details: `warn` requires manual allow; `blocked`/`quarantined` can be rescanned or disabled after verifying license or security risk; failed scans can backfill the report or re-analyze.
- **Deleting a base model shows "In-progress tasks exist, please cancel first"?** The server rejects deletion while an active pull task exists; cancel or wait for the task to finish. Deleting the registration record does not delete downloaded files in object storage.
- **List data fails to load or stays empty?** Check that the gateway and base-model/runtime services are reachable, and refer to [Platform Troubleshooting](../ref/troubleshooting.en.md) if needed.

## Related Documents

- [Getting Started](./01-getting-started.en.md)
- [Datasets](./04-datasets.en.md)
- [Training](./05-training.en.md)
- [Model Artifacts](./06-model-artifacts.en.md)
- File Preview Format Matrix
- [Deployment Environment Variable Reference](../ref/deploy-env.en.md)
- [Deployment FAQ](../ref/deployment-faq/README.en.md)
- [Platform Troubleshooting](../ref/troubleshooting.en.md)
- MinIO Data and Sidecar Layout
