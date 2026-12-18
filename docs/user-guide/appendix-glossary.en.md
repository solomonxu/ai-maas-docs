# Glossary

[English](./appendix-glossary.en.md) | [简体中文](./appendix-glossary.md)

> Audience: all platform users, ML engineers, tenant/platform administrators
> Prerequisites: none
> Verified version: current repository implementation and the chapters of the User Guide; this table is a reading aid, and specific behavior is subject to the corresponding chapter and source code

## Overview

This appendix summarizes terms for products, model assets, inference, pipelines, compression, resource governance, and application capabilities that frequently appear in the OpenMaas User Guide. Terms are grouped by domain to make it easy to locate them from the task chain or page features.

Terminology follows the documentation specification consistently: Base Model / 基座模型, Dataset / 数据集, Artifact / 模型制品, Inference Endpoint / 推理端点, Inference Route / 推理路由, Tenant / 租户, Pipeline / 训推流水线, Runtime Worker / 运行时 Worker, Model Card / Model Card. Code, commands, environment variables, API paths, and state values remain unchanged.

## Entry Points

This page has no standalone menu entry; it is an appendix reachable from the User Guide table of contents or the bottom of each chapter. Related chapters include [Model Playground](./16-model-playground.md), [Inference and OpenAI Access](./07-inference-and-openai.md), [Model Compression](./09-model-compression.md), and [Pipelines](./10-pipelines.md).

## Steps

1. When encountering an abbreviation or state value while reading a chapter, return to this page and look it up in the table for the corresponding domain.
2. When specific operation steps are needed, click the relevant chapter link in the glossary table to enter the main text.
3. When troubleshooting or deployment details are needed, go to [Troubleshooting](./17-troubleshooting.md), [Platform Troubleshooting](../ref/troubleshooting.md), and [Deployment FAQ](../ref/deployment-faq/README.md).

## Field Reference

### Platform and Account

| Term | English/Abbreviation | Description |
|---|---|---|
| OpenMaas | — | The private large-model fine-tuning, inference, and governance platform of this repository; accessed uniformly through the gateway |
| 租户 (Tenant) | Tenant | Resource and data isolation unit; APIs carry `X-Tenant-Id`, data rows contain `tenant_id`, with fail-safe enforcement by interceptors and RLS; the default tenant `0` is also used for system default configuration |
| 平台管理员 / 租户管理员 (Platform Administrator / Tenant Administrator) | PLATFORM_ADMIN / TENANT_ADMIN | Admin panel roles; platform administrators can operate across tenants and configure designated tenant 0, while tenant administrators are usually limited to their own tenant |
| Role and permission matrix | RBAC / Permission | Roles are authorized by "module × action"; when permission interception is enabled, `@RequirePermission` is checked, and platform administrators are always allowed; modules include `training`, `inference`, `gpu`, `quota`, `dataset`, `assistant`, etc. |
| Audit Log | Audit Log | Records administrative operations and key task/playground events; available in the admin panel "Audit Log" and "Playground Audit" |
| Gateway | Gateway | Unified entry point (default `http://localhost:18080`), responsible for REST/WS routing, JWT authentication, session refresh, and rate limiting |
| Unified response body | `Result<T>` | REST uniformly returns `{code, message, data, traceId?}`; `boxed Long` IDs are serialized as strings, while pagination `page/size/total` remain numeric |
| Optional Application Plane | App Plane | Applications such as speech and Chat App are disabled by default and enabled via compose profile/Helm switches; disabling them does not affect the core, and data is retained by default |

### Model Assets, Training, and Artifacts

| Term | English/Abbreviation | Description |
|---|---|---|
| 基座模型 (Base Model) | Base Model | Model weights and metadata not fine-tuned by the platform; registered/pulled from HuggingFace/ModelScope or local; states include Registered, Available, Offline, Deprecated |
| 模型变体 (Model Variant) | Variant | A deployable weight unit under a base model (e.g., differing in precision/file organization); inference and image generation require a schedulable variant |
| Pull Task | Pull Task | Task that downloads base weights from a source to object storage; can specify a puller and disk estimate, and supports pause/resume/retry |
| Dataset | Dataset | Registered, uploaded, or imported training/evaluation data; includes task type, format, sample count, and status; training requires the dataset to be available |
| Dataset Version | Dataset Version | Different import/upload versions of the same dataset; can be previewed, validated, and used for training/compression calibration |
| Training Job | Training Job | Task that performs fine-tuning based on "available base + available dataset"; states include `pending`, `queued`, `running`, `paused`, `succeeded`, `failed`, `abandoned`, `cancelled` |
| Recipe | Recipe / Trainer | Defines training method, backend, precision, and hyperparameter capabilities; hyperparameter forms and runtime selection are generated from the recipe when creating a job |
| LoRA / Adapter | LoRA / Adapter | Lightweight fine-tuning output that trains only low-rank adapters and must be loaded together with the base model; has an association with the base model |
| Full Fine-tune | Full Fine-tune | Updates all model weights; high resource cost but high performance ceiling; choose in comparison with LoRA/QLoRA |
| Checkpoint | Checkpoint | Intermediate weights and state saved during training; used for pause/resume and checkpoint recovery |
| Artifact | Artifact | Model output produced by training, compression, or import; types include `adapter`, `fused`, `quantized`, `merged`, `base_copy`, `pruned`; states include `registered`, `available`, `deprecated`, `deleted` |
| Artifact Stage | Stage | Artifact promotion path `DEV → STAGING → PROD`, forward-only; promotion to `PROD` requires passing the release gate |
| Evaluation / Golden Set | Evaluation / Golden Set | Use evaluation tasks to score artifacts/endpoints against a golden set; scoring methods such as `exact`, `contains`; results are written back to the artifact evaluation summary |
| Model Card | Model Card | Description card covering model purpose, out-of-scope use, training data, limitations, licenses, etc.; `schemaVersion=1`, one of the required gates for artifact promotion to `PROD` |
| Public Publication | Public Publication | Public Model Card export and approval workflow; states include `draft`, `pending_approval`, `approved`, `rejected`, `exported`, `published`; supports version diff/rollback and platform templates |

### Inference and Service Access

| Term | English/Abbreviation | Description |
|---|---|---|
| Inference Endpoint | Inference Endpoint | Deploys a base model and optional LoRA as a callable inference service; runtime supports multiple engines (such as vLLM, transformers, Ollama, TGI); states include `creating`, `deploying`, `running`, `degraded`, `stopping`, `stopped`, `failed`, `upgrading` |
| Inference Route | Inference Route | Splits traffic between stable and canary endpoints by weight (0–100), supporting session sticky, quality sampling, and manual rollback; states include `draft`, `canary`, `production`, `rolled_back` |
| Inference Model Alias | Inference Model Alias | Mapping from logical model names in the OpenAI-compatible entry point to endpoints; target type is `endpoint` or `route`, can be enabled/disabled; used by `/v1/chat/completions`, `/v1/models` |
| Endpoint API Key | Endpoint API Key | Call key for a single inference endpoint; plaintext is returned only once on creation/rotation; used for `X-API-Key` (or Bearer) on `/api/v1/inference/chat`; endpoints can also be configured as temporarily keyless |
| Inference API Key | Inference API Key | Tenant-level OpenAI-compatible entry key; stored as hash, can restrict `allowedModels` and expiration time, plaintext returned only once on creation/rotation; used for `/v1/models`, `/v1/chat/completions` |
| OpenAI Compatible API | OpenAI Compatible API | `/v1/models` and `/v1/chat/completions`; uses tenant-level inference API Key, request `model` is an enabled alias; route mode can use `X-MaaS-Session-Id`/`user` for stickiness |
| Platform Session | Platform Session | Login session for in-platform playground calls: JWT + `inference:read`, calls `/api/v1/inference/console/chat`, no endpoint API Key required; subject to daily playground quota and writes playground audit |
| Model Services | Model Services | `GET /api/v1/model-services` aggregates inference endpoints, image queues, and speech services, outputting unified metadata such as capabilities, status, constraints, and parameter defaults |
| Playground | Playground | `/playground` unified entry point: service catalog, service details, Chat/media generation/speech clients, API debug console, playground quota, and audit |
| Cold Endpoint | Cold | Display state when an inference endpoint enters `stopped` after unloading GPU memory due to idleness; configuration is retained and can be woken to recover; requests before wake return a not-ready error |
| Wake / Release GPU Memory | Wake / Release | Waking a cold endpoint triggers asynchronous loading (`creating → running`); releasing GPU memory stops the runtime and returns GPU memory, retains the record, and allows waking again |

### GPU Resource Governance and QoS

| Term | English/Abbreviation | Description |
|---|---|---|
| GPU Lease | GPU Lease | Source of truth for GPU memory budget managed by GPU Governor; used for admission, queuing, and ownership; states include `QUEUED`, `RESERVED`, `RUNNING`, `RELEASING`, `RELEASED`, `ORPHANED`, `EXPIRED`, `CANCELLED` |
| Lease Type | Lease Type | `TASK` (short task, released on completion), `RESIDENCY` (held during model residency, released on idle/switch/manual unload), `WORKER_BASE` (process base lease covering CUDA context, etc.) |
| Actual / Unmanaged | Actual / Unmanaged | The difference between the device's actual used GPU memory and the portion "not covered by active leases"; unmanaged triggers alarms only and does not auto-kill, and can be reconciled by zeroing device allowance |
| QoS | Quality of Service | Soft governance signal for mixed workloads: interactive tasks register demand, and batch tasks yield compute at safe points; does not replace GPU memory leases |
| Interactive Demand | Interactive Demand | Priority/deadline intent registered by interactive tasks (such as translation, inference, image generation, etc.), with TTL and heartbeat; only affects yield order and does not grant GPU memory |
| Yield | Yield | Batch tasks (such as imagegen) pause at safe points like sampling steps to yield the GPU and resume later; not a cancellation, and subject to yield cap/budget/cooldown constraints |
| Fallback | Fallback | Tasks switch to an alternate path on timeout or resource shortage (for example, a translation async job switches to the CPU engine after a 30-second GPU deadline), which may have different quality from the original mode |
| Reservation / Break-glass | Reservation / Break-glass | Administrators pre-authorize a static GPU memory quota; break-glass is an administrator time-limited window (default at most 15 minutes) that still validates actual free memory and writes an audit record |

### Training & Inference Pipelines, Compression, and Publication

| Term | English/Abbreviation | Description |
|---|---|---|
| Pipeline | Pipeline | Staged automated flow orchestrating base models, datasets, training, artifacts, inference, and evaluation; `/pipeline` provides unified preflight and run management |
| Preflight | Preflight | Checks environment, license, base model, dataset, training, artifacts/evaluation, inference, and access conditions before submission; conclusions are `PASS`, `WARN` (prompt, may continue), `BLOCK` (start prohibited) |
| Pipeline Stage | Stage | Stage keys include `BASE_MODEL`, `DATASET`, `TRAINING`, `ARTIFACT`, `INFERENCE`, `EVALUATION`; stage states include `PENDING`, `RUNNING`, `SUCCEEDED`, `FAILED`, `SKIPPED`, `CANCELLED` |
| Run Status | Run Status | `DRAFT → PREFLIGHTED → QUEUED → RUNNING → SUCCEEDED / FAILED / CANCELLED`; failures can be retried, with support for templates, triggers, approvals, and cost center |
| Model Compression | Model Compression | Quantization/pruning/format conversion of models to reduce size and inference cost; outputs still enter evaluation, gates, and publication flow as artifacts |
| Compression Plan | Compression Plan | Compression flow orchestrated in lists/wizards/free canvas; supports templates, cloning, node input binding, conditional edges, preflight, and executor |
| Compression Job | Compression Job | Single compression execution; states include `pending`, `queued`, `running`, `succeeded`, `failed`, `cancelled`; can be run by an independent executor |
| Method | Method | Common methods include GGUF conversion, GPTQ, AWQ, SparseGPT pruning, etc.; different methods have different hardware/resource and quality requirements |
| Calibration Dataset | Calibration Dataset | Calibration data used for compression (especially AWQ/GPTQ/pruning), independent of the training set and evaluation golden set |
| Evidence / Gate | Evidence / Gate | Compression outputs bind evaluation/safety/manual sampling evidence and gate results; publication references immutable digests and targets and cannot bypass gates |
| Canary / Rollback | Canary / Rollback | Controlled promotion/rollback flow for compression outputs; supports automatic or manual rollback, quality gates, approval, and sign-off records |

### Application Capabilities

| Term | English/Abbreviation | Description |
|---|---|---|
| 元境对话 (Chat App) | Chat App | Multimodal chat demo application (App Plane optional); supports text, voice, image cards, translation, hosting, and external model configuration; session messages are split into turns `turn` and media sub-tasks `media_job`, with server-side state authoritative |
| Speech Center | Speech Center | `/speech` speech application entry point: ASR file transcription and TTS text synthesis; file-based asynchronous tasks, supporting multiple languages and voices, history, playback, and download |
| ASR / TTS | Automatic Speech Recognition / Text To Speech | Convert audio to text and text to audio respectively; speech capabilities are registered by language catalog and marked Available/Evaluating/Unavailable |
| Translation Route | Direct / Pivot / Identity | Routing for translation directions: direct, pivot through English (`source → en → target`), or same language requiring no translation; pivot results are marked with quality risk |
| Translation Mode | fast / standard / high / auto | Quality and resource tiers: `auto` prefers standard; `fast`/`standard`/`high` correspond to different models and resources, and fallback is allowed on failure where permitted |
| Glossary Profile | Glossary Profile | Translation terminology/proper noun constraint configuration (profile), such as all/general/business/cultural heritage/automotive/dance/Korean culture; can be selected by ID in requests |
| Translation Job | Translation Job | Asynchronous translation job submitted for long text or non-fast modes; states include `QUEUED`, `WAITING_GPU`, `RUNNING`, `FALLBACK`, `SUCCEEDED`, `FAILED`, `CANCELLED`; defaults to degrading to CPU after a 30-second GPU timeout |
| ImageGen Task | ImageGen Task | Asynchronous text-to-image task; states include `queued`, `leased`, `loading`, `running`, `postprocessing`, `succeeded`, `failed`, `cancelled`; single worker executes serially |
| Generation Reference / Subject | Generation Reference / Subject | A single reference image participating as a generation condition in image generation; currently only subject semantics are supported, not multiple images/weights/mask/ControlNet/exact pose |
| Source Comparison | Source Comparison | Source image or captured copy used only for comparison display, not participating in image generation; can be compared with the final image in preview |
| Snapshot | Snapshot | Intermediate image captured during image generation sampling, disabled by default; marked "not final result", can be viewed individually and subject to a count limit |
| Seed / CFG Scale / Scheduler | Seed / CFG Scale / Scheduler | Image generation parameters: seed controls reproducibility, CFG controls prompt constraint strength, scheduler determines sampling algorithm (Qwen fixes FlowMatch) |
| NSFW Policy | NSFW Policy | Global content safety switch for image generation (platform setting `imagegen.nsfw.enabled`); when enabled, the classifier blocks content and returns a block, and fails closed if the classifier is missing |
| Assistant | Assistant | Site-wide floating online assistant: multi-turn conversation, SSE streaming replies, Markdown, history, copy/export, page-context awareness, knowledge base retrieval, and model configuration |
| Knowledge Base / References | Knowledge Base / References | Platform knowledge entries retrieved by the assistant (matched by language/module/keywords, falling back to `zh-CN` when the language is missing); references are shown below the message when matched |
| SSE | Server-Sent Events | Server-to-client one-way streaming events: assistant conversation uses `meta/delta/done/error`; playground and inference conversation use OpenAI-style SSE chunks |

## Verify Result

- When encountering a term on a specific page or document, you can use this table to confirm its definition, common state values, and related chapters.
- If the glossary conflicts with the main text, the corresponding feature chapter, protocol document, and current repository code prevail, and this table should be updated accordingly.

## FAQ

- **What is the difference between "Base Model" and "Artifact"?** A base model is the original weights registered/pulled by the platform; an artifact is the output produced by training, compression, or import (such as a LoRA adapter or quantized model) and can be used for inference, evaluation, and publication.
- **What is the difference between "Inference Route" and "Model Alias"?** A route distributes traffic to stable/canary endpoints by weight and supports session stickiness; an alias is a logical name in the OpenAI-compatible entry point that points to an endpoint or a route.
- **What is the difference between "Endpoint API Key" and "Inference API Key"?** The former belongs to a single inference endpoint and is used for `/api/v1/inference/chat`; the latter belongs to a tenant and is used for the OpenAI-compatible entry point `/v1/*`, accessed by model alias.
- **What is the difference between "GPU Lease" and "QoS demand"?** A lease is a hard GPU memory constraint and admission basis; demand is a soft signal for interactive priority that only governs compute yielding, does not grant GPU memory, and cannot prevent OOM.
- **What is the relationship between "Model Card" and "Public Publication"?** A Model Card is a description of an artifact and part of the `PROD` promotion gate; public publication is the governance flow built on it for public preflight, approval, export, and state transitions.

## Related Documents

- [OpenMaas User Guide Table of Contents](./README.md)
- OpenMaas User Manual
- [Database and Domain Model](../DB_SCHEMA_PLAN.md)
- Service and Runtime Naming Convention
- Documentation Bilingual Policy
- [Platform Troubleshooting](../ref/troubleshooting.md)
- [Deployment FAQ](../ref/deployment-faq/README.md)
