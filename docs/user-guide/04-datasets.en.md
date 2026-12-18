# Datasets

[English](./04-datasets.en.md) | [简体中文](./04-datasets.md)

> Intended roles: algorithm engineers, training staff, tenant administrators, and platform administrators; read-only accounts can view but cannot perform write operations such as upload/delete (depending on role permissions and the permission-level interception toggle).
> Prerequisites: You have logged in; external import requires an online `dataset-importer`, and it is recommended that an online `dataset-scanner` be available to perform post-import/post-upload scanning; derived processing and retrieval indexing depend on `dataset-transformer` and `dataset-indexer` respectively.
> Verified version: OpenMaas v0.2.1.

## Overview

The Datasets module manages data assets for training, evaluation, calibration, knowledge bases, and other purposes. The platform supports manual metadata registration, ingesting data from HuggingFace / ModelScope / HTTP / host path / SFTP / OSS / local upload, browser chunked direct upload with resumable transfer, version management, file preview, post-import scanning, data subset splitting, derived versions, lineage tracking, and BM25 retrieval. Datasets can only be used for downstream tasks such as training/evaluation when they are "Available" (backend status `available`) and not archived.


![Dataset list](../images/user-guide/en/datasets.png)

*Figure 1: Dataset list*

## Page Entry Points

- Left navigation "Data & Assets → Datasets": `/datasets`.
- Dataset details: `/datasets/{id}`, with four tabs: "Overview / Scan Analysis / Data Subsets / Derived Versions".
- Dataset version details: `/datasets/{id}/versions/{versionId}` (shows version metadata and file preview).
- Top-right actions on the list page: **Import Dataset** (external quick import), **Manual Registration**, and the auto-refresh control.

## Steps

### 1. Browsing and Filtering Datasets

1. The list columns include: Name (display name + stable name · `v{version}` · release status; aggregated mode has a "Latest" marker), Task Type, Data Purpose, Source badge (HF/MS/LOCAL/OSS, etc.), Size, Sample Count, Status, Last Import, Updated At, Actions.
2. The toolbar supports: search by name, data type, data purpose, status, source filters, and "Reset".
3. "Display Mode" in the top-right switches between the following modes (state remembered locally):
   - **Separate**: Show all versions, one row per version;
   - **Aggregated**: Show only the latest version of each dataset (the list request carries `latestOnly=true`).
4. Status mapping is as follows (unified frontend labels; backend status in parentheses):

| UI Status | Backend Status | Meaning |
|---|---|---|
| Registered | `created` | Only metadata is registered; not yet uploaded/imported |
| Importing | `uploading` / `validating` | Import, upload, or validation in progress |
| Available | `available` | Validation passed; usable for training/evaluation |
| Import Failed | `invalid` | Validation failed or import failed |
| Archived | `archived` | Archived; cannot be used |

5. Data purpose (`purpose`) and data type (`dataType`): purposes include source data, training, calibration, golden, fidelity evaluation, knowledge base, regression, safety, test fixture; data types include text, multimodal, audio, image, tabular, robot, other.

### 2. Importing External Datasets (Quick Import)

1. Click "Import Dataset" in the top-right to open the "Import External Dataset" dialog; only the source and repository ID/URL are required, and other information is auto-detected.
2. Select the source: HuggingFace, ModelScope, HTTP; fill in the repository ID/URL (HuggingFace/ModelScope must be in the form `org/model`, HTTP supports URLs). Moving out of the input box automatically queries source metadata and checks whether the same source repository is already registered.
3. After successful source recognition, a summary of file count, total size, format, Splits, License, Language, etc. is shown, and display name, description, data type, format, language, license, tags, and name suggestion are auto-filled; when over 5GB, a prompt about import duration and disk/network headroom is shown.
4. Fill in/confirm:
   - Name: Required, 9–96 characters, in the format `public|internal-{purpose}-{content}-{language}` (e.g. `public-golden-mmlu-en`), allowing only lowercase letters, digits, and single hyphens, and must not contain version numbers or dates; this format is strictly validated by the backend;
   - Visibility: Internal/Public; the prefix must match the visibility;
   - Data purpose: Defaults to source data (`source`);
   - Display name, language;
   - Expand "Advanced Options" to set data type, file format, License, leakage group, tags, Revision, description.
5. If the same source repository is detected as already registered, a duplicate card appears, with options "Open Existing", "Import as New Version" (create the next version based on the existing dataset and start importing), or "Continue Creating".
6. Click "Register and Import". After successful registration, an import task is created immediately and you are redirected to dataset details; the import task is executed by an online `dataset-importer`, and remains pending if no node is online.

### 3. Manually Registering a Dataset

1. Click "Manual Registration" to open the "Register Dataset" dialog, and fill in the following areas:
   - Name (required; click "Auto-generate" to generate a stable slug from visibility/purpose/name/language), display name;
   - Data type (default text), task type (SFT / DPO / Pretrain / RM, optional);
   - Data purpose (required; the purpose segment of the name must match the selected purpose), leakage group;
   - Visibility (internal/public; the name prefix must match);
   - Source: HuggingFace, ModelScope, HTTP, host path, SFTP, local upload, OSS;
   - External sources (HuggingFace/ModelScope/HTTP/host path/SFTP) require a repository ID/URL/path (at least containing `/`); HuggingFace/ModelScope can click "Query Source Info" to auto-fill; for OSS, enter the bucket path;
   - Local upload: Select multiple files or a folder (`jsonl` / `csv` / `parquet`); after submission, register the dataset and upload directly (large files are chunked, small files are uploaded directly as whole objects, resumable transfer is supported, and chunk state is saved locally in the browser);
   - Description, advanced options (tags, License).
2. Click "Confirm":
   - External sources: After successful registration, an import task is triggered automatically and you return to the list;
   - Local sources: After registration, direct upload is performed; when all files complete, the manifest is written and the dataset is set to available;
   - OSS sources: Only metadata and bucket path are registered; the current import dialog does not support importing from OSS by repository.
3. Constraints: Name 9–96 characters, lowercase slug, at least 4 segments with the first segment `public`/`internal` and the last segment a language code or `multi`; must not end with `-vN` or `-YYYYMMDD`; a mismatch between purpose and name segment is rejected.

### 4. Appending Local Files and Uploading

- Datasets with a local upload source show "Append Files" in a list row or on the details page:
  - Select or drag multiple files/folders; when selecting a folder, "Strip top-level folder name (recommended)" is enabled by default, preserving the inner directory structure;
  - You can check "Upload after creating new version" to create the next version before uploading;
  - When appending to the current version, files with the same name as existing files are overwritten, and the UI warns in advance of the number of same-name files that will be overwritten;
  - The upload process shows per-file progress, and refreshes the file preview and status upon completion.
- Append operations write to the root directory of the current version; if you need to preserve old version data, use "New Version" or check "Upload after creating new version" first.

### 5. Importing New Versions and Version Management

1. "Import New Version / Import" in a details page or list row opens the import dialog:
   - Shows the current dataset name, source, registered repository, and the target import version (e.g. `v1`);
   - HuggingFace / ModelScope / HTTP / host path / SFTP support importing; for HTTP, you can enter the data URL/manifest address and file patterns/URLs (one per line; blank means all); for host path, enter the mount path; for SFTP, enter `sftp://user@host/path`;
   - For a registered repository, click "Query Size" to estimate the volume, check "I understand, continue importing", and submit;
   - For local/OSS and other sources, this dialog shows "Importing is not currently supported for this source (only HuggingFace / ModelScope / HTTP / host path / SFTP are supported)"; use "Append Files" for local sources, and OSS sources only register metadata and bucket path.
2. **New Version**: Click "New Version" in a list row or on the details page; the platform copies metadata to generate `version+1`; the new version has status `created` and release status `draft`, becomes the latest version, and requires re-uploading files or re-importing.
3. The version list is located below the "Overview" tab on the details page (expanded by default), listing version, status, sample count, file count, size, import time, and "Details"; click Details to enter the version details page to view version metadata and file preview.
4. Actions in a list row or on the details page are shown dynamically based on status and source:
   - External source with no active import and not archived: "Import" is available;
   - Last import failed/cancelled/abandoned and not archived: "Retry" (failed) or "Run Again";
   - Active import: "Pause" is available; while paused, "Resume"; when an import is active or in importing status, "Cancel Import";
   - Storage artifact exists (status available or `storageUri` present): "Verify" re-parses and counts samples;
   - Not archived: "New Version"; local source not archived: "Append Files";
   - The list supports "Batch Import" and "Batch Delete" after selecting items.
5. After external import completes, dataset post-import scanning is triggered automatically by default (controlled by a deployment toggle) and can be viewed in "Scan Analysis"; after local upload completes, you can manually click "Start Analysis" in "Scan Analysis". The latest import task supports pause, resume, and cancel; after failure, cancellation, or abandonment it can be retried or run again.

### 6. Data Preview and File Browsing

1. Both the details "Overview" and version details provide a collapsible **File Preview** area (collapse preference remembered locally, expanded by default). The file tree lazily loads level by level by directory, supporting breadcrumbs, refresh, copy path, and the "System Files" toggle (showing sidecar files such as `_scan`); uploaded files are periodically auto-refreshed while import or upload is in progress.
2. Click a file to open the common file preview dialog: the top shows the file name and full path (copyable), with previous/next navigation; text/structured/code/table/Markdown are loaded in chunks in a streaming manner, binary shows offset + HEX + ASCII; supports formatting, soft wrap, line numbers, in-file search, copy content, and continue loading (cumulative load limit 8MiB per session).
3. Images, SVG, PDF, audio, video, fonts, archives (read-only directory and entry preview), and Parquet all have corresponding preview capabilities; unsupported types (such as Arrow IPC, Office, 3D, DICOM) show "Preview is not currently supported for this data type" with options to open in a new tab and download. See File Preview Format Matrix.
4. The details "Overview" also includes a **Retrieval Index** panel: click "Build Index/Rebuild Index" to trigger a BM25 inverted index (data must already be imported); after indexing succeeds, you can search by keyword and view scores and snippets; indexing depends on `dataset-indexer`.

### 7. Scan Analysis

1. Enter the "Scan Analysis" tab on the details page; the page shows scan job status, progress, conclusion (`status / disposition`), error information, and scan time; a progress bar is shown while running.
2. Displays statistics: sample count, group count, size, deduplication, missing fields/null values, media count, license match, provenance information; as well as scan stages, group details, media formats, integrity check, event timeline, and collapsible detail tables.
3. Actions include: **Start Analysis/Re-analyze**, **Scan Details** (dialog with stages/groups/media/integrity check/events/report tabs), **Cancel** (pending/running), **Allow** (when the scan conclusion is `warn` and not yet confirmed), **Analysis Report** (view report files).
4. License and disposition rules: scan conclusions are `ready` / `warn` / `failed`, dispositions are `allow` / `warn` / `block`; after a `warn` is manually confirmed and allowed, it is set to `ready` with `allow`; `block` datasets cannot be referenced by scheduling. License policy is controlled by deployment configuration (e.g. `cc-by-nc` blocked by default, unknown licenses warned by default).
5. If the scan runtime is offline, the scan job remains pending and is automatically redispatched once online.

### 8. Data Subsets

1. Enter the "Data Subsets" tab on the details page; the table columns include name, type (training set/validation set/test set/custom), strategy (by ratio/by directory/manual rule), proportion, sample count, status (defined/materialized), and actions.
2. Click "New Subset" or "Edit" in a row:
   - Name: Required, e.g. `train` / `val` / `test`;
   - Type: `train` / `val` / `test` / `custom`;
   - Strategy:
     - `ratio` By ratio: Enter the proportion, range `0 < ratio ≤ 1`, default `0.9`;
     - `directory` By directory: Enter the source directory (blank defaults to the subset name);
     - `manual` Manual rule: Enter the file list, one relative path per line;
   - After saving, the status is defined; subsequent materialization/training version generation produces the materialized path.
3. Click "Import from Scan" to import subsets from split partitions in scan results (an error occurs if the scan result has no partitions; run scan analysis first); existing subsets with the same name are automatically skipped.
4. Deleting a subset requires secondary confirmation. If the current version is a derived version, the page shows the source version's subset recipe (read-only) and provides a "View Source Version" link; edit/delete/new actions are not shown in this case.

### 9. Derived Versions, Lineage, and Retrieval

1. Enter the "Data Subsets" or "Derived Versions" page and click "Generate Derived Version / Derive from Current Dataset" to open the derivation wizard:
   - Available operations: decompress archives, encoding/newline normalization (selected by default), format conversion (JSONL / CSV), exact deduplication (selected by default), PII masking, split into train/val/test (default ratio `0.9 / 0.05 / 0.05`);
   - Select at least one operation; source data is immutable, and processing results produce new dataset versions;
   - After submission, execution is asynchronous via `dataset-transformer`; you can view job status, progress, and derivation results in "Derived Versions".
2. The "Derived Versions" tab shows:
   - **Lineage**: Shows the source (which version it was derived from, with a jump link) and derivation operations; original datasets show "Original dataset (no derivation source)";
   - **Derived Versions**: Name, version, status, creation time, and details link;
   - **Derivation Job History**: Source version, status, progress, derived version link, and creation time;
   - If the current version is a derived version and has no derivation records itself, derivation history is shown by source version with a scope notice.
3. Retrieval index: After building the index in the "Retrieval Index" panel of the details "Overview", enter keywords to search; the search button is disabled until indexing succeeds, and while running the job status and error cause are shown.

### 10. Editing Metadata and Deleting

1. "Edit Metadata" on the details page allows modifying display name, task type, data type, file format, leakage group, license, tags, description, and Schema (JSON, optional); **identity fields such as dataset name, source, repository ID, and version are locked and cannot be changed**.
2. The details page also provides:
   - "Train with this dataset": Clickable only when status is Available; navigates to create a pipeline with the dataset pre-filled;
   - "Use for Compression Calibration": Shown only when status is Available and data type is text; navigates to the compression page with calibration dataset parameters;
   - "Withdraw" / "Restore": Shown only when release status is Released/Withdrawn, used to withdraw or restore the data version respectively;
   - "Delete": Deletes the current dataset version; irreversible after confirmation; if descendant datasets derived from this dataset exist, the server rejects deletion and prompts you to handle derived subsets first.
3. Release status values include `draft` (Draft), `released` (Released), `withdrawn` (Withdrawn), `archived` (Archived); these only affect the release/sharing flow and do not change the local availability status.

## Field and Parameter Reference

| Field/Option | Description |
|---|---|
| Name (stable slug) | 9–96 characters, `{visibility}-{role}-{content}-{language}`, without version numbers or dates |
| Display name | Human-readable name, optional |
| Data purpose | `source/training/calibration/golden/fidelity/knowledge/regression/safety/test-fixture` |
| Data type | `text/multimodal/audio/image/tabular/robot/other` |
| Task type | `sft/dpo/pretrain/rm` (orthogonal to data purpose) |
| Visibility | `internal` / `public`; must match the name prefix |
| Source | `huggingface/modelscope/http/host/sftp/local/oss` |
| Repository ID | Dataset repository identifier or URL/path for external sources |
| Leakage group | Group identifier to prevent data leakage between training/validation/test sets |
| File format | `jsonl/csv/parquet` |
| Version | Each version has one record row in the backend; `version+1` generates a new version |
| Sample count | Row count counted during validation/import; the server's counting rules apply per format |
| Scan disposition | `allow` Allow, `warn` Warn, `block` Block |
| Subset strategy | `ratio` By ratio, `directory` By directory, `manual` Manual file list |
| Derivation operation | `decompress/normalize/convert/dedup/pii/split` |

## Verify Result

- The dataset status changes to "Available", and the overview bar conclusion is "Usable for training/evaluation"; "Storage and Verification" shows `storageUri`, checksum, and size.
- "File Preview" shows uploaded/imported files and modification times by directory, and clicking a file previews it normally; the file tree auto-refreshes while importing.
- The latest import task status is `succeeded` with progress 100%; the "Version List" on the details page shows the corresponding version and the `latest` marker.
- The scan analysis job completes, and the conclusion and disposition are as expected; after a `warn` is allowed it becomes `ready/allow`; data subsets/derived versions are generated as expected and lineage can be viewed.
- The "Train with this dataset" button becomes clickable when status is Available.

## FAQ

- **Why does creating a training job say the dataset is unavailable?** The dataset must complete upload/import and pass validation, changing status to "Available"; metadata-only registration (status "Registered") cannot be used for training.
- **External import stays pending?** Check whether the `dataset-importer` runtime is online; when no node is online the task remains `pending` and is automatically redispatched once a node comes online. Also confirm the source network, mirror sites, and Token configuration are correct.
- **Validation fails during import/upload (status "Import Failed")?** Check the error information of the latest import task; JSONL requires valid JSON on each line, CSV counts by the first-row header, and Parquet must be parseable and non-empty; after fixing the data, retry the import or re-verify.
- **Why is no v2 generated after clicking "Import New Version"?** "Import New Version" actually imports/reruns the task into the current version; to generate the next version, use "New Version", which copies metadata and generates `version+1`, then upload or import files.
- **Import dialog says repository information is missing or the source is unsupported?** Locally registered datasets or legacy datasets without a repository ID cannot be imported by repository; complete the source and repository information during registration/editing, or use "Append Files" for local sources. OSS sources are not supported in this dialog.
- **Name validation fails?** Confirm the name is 9–96 characters, lowercase letters/digits/single hyphens, at least 4 segments, the first segment is `public` or `internal`, the purpose segment matches the selected data purpose, the last segment is a language code or `multi`, and it contains no version information such as `-v1` or dates.
- **Local file upload fails or is interrupted?** Browser direct upload relies on MinIO presigned URLs and CORS (must expose `ETag`); chunked uploads resume from locally recorded state. Check browser-to-MinIO connectivity and chunk state, then retry.
- **Scan job stays pending or has no conclusion?** Confirm `dataset-scanner` is online and the dataset already has `storageUri`, and check the scan error information; re-analyze or view the analysis report if needed.
- **Subset "Import from Scan" reports an error?** The dataset scan result must contain split partitions, and scan analysis must be completed first; existing subsets with the same name are skipped.
- **Derived version cannot be deleted, saying derived descendants exist?** The dataset reference guard prevents deleting a source dataset that still has derived subsets; handle or delete derived descendants before deleting the source version.
- **File preview won't open or shows garbled text?** Refer to File Preview Format Matrix to confirm whether the format is supported; unsupported formats can be opened in a new tab or downloaded. If the preview API fails, check file-service and MinIO CORS/presigned URL configuration.

## Related Documents

- [Getting Started](./01-getting-started.en.md)
- [Base Models](./03-base-models.en.md)
- [Training](./05-training.en.md)
- [Model Evaluation](./08-evaluation.en.md)
- Compression Calibration Dataset Preparation
- File Preview Format Matrix
- [Deployment FAQ](../ref/deployment-faq/README.en.md)
- [Platform Troubleshooting](../ref/troubleshooting.en.md)
- MinIO Data and Sidecar Layout
