# Troubleshooting

[English](./17-troubleshooting.en.md) | [简体中文](./17-troubleshooting.md)

> Audience: all platform users; deployment/startup issues should be handed off to administrators or operations
> Prerequisites: able to log in to the platform normally; if you cannot log in or the page as a whole is inaccessible, check the Deployment FAQ first
> Verified version: current repository implementation (user guide, frontend page behavior, `../ref/troubleshooting.md`, `../ref/deployment-faq/`)

## Overview

This chapter organizes quick diagnosis and handling entry points for the most common issues by "user-side symptom", helping you decide whether to self-check within the page first, contact the tenant administrator, or hand off to platform operations. Full root causes, commands, and operations-level remediation steps are not repeated here; consult them through the links in each item:

- Common platform issues and troubleshooting commands: [Platform Troubleshooting](../ref/troubleshooting.md)
- Deployment, installation, startup, network, and dependency issues: [Deployment FAQ](../ref/deployment-faq/README.md)

## Entry Points

- Global: top-right notifications/messages, sidebar "Settings" (account security, theme, language, assistant model), admin panel (platform/tenant administrator).
- Task pages: training details "Status Events / Detailed Logs / Checkpoints", inference service details "Error Information / Logs", image generation task preview "Failure Reason", compression plan/job details, pipeline details "Preflight / Stages / Logs".
- Resources and governance: `/gpu` (resources, leases and queue, events), admin panel "Playground Audit" `/admin/model-audit`, "Audit Log".
- User guide (by feature chapter): User Manual.

## Steps

When encountering an issue, self-check in the following order to significantly reduce ineffective troubleshooting:

1. **Confirm the scope**: Is only you/your current tenant affected, or all users/all pages? For a single-page issue, check that page's error message and the browser console first; if the whole site is inaccessible or there are many 503/network errors, hand off first to administrators to check the gateway and backend services (see [Deployment FAQ](../ref/deployment-faq/README.md) and [Troubleshooting](../ref/troubleshooting.md)).
2. **Record the scene**: Page/route, operation time, target object ID (job/endpoint/artifact/session, etc.), error code and error message, `traceId` (visible in error messages or the debug console network timeline), request status in browser developer tools; **do not** capture passwords, Tokens, API Keys, database connection strings, or sensitive internal network information.
3. **Check prerequisite resource states**: Whether the base model is "Available", whether the dataset is "Available", whether the artifact is `available` and satisfies evaluation/Model Card gates, whether the inference endpoint is `running` or cold, whether image generation has online workers and queue capacity, whether the GPU is occupied by other jobs, whether pipeline preflight is `BLOCK`.
4. **Try in-page recovery**: Click refresh/retry; check whether filter conditions hide results; "Wake" a cold endpoint first; for failed training, use "Retry / Resume / Revive" per the state machine; failed image generation tasks can be "Retried"; before cancelling a long-stuck job, first confirm whether it can be cancelled.
5. **Determine ownership**: For permission/role/tenant configuration issues, contact the tenant administrator or platform administrator; for model pulling, GPU, Worker offline, insufficient disk/memory, and deployment environment variable issues, contact platform operations; for external model/API Key issues, first verify configuration and connectivity.
6. **Hand off and follow up**: Organize information according to the "What to provide before asking" checklist, attach relevant document links and error codes; after the fix, confirm recovery according to the "Verify Result" section of the corresponding chapter.

## Field Reference

Quick index categorized by user-side symptom:

| Symptom Category | Typical Manifestation | First Handling Entry Point | Further Reading |
|---|---|---|---|
| Login/account and session | Frequent requests to log in again, 401, old sessions invalidated after password change, 403 no permission, cannot access other pages on first login | Log in again; confirm whether the account is disabled/password changed/role changed; administrators check role permissions and the permission switch | Troubleshooting "Logged out / Frequent login prompts"; [Deployment FAQ 08 Security and Access](../ref/deployment-faq/08-security-access.md); [Getting Started](./01-getting-started.md) |
| Whole-page/API outage | List "Data load failed", gateway 500, network error, blank page | Retry later; if services were just rebuilt or the whole site is down, hand off to administrators to check gateway and backend instances | Troubleshooting 1.1/1.2; [Deployment FAQ 07 Runtime and Recovery](../ref/deployment-faq/07-runtime-recovery.md) |
| Base Model | Stuck in "Registered", pull failed/paused/stuck, insufficient disk, source unreachable, Token invalid | "Base Model" details/pull task logs, pre-pull size and target node disk hints, source and Token settings | [Base Models](./03-base-models.md); Troubleshooting image/pull chapters; [Deployment FAQ 09 Platform Features](../ref/deployment-faq/09-platform-features.md) |
| Dataset | Import failed, validation failed, format unsupported, training reports "referenced dataset unavailable" | "Dataset" version details/preview/validation, confirm `available` and Alpaca/ShareGPT fields (such as Alpaca `instruction`/`input`/`output`) | [Datasets](./04-datasets.md); Troubleshooting dataset import chapter; [Deployment FAQ 09](../ref/deployment-faq/09-platform-features.md) |
| Training | Always queued, CPU training too slow, failed/OOM, abnormal Loss, node offline, pause/resume failed | Training details "Status Events / Detailed Logs / Checkpoints / Artifacts", check base and dataset availability, whether CPU jobs mistakenly use large datasets, whether GPU lease is waiting | [Training](./05-training.md); Troubleshooting training/node offline chapters; [Deployment FAQ 03 Disk and Resources](../ref/deployment-faq/03-disk-resources.md) |
| Artifacts and Model Card | Cannot promote to `STAGING`/`PROD`, release gate failed, public preflight/approval stuck, files missing | Artifact details "Release Gate / Model Card / Evaluation Summary / File List", fill in evaluation gates or required card fields according to blockers | [Model Artifacts](./06-model-artifacts.md); Troubleshooting; [Deployment FAQ 09](../ref/deployment-faq/09-platform-features.md) |
| Inference service/Model Playground | Endpoint `failed`, `cold` request rejected, GPU out of memory, chat unresponsive, platform session 403/42901, endpoint API Key 401 | "Inference Service" details error information/logs/wake/release GPU memory; `/gpu` release model GPU memory; model playground quota and permissions | [Inference and OpenAI Access](./07-inference-and-openai.md), [Model Playground](./16-model-playground.md); Troubleshooting "Wake", "GPU Memory", "vLLM" chapters; [Deployment FAQ 09.4](../ref/deployment-faq/09-platform-features.md) |
| Model Evaluation | Score is 0, gate not passed, golden set unavailable, evaluation task failed | "Model Evaluation" task results, golden set format and scoring method (`exact`/`contains`) and thresholds | [Model Evaluation](./08-evaluation.md); User Manual |
| Model Compression | Compression queue waiting/failed, OOM/insufficient memory, calibration dataset validation failed, quality gate failed, artifact cleanup/reference blocked | Compression plan/job details, preflight, quality center and gates; GPU lease and GPU memory; cleanup preview and reference check | [Model Compression](./09-model-compression.md); Troubleshooting; Compression Calibration Dataset |
| Training & Inference Pipeline | Preflight `BLOCK`, run stuck in `QUEUED`/stage failed, approval stuck, abnormal budget, template/trigger not effective | `/pipeline` unified preflight details, run details stages/logs, approval and cost center | [Pipelines](./10-pipelines.md); [Pipeline Preflight](../ref/pipeline-preflight.md); [Pipeline Operations Runbook](../ref/pipeline-operations-runbook.md) |
| Chat App | Voice/image capabilities unavailable, session stuck in "Replying", image not appearing, translation/read-aloud failed, external model error | Session header capability hints/retry, refresh image status, Speech Center and model configuration, check capability probing and hosting status | [Chat App](./11-chat.md); Troubleshooting "Chat session stuck in Replying" "Speech worker"; User Manual |
| Speech Center | ASR/TTS service unavailable, automatic recognition slow or empty result, voice unavailable, missing history | Speech Center capability status and retry; check whether the speech service is enabled, audio format/duration and language | [Speech Center](./12-speech.md); Troubleshooting speech chapter; [Deployment FAQ 04 Configuration and Startup](../ref/deployment-faq/04-config-startup.md) |
| Translation | Direction unavailable, translation slow/always queued, possible quality degradation, feedback failed, service not ready | Translation page route/details/fallback chain; switch direct/mode or cancel and retry; contact administrators to check translation worker and GPU | [Translation](./13-translation.md); Translation Service Runbook; Troubleshooting translation chapter |
| Image Generation | No base model/variant, resolution unsupported, queue full, `GPU_OOM`/`MEMORY_INSUFFICIENT`, `IMAGE_NSFW_BLOCKED`, LoRA error, CPU fallback | Task preview failure reason, top-of-page queue and "Release Model GPU Memory", `/gpu` leases and task context, switch to a smaller model/resolution | [Image Generation](./14-image-generation.md); Troubleshooting image generation/memory/lease chapters; [Deployment FAQ 09.7](../ref/deployment-faq/09-platform-features.md) |
| Assistant | Model not configured, cannot save API Key, 403, `LLM_ERROR`, no references, streaming interrupted | Panel gear / "Settings → Assistant Model", model connectivity test, role permissions, knowledge base entries | [Assistant](./15-assistant.md); Troubleshooting; [Deployment FAQ 08](../ref/deployment-faq/08-security-access.md) |
| GPU resources and leases | Job waiting for GPU, lease `QUEUED`, unmanaged GPU memory displayed, `ORPHANED`/release unconfirmed, model residency not released | `/gpu?section=leases` leases and queue, task context, release GPU memory/cancel queued/confirm cleanup; imagegen page release model GPU memory | GPU Resources; Troubleshooting GPU/lease chapters; GPU Governor Lifecycle |
| File preview/download | File cannot be opened, format unsupported, large file slow to load, download failed | File preview dialog, format support matrix, object storage/permission check | File Preview Format Matrix; Troubleshooting; [Deployment FAQ 05 Dependencies](../ref/deployment-faq/05-dependencies.md) |
| Deployment/startup/network (administrators/operations) | Missing required variable, port conflict, container cannot start, dependency unhealthy, timezone/offline/multi-architecture issues | Consult Deployment FAQ and Quickstart by symptom; do not leak secrets in logs/questions | [Deployment FAQ](../ref/deployment-faq/README.md) (including [01 Environment](../ref/deployment-faq/01-environment.md), [02 Network and Registry Mirrors](../ref/deployment-faq/02-network-registry.md), [04 Configuration and Startup](../ref/deployment-faq/04-config-startup.md), [05 Dependencies](../ref/deployment-faq/05-dependencies.md), [06 Build and Images](../ref/deployment-faq/06-build-images.md), [07 Runtime and Recovery](../ref/deployment-faq/07-runtime-recovery.md)); [Troubleshooting](../ref/troubleshooting.md) |

Ownership of common error codes/messages:

| Error Code / Message | Common Cause | Handling Entry Point |
|---|---|---|
| `401` / `40100` Unauthenticated | Login expired, invalid Token, invalid endpoint API Key (depending on channel) | Re-login to platform session; verify `X-API-Key` for endpoint calls; see Troubleshooting "Logged out" |
| `403` / `40300` Forbidden | Insufficient role permissions (such as `assistant:call`, `inference:read`), endpoint API Key has no access to the model | Contact administrators to grant permissions in role permissions/API Key configuration; [Model Playground](./16-model-playground.md) |
| `42901` Model playground quota exhausted | Platform session/platform image generation reached daily request, image, Token, or GPU-second quota | Wait for next-day reset, administrators adjust quota, or external systems switch to endpoint/tenant inference API Key |
| `42900` / `IMAGEGEN_QUEUE_FULL` | Image generation queue reached its limit | Wait for existing tasks to complete or cancel queued tasks; [Image Generation](./14-image-generation.md) |
| `42206` / `IMAGEGEN_NO_CAPABLE_WORKER` | Online worker does not support the selected size/LoRA/sampler/reference image | Adjust parameters or wait for a compatible worker to come online; contact operations to check worker capabilities |
| `40909` / `IMAGEGEN_WORKER_BUSY` | Attempting to release GPU memory of a worker that is generating a task | Wait for the task to finish and retry release; do not interrupt a normal generation task |
| `40906` / `ARTIFACT_RELEASE_GATE_FAILED` | Artifact promotion to `PROD` lacks an evaluation that passed gates or a complete Model Card | Complete evaluation and Model Card in artifact details |
| `GPU_OOM` / `MEMORY_INSUFFICIENT` | Insufficient GPU memory or insufficient node host/cgroup memory | Release resident models, stop heavy loads, reduce model/resolution/steps; contact operations to check node resources |
| `MODEL_NOT_CONFIGURED` / `LLM_ERROR` | Assistant model not configured or upstream call failed | Fill in information in model configuration and test connectivity; check upstream service |
| `MODEL_NOT_READY` / `QUEUE_TIMEOUT` (translation) | Translation service initializing or concurrent queue timeout | Retry later/cancel and retry; contact operations to check `translation-service`/`translation-llm-worker` |

## Verify Result

- After operating according to the handling entry point, the symptom disappears: the page loads, the task enters the expected state (such as `running`/`succeeded`), and the error message no longer appears.
- If task processing is involved: training job status/logs keep advancing or reach a terminal state; the inference endpoint returns to `running` or wakes successfully; image generation tasks return to an executable state or successfully generate an image; pipeline stages continue to advance.
- If permissions/configuration are involved: the feature is available after reopening the page or logging in again; administrator connectivity tests/audit logs show the expected result.
- If still not recovered, you have organized the symptom, ID, error code, `traceId`, and reproduction steps and can submit them to the corresponding administrator/operations according to step 5.

## FAQ

- **Who should I contact first?** For single-feature configuration/permission issues, contact the tenant administrator first; for cross-tenant/platform configuration (model services, GPU policies, system settings), contact the platform administrator; for containers, nodes, databases, object storage, network, and deployment variables, contact platform operations.
- **How do I determine whether it is a platform issue or a usage issue?** Check whether only a specific task/parameter fails: for example, only image tasks exceeding the worker's maximum side length fail, only artifacts missing gates cannot be promoted, or only an assistant without a configured model cannot answer. These are usually usage prerequisites; if multiple unrelated operations on the same page fail simultaneously or APIs generally return 5xx, hand off to operations first.
- **What if the error contains sensitive information?** Before submitting, remove Tokens, passwords, API Keys, internal IPs, database connection strings, and object storage keys; scripts generated by the debug console contain only example variables—do not fill in real credentials before uploading.
- **There are many operations chapters; where should I start?** For deployment/startup issues, start with the category navigation and error message index in the [Deployment FAQ README](../ref/deployment-faq/README.md); for common runtime issues, search [Troubleshooting](../ref/troubleshooting.md) by symptom title; for specific feature operations, return to the corresponding user guide chapter.
- **Do I need to roll back or confirm after a fix?** For operations involving pipelines/compression/publication/model switching, follow the rollback/verification steps in the corresponding chapter and Runbook; do not directly delete audit records, sessions, or running jobs.

## Related Documents

- [Platform Troubleshooting (Full Operations Manual)](../ref/troubleshooting.md)
- [Deployment FAQ](../ref/deployment-faq/README.md)
- OpenMaas User Manual
- [Deployment Environment Variables Specification](../ref/deploy-env.md)
- [Pipeline Operations Runbook](../ref/pipeline-operations-runbook.md)
- Translation Service Runbook and Rollback
- File Preview Format Matrix
- [Deployment Timezone Guide](../ref/deployment-timezone.md)
