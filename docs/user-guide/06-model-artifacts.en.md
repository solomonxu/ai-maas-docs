# Model Artifacts

[English](./06-model-artifacts.en.md) | [简体中文](./06-model-artifacts.md)

> Intended audience: Algorithm engineers, model publication/governance personnel; approving or rejecting public cards requires a tenant administrator (`TENANT_ADMIN`)
> Prerequisites: Artifacts produced by training, compression, or import; evaluation and Model Card completed per governance requirements (the release gate must be satisfied before promotion to `PROD`)
> Verified version: Current OpenMaas mainline version (refer to what the console actually displays)

## Overview

A model Artifact is a model output produced by training, compression, or import, and is the input to Inference Endpoints and model evaluation. The artifact list and details page provide:

- Artifact search, governance status, and stage filtering;
- Stage promotion `DEV → STAGING → PROD` (forward only; the release gate is enforced before promotion to `PROD`);
- Internal Model Card editing, validation, templates, advanced JSON, and live preview;
- Evaluation summary write-back and release gate display;
- Public publication governance: public card drafts, public preflight, sensitive information checks, submit/approve/reject, export of Hugging Face / ModelScope public packages, fast-lane publication, version history/diff/rollback;
- Operation records (audit), artifact file preview/download/verification, lineage relationships, and downstream action entries.


![Model artifact list](../images/user-guide/en/artifacts.png)

*Figure 1: Model artifact list*

## Entry Points

- Sidebar "Model Artifacts": `/artifacts`;
- Artifact details: `/artifacts/{id}` (enter from the artifact list name, training job artifacts, evaluation/compression results, etc.);
- Action entries on the artifact details page: "Deploy as Service" enters `/pipeline/new?path=DEPLOY_ARTIFACT&artifactId={id}`; "Use for Compression" enters `/compress?sourceArtifactId={id}` (shown only for `available`, non-`adapter`, and non-`gguf` artifacts).

## Steps

### 1. Browse and filter artifacts

1. Go to `/artifacts`, search by name keyword, or filter by the following conditions and click "Reset" to clear:
   - Artifact type: `LoRA Adapter` (`adapter`), `Fused Model` (`fused`), `Quantized Model` (`quantized`), `Merged Model` (`merged`), `Base Model Copy` (`base_copy`); the API also supports the `pruned` type;
   - Stage: `DEV`, `STAGING`, `PROD`;
   - Status: `registered`, `available`, `deprecated`, `deleted`;
   - Governance gaps: `Missing evaluation`, `Missing model card`, `Any missing`.
2. The list shows name, type, stage, status, source (`training`/`compression`/`import`), size, Base Model, evaluation (present/missing), model card (complete/to be completed), gate (promotable/to be completed), and creation time.
3. Row actions provide "Details" and "Promote to STAGING"/"Promote to PROD"; the promotion button is no longer shown at the `PROD` stage. The list supports auto refresh, pagination, and sorting.

### 2. View artifact details

The top of the details page shows stage and status badges, plus:

- **Governance panel**: shows whether governance gates are satisfied, current stage, evaluation and model card check results, and blockers (`releaseBlockers`); provides "Quick Evaluation" when evaluation is incomplete, and "Complete Model Card" when the model card is missing.
- **Artifact info**: type, source, Base Model, registered size, format, run mode (e.g. GPU/CPU/Dry-run), precision, creation time, and description.
- **Evaluation summary**: parses and displays score fields and key-value pairs such as `gatePassed` in `evalSummaryJson`; when there is no data, shows "No evaluation data".
- **Model Card**: see the next section.
- **Release gate**: shows evaluation score and pass status (or missing) and whether the Model Card is complete, and lists blocking reasons.
- **Public publication**: notes that the public card is a desensitized projection of the internal card, and only `PROD` artifacts can export public packages.
- **Operation records**: displays audit actions in reverse chronological order (common actions include `PROMOTE` stage promotion, `MODEL_CARD_UPDATE` Model Card update, `EVAL_SUMMARY_UPDATE` evaluation summary write-back), stage/status changes, actor, and time.
- **File list**: click "Verify storage" to re-fetch object storage files; files can be clicked to preview or "Download". Large artifacts (over 500MB) support "Async package download" when the file packaging service is available; if the registered size is greater than 0 but no files are found, a missing-file notice is shown.
- **Lineage**: shows parent artifact or source training job; independently imported artifacts are labeled "Independent import"; child artifacts and promotion history are currently placeholder notes, and actual change records are subject to "Operation records".

### 3. Stage promotion (DEV → STAGING → PROD)

1. Click "Promote to STAGING"/"Promote to PROD" in the list or details, and confirm in the confirmation dialog.
2. Stages can only advance one level at a time, with no rollback or skipping: `DEV → STAGING → PROD`.
3. Before promotion to `PROD`, the backend enforces release gate validation; if unsatisfied, it returns blocking reasons and refuses promotion:
   - The evaluation summary (`evalSummaryJson`) must exist, be valid JSON, contain a numeric `score`, and have `gatePassed=true`;
   - The Model Card must exist, be a valid JSON object, have `schemaVersion=1`, and have non-empty `intendedUse`, `outOfScope`, `trainingData`, `limitations`, and `license`; field length must not exceed 4000, and descriptive fields cannot be placeholder content such as "none/undecided/test".
4. After successful promotion to `PROD`, the artifact status is marked `available` and a `PROMOTE` audit record is written.

### 4. Author the internal Model Card

1. In the "Model Card" section of the details page, click "Edit" (`PROD` artifacts are read-only and do not show the edit button; the backend also rejects modifications).
2. Form mode supports selecting an artifact type template and clicking "Apply template" (fills blank fields only, does not overwrite existing content); the page shows required-field completion and fields to fill/example placeholders to replace in real time. Field help and examples are available beside fields; clicking an example fills it in.
3. Required fields are `intendedUse` (intended use), `outOfScope` (out of scope), `trainingData` (training data), `limitations` (limitations and risks), and `license` (license); optional fields include `ethicalConsiderations` (ethics and compliance notes) and `contact` (contact). The license field provides internal/public/custom selection controls.
4. Validation rules: required fields cannot be empty; descriptive fields cannot use placeholder words or example text; each field must not exceed 4000 characters. Validation failure locates the first erroneous field.
5. You can switch to "Advanced JSON" to edit the full JSON directly, then use "Apply JSON and return to form" to validate and populate the form; before saving you can view the "Live preview" on the right.
6. Click "Save Model Card" to submit; when there are unsaved changes, switching routes or closing the page prompts for confirmation. A successful save writes the `MODEL_CARD_UPDATE` audit record.

### 5. Public publication and export

Click "Public publication" at the top of the details page to open the public card dialog. The public card is a desensitized projection of the internal card; saving, preflight, approval, and export all target the public card itself.

1. **Confirm publication lane**: the top of the dialog shows "Fast lane" or "Standard publication lane" and the reason/warnings. The fast lane requires the artifact source to be a non-training compression chain derived from a public Base Model, a public calibration set, tenant policy enabling fast publication, and the base license permitting public release, etc.; otherwise the standard lane is used.
2. **Fill in the public card**:
   - Required: public model name (`publicName`), public version (`publicVersion`, default `v1.0.0`, upgradable by patch/minor/major), public license (`license`), Base Model repository ID (`baseModel`); recommended: `baseModelLicense` (one-click same as public license), languages (multi-select and custom BCP-47 codes such as `pt-BR`), `taskType`, `pipelineTag`, `intendedUse`, `outOfScope`, `trainingDataSummary`, `limitations`, `evaluationSummary`, public contact, etc.; you can also fill in tags, ethics notes, citation method, access type (`open`/`gated`), and whether commercial use is allowed.
   - Click "Generate draft from internal card" to generate a public draft from internal metadata; in the fast lane, a fast public card is generated (the draft brings in the base, license, compression parameters, and evaluation summary), which still needs to be completed according to actual business needs.
3. **Save and preflight**: click "Save public card" to persist; with unsaved changes, save before running "Public preflight". Preflight results list check items as `PASS`/`WARN`/`FAIL`; any `FAIL` blocks submission/export; any `WARN` requires checking "I have confirmed the preflight warnings" before submission or export.
4. **Standard flow**:
   - In status `draft` or `rejected`, you can "Submit for approval", entering `pending_approval`;
   - The approver (`TENANT_ADMIN`) can enter approval comments and "Approve" or "Reject"; rejection returns to `rejected`, and it can be resubmitted after modification;
   - When status is `approved`/`exported` and the artifact is in `PROD`, preflight passed, warnings confirmed, and there are no unsaved changes, you can select the export target (`huggingface`/`modelscope`) and "Export public package"; after successful export the status becomes `exported`, the dialog shows the generated `README.md` with copy/download support, and a publication snapshot is recorded;
   - In `exported` status you can click "Mark as published", changing status to `published`.
5. **Fast publication**: the "Fast publish" button appears only when the publication lane is judged `eligible`. You must first check "I confirm no internal data is used, no internal information is included, and the base license permits derivative release"; the system automatically approves and exports per tenant policy; if tenant policy requires manual approval, it prompts and enters the pending approval flow.
6. **Version history**: the right side lists public card versions, published versions, status, and actor; you can "Compare with latest version" to view field diffs, or roll back to a historical version (re-approval is required after rollback).

## Field Reference

| Field | Description | Required | Default |
|---|---|---|---|
| `artifactType` | `adapter`/`fused`/`quantized`/`pruned`/`merged`/`base_copy` | Generated by source | None |
| `sourceType` | `training`/`compression`/`import` | Generated by source | None |
| `stage` | `DEV`/`STAGING`/`PROD`, can only be promoted level by level | Yes | `DEV` |
| `status` | `registered`/`available`/`deprecated`/`deleted` | Yes | `registered` |
| `releaseReady` | Whether the release gate is satisfied (evaluation passed and Model Card complete) | Computed by backend | `false` |
| `evalSummaryJson` | Evaluation write-back summary, including `score`, `gatePassed`, `evalSetId`, `metrics` | Required for promotion to PROD | Empty |
| Model Card fields such as `intendedUse` | Intended use, out of scope, training data, limitations and risks, license | Yes | Empty |
| `publicName` | Public model name | Yes | Empty |
| `publicVersion` | Public version (semantic version, used for version history and publication) | No | `v1.0.0` |
| `license` / `baseModel` | Public license / Base Model repository ID | Yes | Empty |
| `publicationStatus` | `draft`/`pending_approval`/`approved`/`rejected`/`exported`/`published` | Maintained by system | `draft` |
| Export target | `huggingface` or `modelscope` (from platform template list) | Required when exporting | `huggingface` |

## Verify Result

1. After successful promotion, the stage badge updates in the artifact list and details, and the operation records show `PROMOTE` and `from → to`.
2. After saving the Model Card, "Model Card" in the governance panel becomes "Complete", and the release gate no longer reports related blockers; the operation records show `MODEL_CARD_UPDATE`.
3. After completing an evaluation and passing the gate, the evaluation summary shows the score and `gatePassed`, and the artifact can be promoted to `PROD`; the operation records show `EVAL_SUMMARY_UPDATE`.
4. After successfully exporting a public package, the public card dialog shows status `exported` and the `README.md` content, which can be copied/downloaded; it can further be marked as `published`.
5. "File list" on the details page can list, preview, and download artifact files; when objects are missing, a missing notice is shown.

## FAQ

- **Promotion to `PROD` is rejected**: Check blockers in the governance panel and release gate. Common causes are missing evaluation summary or `gatePassed=false`, Model Card not filled in, or fields empty/placeholder content/exceeding 4000 characters.
- **No "Edit" button for Model Card**: The artifact is already in `PROD` and the Model Card is read-only; if changes are needed, complete them in `DEV`/`STAGING` before promotion.
- **Public preflight fails or the submit button is unavailable**: Save the public card and re-run preflight first; with `WARN`, confirm warnings; with `FAIL`, fix before submitting. Non-`PROD` artifacts cannot export public packages.
- **"Fast publish" is not visible**: The artifact does not meet fast-lane conditions; the page lists standard-lane reasons (such as non-public base, non-compression source, tenant fast publication not enabled, etc.); you can use the standard public card approval flow.
- **Artifact files missing**: Registered size is greater than 0 but object storage has no files; it may be a dry-run/test artifact, incomplete upload, or cleaned-up objects; click "Verify storage" to retry and check object storage and compression/training job artifacts.
- **Cannot be used for inference or compression**: Check artifact type and format, whether the Base Model matches, and whether status is `available` (some actions require non-`adapter`/non-`gguf`).

## Related Documents

- [Training](./05-training.en.md) · [Evaluation](./08-evaluation.en.md) · [Inference and OpenAI Access](./07-inference-and-openai.en.md) · [Model Compression](./09-model-compression.en.md)
- Model Card and Release Gate Design (Chinese)
- Public Model Card and Export MC-P1 (Chinese)
- Public Publication Fast Lane P0 (Chinese)
- Model Service Client Contract
- [Platform Troubleshooting](../ref/troubleshooting.en.md)
