# Storage Governance

[English](./05-storage-governance.en.md) | [简体中文](./05-storage-governance.md)

> Audience: platform administrators and tenant administrators
> Prerequisites: `compress-service` and `artifact-service` have been deployed; both can access the object storage bucket `ARTIFACT_BUCKET` (default `maas-artifacts`) and share the current database; MinIO credentials have been configured; administrator permissions are available
> Risk level: High (once cleanup requests enter the 7-day buffer and expire, objects and records are physically deleted; involves compression failed prefixes, DEV artifacts, and training artifact retention)
> Verified version: checked against the current repository code and storage governance records (2026-12-15)

## Overview

The storage governance page `/settings/storage` is aimed at administrators and provides a read-only storage overview, orphan MinIO prefix scanning, cleanup candidate dry-run, and manually confirmed cleanup requests/batch cleanup/conditional cleanup/cleanup history. Backend capabilities are split across two services:

- **`compress-service` (`/api/v1/compression-storage/**`)**: aggregates metadata such as `artifact.model_artifact`, `compression_plan_run`, `compression_step_log`; scans the `compress/` prefix under `ARTIFACT_BUCKET` (config item `maas.storage.artifact-prefix`) and compares it against `compression_job`/`model_artifact.storage_uri`; handles `failed_run_prefix` (residual prefix of failed/cancelled compression tasks) cleanup requests.
- **`artifact-service` (`/api/v1/artifacts/**`)**: handles `dev_artifact` (DEV artifacts from compression/training) cleanup requests, performing reference checks, soft delete, 7-day buffer, cancellation restore, and expiry physical deletion; provides legal hold / retention backend APIs; the scheduled task `ArtifactRetentionScheduler` automatically submits training DEV artifact cleanup requests according to retention policy.

Key boundaries:

- All cleanup requests enter a **7-day buffer** (`purgeAfter = now + 7d`), during which they can be cancelled and restored; on expiry, a background hourly check rechecks references and then physically deletes.
- Orphan MinIO prefixes are **currently only counted, not physically deleted**: the page only displays them; in dry-run `orphan_prefix` has no `sourceId` and cannot be selected or submitted for single/batch cleanup, and conditional cleanup also skips them.
- dry-run is not deletion authorization: even if a candidate shows no blockers, the server still performs reference checks again when cleanup is submitted.
- The total Artifact count in the overview comes from database metadata `size_bytes`, not real-time MinIO bucket usage; actual object size must be determined from the object storage side or orphan scan results.


![Storage governance](../images/admin-guide/en/storage-governance.png)

*Figure 1: Storage governance*

## Entry Points

- Frontend navigation: **Infrastructure → Storage Governance** `/settings/storage`; entry shown only to `PLATFORM_ADMIN` / `TENANT_ADMIN`.
- Page areas: controlled cleanup notice, overview stat cards and facets, orphan MinIO prefixes, cleanup candidate dry-run, pending cleanup requests / cleanup history.
- Main APIs:
  - Read-only governance: `GET /api/v1/compression-storage/overview`, `GET /api/v1/compression-storage/orphan-prefixes?limit=200`, `GET /api/v1/compression-storage/dry-run?days=30&type=all&limit=100`
  - Single cleanup: `POST /api/v1/compression-storage/cleanup/failed-run/{jobId}`, `POST /api/v1/artifacts/{id}/cleanup`
  - Cancel and query: `POST /api/v1/compression-storage/cleanup/jobs/{id}/cancel`, `GET /api/v1/compression-storage/cleanup/jobs?status=`, `POST /api/v1/artifacts/cleanup/{jobId}/cancel`, `GET /api/v1/artifacts/cleanup/jobs?status=`
  - Batch: `POST /api/v1/compression-storage/cleanup/batch-preview`, `POST /api/v1/compression-storage/cleanup/batch` (supports `Idempotency-Key`), `POST /api/v1/compression-storage/cleanup/conditional`
  - Artifact check/retention: `GET /api/v1/artifacts/{id}/cleanup/check`, `POST /api/v1/artifacts/{id}/retention-policy`
- In-app notification for cleanup results: physical deletion success/failure/blocking writes an in-app notification with link `/settings/storage`.

## Steps

### 1. View the storage usage overview

1. Go to "Storage Governance". The yellow notice at the top explains "Controlled Cleanup (7-day buffer)": dry-run and submitting requests do not delete immediately, and requests can be cancelled after submission.
2. Stat cards show:
   - **Total Artifacts**: count of non-deleted artifacts and metadata size total;
   - **Compression Runs**: total compression runs and number of distinct states;
   - **Step Logs**: `compression_step_log` row count and estimated table size;
   - **Orphan Prefixes**: prefix count and bytes after scanning (shows "Not scanned yet" if unscanned).
3. The facets panel shows Artifact distribution by stage (`stage`), by source (`source_type`), by age (`<7d`, `7-30d`, `>30d`), and compression Run distribution by state; shows "No data" when empty.
4. Click "Refresh Overview" or the page refresh control to refresh manually; success shows "Storage overview refreshed". The overview only queries the database and does not scan object storage.

### 2. Scan orphan MinIO prefixes (read-only)

1. In the "Orphan MinIO Prefixes" panel click "Scan", calling `GET /api/v1/compression-storage/orphan-prefixes?limit=200` (backend limit 1–1000).
2. The scan lists objects under the `compress/` prefix in bucket `ARTIFACT_BUCKET`, aggregates object count and bytes by `compress/tenant-*/<job-slug>/`, then compares against `compression_job` (slug generated from id/tenant/name) and non-deleted `model_artifact.storage_uri` to find prefixes without corresponding records.
3. Results show scanned objects, prefix count, orphan count, and bytes; the table lists prefix, object count, size (at most `limit` rows returned; API sets `truncated=true` when exceeded); shows "No orphan prefixes found" when none.
4. This scan is read-only and does not delete; scanning a large bucket is a synchronous request and may be slow—avoid peak hours and validate with a smaller scope first.

### 3. Generate cleanup candidate dry-run

1. Set filter conditions in the "Cleanup Candidate Dry-run" panel:
   - "Older than" days: default 30 days, page allows 1–3650;
   - Candidate type: `all` / `failed_run_prefix` / `orphan_prefix` / `dev_artifact`;
   - Click "Generate Preview", calling `GET /api/v1/compression-storage/dry-run?days=&type=&limit=100` (backend limit 1–500).
2. Candidate generation rules:
   - `failed_run_prefix`: `compression_job` state is `failed` or `cancelled`, no `output_artifact_id`, creation time earlier than cutoff, and objects exist under the corresponding prefix; warning notes entry into the 7-day buffer after submission.
   - `orphan_prefix`: prefix with no corresponding compression task/non-deleted artifact record; warning notes no corresponding compression task and currently display-only, cannot be submitted.
   - `dev_artifact`: non-deleted, `source_type=compression`, `stage=DEV`, created earlier than cutoff, no non-deleted child artifacts, and not referenced by `compression_job`'s `source_artifact_id`/`output_artifact_id`; warning notes artifact-service will recheck references on submission.
3. dry-run results show scanned prefix count, candidate count and bytes, notices, and candidate table (type, target, size, blockers/warnings, action); when exceeding `limit`, `truncated=true` and the candidate table shows only partial results. **dry-run performs no deletion**.

### 4. Submit a single cleanup request (entering the 7-day buffer)

1. In the dry-run candidate table, only rows of `dev_artifact` and `failed_run_prefix` with a `sourceId` can be selected/show "Submit Cleanup"; `orphan_prefix` shows `—`.
2. Click "Submit Cleanup" and confirm:
   - `dev_artifact` calls `POST /api/v1/artifacts/{id}/cleanup` (reason `storage governance P1`); artifact-service first performs pre-checks, and on success soft-deletes the artifact to `deleted=1`, `status=deleted`, retains `previous_status`, and creates a `pending` cleanup task.
   - `failed_run_prefix` calls `POST /api/v1/compression-storage/cleanup/failed-run/{jobId}` (reason `storage governance P1`); requires the task to still be `failed/cancelled`, have no output artifact, have objects under the prefix, and have no other `pending` request; records prefix, object count, bytes, and `purge_after=now+7d`.
3. After successful submission, the page notes entry into the 7-day buffer and refreshes the "Pending Cleanup Requests / Cleanup History" list and dry-run preview.
4. In "Pending Cleanup Requests / Cleanup History", `pending` requests can be cancelled:
   - Cancelling artifact cleanup restores the artifact to `previous_status` (default `registered`) and clears the deletion mark, setting the task to `cancelled`;
   - Cancelling compression prefix cleanup sets the task to `cancelled` and leaves prefix objects untouched.

### 5. Batch cleanup and preview

1. Select multiple cleanable candidates in the dry-run list (only `dev_artifact`/`failed_run_prefix` with `sourceId`), or click "Select all cleanable"; the page shows the selected count.
2. Click "Preview Selected" to call `POST /api/v1/compression-storage/cleanup/batch-preview`, returning `ready`, total bytes, and each item's `eligible`/`blockers`/`target`; at most 100 items per submission.
3. "Submit selected cleanup (7-day buffer)" is enabled only when `ready=true`; submission calls `POST /api/v1/compression-storage/cleanup/batch`, and the frontend automatically generates an `Idempotency-Key` (backend caches by tenant+user+key for 24 hours; same key with same request returns cached result, same key with different request errors).
4. Batch submission uses a compensating Saga: preview all first, then submit item by item after all pass; on mid-way failure it performs cancel compensation for already-submitted items; results show `requested`, `failures`, and `compensated`; no immediate physical deletion, and items still enter the 7-day buffer.

### 6. Conditional cleanup

1. Click "Conditional Cleanup" in the dry-run toolbar; confirm the prompt "Submit cleanup for current type and days? Blocked items will be skipped automatically, and requests enter the 7-day buffer."
2. The frontend calls `POST /api/v1/compression-storage/cleanup/conditional` with the current `candidateType`, `days`, `limit=100`, and reason `storage governance P2 conditional`.
3. The backend generates dry-run candidates by days/type, retains only `failed_run_prefix` and `dev_artifact` items with a `sourceId`; runs batch preview on all candidates, automatically skips items with blockers, submits only cleanable items, and the returned message includes the skipped-blocker count.
4. If there are no candidates or all are blocked, it returns a failure message and prompt; on success it refreshes the cleanup task list and preview.

### 7. View pending cleanup requests / cleanup history and notifications

1. The "Pending Cleanup Requests / Cleanup History" panel can filter by state: `pending` (pending cleanup), `purged` (completed), `blocked` (blocked), `cancelled` (cancelled), `all`; click "Refresh" to reload cleanup tasks from both services and display them merged.
2. Table columns: source (`artifact` or `compression`), target (`artifact:<id>` or compression prefix), state, deletion time (`purgeAfter`), action (cancel only for `pending`).
3. Physical cleanup success/failure/blocking writes in-app notifications (types `artifact_cleanup` / `storage_cleanup`, link `/settings/storage`), viewable in the notification center; the audit log records cleanup request/cancel/cleanup/block actions.
4. Background expiry check: `artifact-service` and `compress-service` default to a 5-minute initial delay and hourly scan (at most 50 items per run), processing `pending` tasks with `purge_after <= now()`.

### 8. Artifact retention policy, legal hold, and automatic training DEV retention

1. Artifact retention policy is executed by `ArtifactRetentionScheduler`: enabled by default (`maas.artifact.retention.enabled=true`, deployment variable `MAAS_ARTIFACT_RETENTION_ENABLED`), default retention 30 days (`MAAS_ARTIFACT_RETENTION_DAYS`); initial delay 10 minutes, scanned daily.
2. The scan targets training artifacts with `source_type=training`, `stage=DEV`, state `registered` or `available`, and creation time earlier than the retention cutoff; matches call `ArtifactCleanupService.request` to submit a 7-day buffer cleanup request (reason `retention policy <days>d`), skipping referenced/blocked items.
3. legal hold and retention currently only provide backend APIs; no frontend entry in artifact details yet:
   - `POST /api/v1/artifacts/{id}/retention-policy`, request body `{ "legalHold": true/false, "reason": "...", "retentionUntil": "<ISO-8601 time, nullable>" }`;
   - `legal_hold=true` prevents cleanup; an unexpired `retention_until` prevents cleanup; pre-checks return the corresponding blocker reason;
   - Setting actions write an `ARTIFACT_RETENTION_POLICY` audit.

### 9. Expiry physical deletion and blocker recovery

1. On expiry artifact-service re-runs pre-checks; if new blockers appear (such as new child artifacts, public card publication/export, referenced by compression/inference/image generation/evaluation, running training task references, etc.), it restores the artifact from soft-deleted to `previous_status`, clears the deletion mark, sets the task to `blocked`, and records `error_message`, audit, and notification.
2. After checks pass, artifact-service deletes all objects under the MinIO prefix corresponding to `storageUri`, clears `output_artifact_id` on training tasks referencing the artifact, physically deletes the `model_artifact` row, sets the task to `purged`, and records `purged_at`. If object storage deletion throws an error, the task remains `pending` and writes `error_message`, waiting for the next scan retry and sending a failure notification.
3. On expiry of a compression failed prefix, it re-confirms the task still has no `output_artifact_id`; if an output artifact exists it sets `blocked` and notifies, otherwise it deletes all objects under the prefix and sets the task to `purged`. The cleanup process writes compression audit and notification.

## Field Reference

| Field/Type | Description | Default/Values | Risk |
|---|---|---|---|
| Overview `artifactCount` / `artifactBytes` | Non-deleted artifact count and metadata size total | Database statistics | Not actual MinIO bucket usage |
| Overview `artifactsByStage` / `artifactsBySource` / `artifactsByAge` | Facets by stage/source/age | `<7d` / `7-30d` / `>30d` | Only shows non-deleted artifacts |
| Overview `runsByStatus` / `logRows` / `logBytes` | Compression run state distribution and Step log table usage | Database statistics | Log table size grows with tasks |
| Overview/dry-run `deletionEnabled` | Read-only semantic flag (currently fixed `false`) | `false` | Actual deletion is only achieved via cleanup requests entering the 7-day buffer |
| Orphan scan `scannedObjects` / `prefixCount` / `orphanCount` / `orphanBytes` / `truncated` | Compression prefix scan results | Truncated by `limit` | Read-only statistics, no deletion provided |
| Candidate type | `failed_run_prefix` / `orphan_prefix` / `dev_artifact` | `all` includes all three | `orphan_prefix` cannot be submitted for cleanup |
| Cleanup task state | `pending` / `purged` / `blocked` / `cancelled` | New requests `pending` | Only `pending` can be cancelled; `purged` is irreversible |
| Artifact cleanup blockers | Not DEV, not training/compression source, legal hold, still within retention period, state not registered/available, child artifacts exist, public card export/publication records, referenced by compression job/plan, referenced by inference instance/image generation task, referenced by evaluation task/result, referenced by running training task | Any match blocks; reference query failure fail-closed | If dry-run and server checks differ, server prevails |
| Compression failed prefix blockers | Only `failed/cancelled`, no output artifact, prefix has objects, no other `pending` request | Returns error if unsatisfied | If an output artifact appears on expiry it becomes `blocked` |
| `purgeAfter` | Scheduled physical deletion time | Submission time + 7 days | Can be cancelled during the period; processed hourly after expiry |
| `Idempotency-Key` | Batch submission idempotency key (auto-generated) | 24-hour cache | Same key with different request errors; repeated submission returns cached result |
| Batch/preview limit | At most 100 items per preview/cleanup; dry-run default 100, backend max 500; orphan scan backend max 1000 | Subject to request and backend clamping | Large requests may be slow; use batches |
| `ARTIFACT_BUCKET` / compression prefix | Compression artifact bucket and `compress/` prefix | `maas-artifacts` / `compress` | Inconsistent configuration leads to wrong scan/cleanup targets |
| `MAAS_ARTIFACT_RETENTION_ENABLED` / `_DAYS` | Automatic training DEV artifact retention cleanup switch and days | `true` / `30` | When enabled, old training DEV artifacts automatically enter the 7-day cleanup buffer (still blocked by reference checks) |
| legal hold / `retention_until` | Retention policy preventing artifact cleanup (set via API) | None | Currently no frontend entry; must be set via API/ops process and audited |

Permission notes: `StorageGovernanceController` and `ArtifactCleanupController` use `@RequireRole({"TENANT_ADMIN"})`, and `RoleInterceptor` always passes `PLATFORM_ADMIN`, so both platform administrators and tenant administrators can access. Note in particular: overview/orphan scan/cleanup task list and submit/cancel by ID are currently not explicitly filtered by tenant on the server side (queries and object checks use global or the object's own tenant field); in multi-tenant deployments, grant administrator permissions only to trusted personnel and verify the target artifact ID, task ID, and prefix before submitting. The page entry is shown only to administrators; ordinary users cannot access `/settings/storage` to perform cleanup.

## Verification

- Opening the page shows database statistics in overview cards and facets; clicking "Refresh Overview" reports success and updates values; empty facets show "No data".
- Clicking "Scan" shows scanned objects, prefix count, orphan count, and bytes; when no orphans exist shows "No orphan prefixes found"; for large buckets, a truncation hint is shown.
- After generating dry-run, candidate count/bytes match page filters; `orphan_prefix` has no submit button; selecting candidates and clicking "Preview Selected" returns each item's bytes and blockers, and submission is enabled only when all are cleanable.
- After submitting single/batch/conditional cleanup, `pending` tasks with deletion time appear in "Pending Cleanup Requests / Cleanup History"; cancelling `pending` makes artifacts visible again or sets the compression task to `cancelled`, while prefix objects remain untouched.
- The check API can verify artifact pre-checks:
  ```bash
  curl -s -H "Authorization: Bearer <token>" -H "X-Tenant-Id: <tenantId>" \
    http://<gateway>/api/v1/artifacts/<artifactId>/cleanup/check
  ```
- After expiry, tasks become `purged`, corresponding MinIO prefix objects and database records disappear, and training tasks' `output_artifact_id` is cleared; if new references appear, tasks become `blocked` and artifacts become visible again.
- The notification center shows cleanup result notifications, and audit logs/compression audit contain request, cancel, cleanup, or block records; batch idempotency verification: repeating submission with the same `Idempotency-Key` returns the same cleanup task ID.

## Risk and Rollback

- **The 7-day buffer is the only undo window**: after submission the artifact is soft-deleted immediately (invisible in lists/state `deleted`), while compression prefixes remain in object storage; cancellation restores, but once expired and `purged` it cannot be restored from the platform and relies only on object storage/database backups.
- **Orphan prefixes are not yet supported for platform cleanup**: do not manually delete unconfirmed objects in the MinIO console; retain scan evidence and ledgers for subsequent dedicated processes (no-reference confirmation/dual approval or ticketing).
- **dry-run is not deletion authorization**: its reference scope may differ from checks at submission (new references, cross-service references); always trust submission results and expiry blocker results.
- **Reference checks are fail-closed**: any reference query exception blocks cleanup, which is by design; investigate database/service availability first rather than bypassing checks to force-delete objects.
- **Batch submission failure** automatically compensates submitted requests, but compensation itself may fail (items not appearing in `compensated` must be manually checked and cancelled); validate with small batches first and retain idempotency keys and results.
- **Automatic training DEV retention** is enabled by default for 30 days and may automatically submit cleanup requests for historical training artifacts; to retain longer, adjust `MAAS_ARTIFACT_RETENTION_DAYS`/disable the switch, and set legal hold / `retention_until` or include important artifacts in backups.
- **legal hold has no frontend entry**: after setting via API, verify on the cleanup task page that the artifact no longer appears as a candidate/cleanup is blocked; if set incorrectly, call the same API to clear `legalHold` or adjust `retentionUntil`.
- **MinIO bucket/prefix misconfiguration** causes scanning wrong prefixes or deleting wrong objects; before changing `ARTIFACT_BUCKET`, confirm all services agree and back up object storage.
- **Multi-tenant boundary**: current storage governance query and cleanup APIs do not filter target objects by request tenant; in multi-tenant deployments, limit administrator scope and manually verify target artifacts, compression tasks, and prefixes before submit/cancel.
- **Failed deletion tasks remain `pending`**: object storage errors record `error_message` and retry on the next scan; check MinIO connectivity/permissions and monitor task state to avoid confusion from duplicate submissions.

## Related Documents

- Compression Storage Governance P0b (read-only dashboard/orphans/dry-run)
- Compression Data Lifecycle P1 (failed prefixes/DEV artifacts/7-day buffer)
- User Self-Service Batch Cleanup P2 (preview/batch/compensation)
- Artifact Cleanup Closeout P3 (training cleanup/references/idempotency/notifications/conditional batch)
- Public Release Fast Lane P2 (legal hold / retention period)
- MinIO Sidecar Layout
- [Deployment Environment Variables Specification](../ref/deploy-env.md)
- [Notifications and Audit](./07-notifications-and-audit.md)
- [System Settings](./02-system-settings.md)
