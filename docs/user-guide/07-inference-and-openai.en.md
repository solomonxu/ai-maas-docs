# Inference and OpenAI Access

[English](./07-inference-and-openai.en.md) | [简体中文](./07-inference-and-openai.md)

> Intended audience: Algorithm engineers, application integration developers, and tenant operators
> Prerequisites: A usable Base Model (and optionally available model Artifacts); an online inference Worker and GPU resources (or a `dry-run` device for integration debugging); OpenAI `/v1` access also requires a tenant-level inference API Key and model alias
> Verified version: Current OpenMaas mainline version (refer to what the console actually displays)

## Overview

An Inference Endpoint consists of "Base Model + optional model Artifacts such as LoRA/merged/quantized", loaded by an inference Worker to provide OpenAI-compatible services. The console covers endpoint creation, start/stop/wake/release, GPU memory and context parameters, LoRA loading/switching/unloading, chat debugging, request statistics and logs, and version history; it also provides:

- A platform-oriented inference chat page (platform JWT + endpoint API Key);
- A standalone OpenAI-compatible `/v1` entry (tenant-level inference API Key + model alias, supporting streaming SSE and `/v1/models`);
- Model aliases can point to an Inference Endpoint or a Canary canary route;
- Canary release (stable/canary endpoints, weights, auto rollback policy, business rules, and LLM Judge quality).

> Endpoint-level API Keys are only used for the legacy `/api/v1/inference/chat` and the platform chat page; external systems are recommended to use the tenant-level API Key + model alias in "OpenAI-compatible Access" to call `/v1/chat/completions`.


![Inference service list](../images/user-guide/en/inference.png)

*Figure 1: Inference service list*

![OpenAI access management](../images/user-guide/en/openai-access.png)

*Figure 2: OpenAI access management*

## Entry Points

- Inference service list: `/inference`;
- Endpoint details: `/inference/{id}` (`/inference/{id}/chat` redirects to the details page and opens chat);
- Endpoint chat: list row "Chat" or `/inference?chat={id}`;
- OpenAI-compatible access (model aliases/API Keys/access instructions): `/inference/openai`;
- Canary release: `/inference/canary`, route details `/inference/canary/{id}`.

## Steps

### 1. Create an Inference Endpoint

Click "Create Inference Service" on `/inference` to open the form:

1. **Name**: required, 3–64 letters, digits, underscores, or hyphens (`^[a-zA-Z0-9_-]+$`). Creating with the same name is idempotent: when parameters match and the endpoint has not failed, the existing endpoint is reused; when parameters differ or the same-name endpoint has failed, creation is rejected.
2. **Base Model**: required, selected from the Base Model list.
3. **Model Artifact**: optional; empty means Base Model only. The dropdown shows artifacts in `available` status filtered by the selected Base Model; after selecting an artifact, if the current engine is incompatible, it automatically switches to a compatible engine.
4. **Backend**: the engines creatable for new endpoints are subject to `GET /api/v1/inference-capabilities`:
   - `vllm`: supports `base`/`adapter`/`merged`/`quantized`/`pruned`, format `safetensors`, supports segmented streaming;
   - `llama-cpp`: supports GGUF artifacts only;
   - `ollama`: supports base models, `merged`, quantized, or GGUF artifacts; does not support LoRA/pruned artifacts;
   - `transformers` and `tgi` are no longer in the list of creatable endpoints for new endpoints (kept for historical display only).
5. **Precision and device**: precision `fp32`/`bf16`/`fp16`; device `auto`/`cpu`/`cuda`/`rocm`/`dry-run` (`dry-run` returns simulated replies without loading a real model).
6. **LoRA and deployment parameters**: max LoRA count (1–8, default 1), max LoRA Rank (1–256, default 16); deployment type is currently `process` only, and replicas and GPU count are fixed at 1 in M0 (grayed out in the UI with a notice that later versions will support them).
7. **Advanced configuration** (expand as needed):
   - Max tokens (default 8192), temperature (default 0.7), Top P (default 0.9);
   - GPU memory utilization: default "Auto (recommended)" does not send `gpu_memory_util`; manual range is 5%–95% (vLLM only);
   - Ollama GPU memory budget (MiB, 0 means auto-estimate, Ollama only);
   - Idle unload (seconds): empty inherits global GPU policy, `0` disables, `>0` is endpoint-level override;
   - Max context length (`max_model_len`, `0` means model default, vLLM only; lowering it reduces KV cache GPU memory).
8. Click "Create". After success, a one-time API Key dialog pops up; check "I have saved it" and close; the full Key is shown only once. You can view the public endpoint address (`publicEndpointUrl`), internal address, and Key prefix on the details page.

### 2. Endpoint list and status

The list shows name, Base Model, LoRA, backend, status, endpoint address, GPU, creation time, and actions; it supports keyword search, engine/status filtering, and auto refresh. Statuses include:

| Status | Meaning |
|---|---|
| `creating`/`deploying`/`upgrading` | Creating/deploying/upgrading; the page auto-polls for progress |
| `running` | Running; supports chat, stop, and release GPU memory |
| `degraded` | Degraded but available; supports chat, stop, and release GPU memory |
| `failed` | Deployment or runtime failure; the list allows "Start" or delete |
| `stopped` | Stopped; if sleeping due to idle unload, displayed as `cold` in list/details and can be "Woken" |

Actions are provided by status: `Details`, `Chat` (running/degraded), `Start` (failed), `Wake` (stopped/cold), `Release GPU memory` (running/degraded), `Edit`, `Stop` (running/degraded, secondary confirmation), `Delete` (`failed`/`stopped` only, secondary confirmation).

### 3. Endpoint details and operations

The details page has three tabs: "Overview", "Version History", and "Logs":

- **Request statistics** (Overview): the window can be selected as last 1 hour/6 hours/24 hours/retention period; shows requests/errors, error rate, p50/p95 latency and TTFT, Tokens (prompt/completion), throughput, concurrency, Cold wake count, and trend charts; supports refresh and "Export JSON" (in-memory window statistics, reset after restart).
- **Connection info**: OpenAI Base URL (`publicEndpointUrl`, pointing to the `/v1` base address) can be copied with one click, and you can jump to manage OpenAI access; shows endpoint-level API Key prefix, rotation/revocation, and authentication mode:
  - Temporary passwordless: select 15/30/60/120 minutes; automatically restores API Key authentication on expiry;
  - Restore authentication restores it immediately.
- **Inference parameters**: `max_model_len` must be modified while the endpoint is stopped/failed, and requires start/reload to take effect; the default output limit `max_tokens` can be saved immediately and is constrained by the context length.
- **Resource specification**: inference engine, deployment type, artifact, replicas, GPU count, max tokens, temperature, Top P.
- **LoRA** (shown only for vLLM endpoints): current LoRA; only in `stopped`/`failed` can you select from available `adapter` artifacts with the same base model and "Load/Switch" or "Unload"; the operation restarts loading and briefly interrupts service, requiring confirmation.
- **Actions**: edit, wake (`stopped`), stop (`running`/`degraded`), delete (`failed`/`stopped`).
- **Version history**: shows artifact, action (create/load LoRA/switch, etc.), engine, time, and actor; only `stopped`/`failed` can perform "Rollback" to a version with an artifact, and restart is required after switching.
- **Logs**: replays endpoint logs from the database and supports real-time incremental append, refresh, and clear display.
- **Edit restrictions**: Base Model and LoRA artifact cannot be modified (create a new service instead); modifying load-affecting fields such as backend/precision/device/LoRA count/Rank/GPU memory/context/idle unload requires stopping the endpoint first; if the change requires reload and the endpoint was originally stopped, after saving it asks "Start immediately?" for one-click rolling restart.

### 4. Wake and cold endpoints

- When an inference Worker unloads GPU memory due to idling, the endpoint status becomes `stopped` with error message "Idle unload (cold), can wake", displayed as `cold` in list/details; the platform identifies this state via the GPU task's cold flag.
- Clicking "Wake" calls `POST /api/v1/inference-endpoints/{id}/wake`, returns `202`, and the endpoint enters `creating` then loads asynchronously; the page polls to refresh status. The number of concurrent cold starts is bounded by the GPU policy upper limit.
- Chatting directly with a cold endpoint returns "Endpoint is sleeping (cold), please wake it first"; the chat page pops up a wake confirmation and automatically retries the original request after wake succeeds.
- Both "Release GPU memory" and "Stop" return the GPU and retain endpoint configuration, after which it can be woken/started again; releasing GPU memory records a corresponding GPU release event.

### 5. Chat debugging

Click "Chat" on a running endpoint in the list (enters `/inference?chat={id}`):

- The top allows switching endpoints (running endpoints and the current endpoint only), and shows endpoint address, engine, current LoRA, context/output configuration, and authentication mode;
- Requires the endpoint API Key (except in temporary passwordless or platform session scenarios); the Key is stored only in the current browser session and can be shown/hidden;
- If the endpoint has LoRA loaded, you can choose the Base Model or the LoRA name as `model`;
- Messages are output as true streaming over SSE; the bottom shows `Tokens: prompt + completion`, elapsed time, and context/output limits; supports stopping generation, regenerating the last reply, copying a single reply, exporting the session as Markdown, and clearing the chat;
- Automatically trims early history messages exceeding the context budget; `<think>`/`<thinking>` content is collapsed into an expandable deep-thinking section with elapsed time; session content is saved in `sessionStorage` (retaining up to the latest 100 entries);
- In-platform "Platform Session" uses `/api/v1/inference/console/chat` (JWT + permissions, no endpoint API Key required).

### 6. Use the OpenAI-compatible `/v1` entry

Manage tenant-level access at `/inference/openai`:

1. **Model aliases** (Tab "Model Aliases"):
   - Click "Create Model Alias", fill in the alias (the `model` field value requested by clients; must start with a letter or digit; only letters/digits/`._:/-` allowed; max 128; immutable after creation);
   - Select target type `endpoint` (Inference Endpoint) or `route` (Inference Route) and select the target object; you can fill in a description;
   - After saving, you can edit the target/description/enabled state, or enable/disable/delete; after deletion, clients using the alias receive `model_not_found`.
2. **Inference API Keys** (Tab "Inference API Keys"):
   - Click "Create Inference API Key", fill in the name; defaults to "All models"; after unchecking, you can multi-select currently enabled model aliases as the allowlist; you can set an expiration time, empty means never expires;
   - After creation/rotation, the plaintext Key is shown once and cannot be viewed again after closing; the list shows prefix, allowed models, status (valid/expired/revoked), expiration and creation time; supports rotation (old Key is immediately invalidated) and revocation (immediate authentication failure).
3. **Access instructions** (Tab "Access Instructions"):
   - OpenAI Base URL is the gateway address + `/v1` (e.g. `http://<host>:18080/v1`);
   - Supports `Authorization: Bearer <key>` and the `X-API-Key` header; provides `curl` and OpenAI Python SDK examples (`model` uses an enabled model alias);
   - The gateway routes `/v1/**` directly to the inference service, bypassing platform JWT authentication, and authenticates with the tenant-level Key and validates the model allowlist;
   - Supported endpoints: `POST /v1/chat/completions` (`stream=false` JSON, `stream=true` SSE), `GET /v1/models`, `GET /v1/models/{model}`;
   - When the alias points to a route, you can use `X-MaaS-Session-Id` or the request body `user` for session-sticky routing (`sticky`).

### 7. Canary routes (optional)

1. Go to `/inference/canary` and click "Create Canary Route": fill in the route name, select distinct `stable` and `canary` endpoints, select the initial canary weight (`0`/`1`/`5`/`20`/`50`/`100`%), and fill in the gate/rollback policy JSON (defaults include `autoRollback`, `errorRate`, `p95Ratio`, `minSamples`, `cooldownSeconds`, judge sampling/failure-rate thresholds, business rules `nonEmpty`/`maxChars`/`forbidRefusal`, etc.).
2. The route list shows stable/canary endpoints, canary weight, status (`draft`/`canary`/`production`/`rolled_back`), and update time; the details page supports quick weight adjustment, saving custom weights, editing policy, viewing business rules and LLM Judge quality (selectable window), and viewing the event timeline (creation, weight adjustment, policy update, auto/manual rollback).
3. You can perform manual "Rollback" to set the canary weight to 0 and return to stable; when the canary endpoint is not running, a weight `>0` automatically falls back to stable. Selecting target type `route` for a model alias routes client traffic into this route.

## Field Reference

| Field | Description | Required | Default |
|---|---|---|---|
| Name | Endpoint name, 3–64 letters/digits/underscores/hyphens | Yes | None |
| Base Model | Base Model used by the endpoint; immutable after creation | Yes | None |
| Model Artifact | Optional; only available artifacts shown and filtered by base; immutable after creation | No | Base only |
| Backend | `vllm`/`llama-cpp`/`ollama` (creatable set subject to the capabilities API) | Yes | Constrained by capabilities list |
| Precision/Device | `fp32`/`bf16`/`fp16`; `auto`/`cpu`/`cuda`/`rocm`/`dry-run` | No | `fp32`, `auto` |
| `maxLoras`/`maxLoraRank` | Max LoRA count (1–8)/max Rank (1–256) | No | `1`/`16` |
| `max_tokens` | Default output limit | No | `8192` |
| `temperature`/`top_p` | Sampling parameters | No | `0.7`/`0.9` |
| `gpu_memory_util` | vLLM GPU memory utilization; default auto omits this field, manual range 5%–95% | No | Auto |
| `max_model_len` | Max context length; `0` uses model default; modification requires stopping the endpoint then starting to take effect | No | `16384` |
| `idle_ttl_seconds` | Idle unload override: empty inherits global, `0` disables, `>0` overrides | No | Inherit |
| Model alias | Client `model` field; immutable after creation | Yes | None |
| Allowed models | Model alias list accessible by the tenant-level API Key; empty means all | No | All |
| Expiration time | Expiration time of the tenant-level API Key; empty means never expires | No | Never expires |

## Verify Result

1. After creation, the list status goes through `creating`/`deploying` → `running`, and the details page shows the public endpoint address and health status; request statistics begin showing requests and latency data.
2. Sending a message on the chat page shows streaming replies, Token usage, and elapsed time; stop/regenerate/export functions work.
3. After creating a model alias and API Key at `/inference/openai`, calling `curl <base>/v1/chat/completions` (`Authorization: Bearer <key>`, `model` as the alias) returns a reply; `/v1/models` returns aliases visible to the current Key; `stream=true` returns SSE data chunks ending with `[DONE]`.
4. Chinese/English/invalid Keys return `401 invalid_api_key`, restricted models return `403 model_not_allowed`, and unknown aliases return `404 model_not_found` respectively.
5. After stopping or releasing GPU memory, status becomes `stopped`; waking again enters `creating` and eventually returns to `running`.

## FAQ

- **Creation reports artifact incompatibility or base model mismatch**: Check the backend and artifact type/format (vLLM supports only LoRA, merged, quantized, or pruned safetensors; llama-cpp only GGUF; Ollama does not support LoRA/pruned), and confirm the artifact's Base Model matches the selected base.
- **Endpoint stays `failed` or has no address**: Check the error message on the details status card and logs, confirm the inference Worker is online, the runtime image is available, and GPU memory is sufficient; the `dry-run` device can be used for GPU-less integration debugging.
- **Chat prompts for an API Key or returns 401**: The endpoint-level API Key is shown only once at creation/rotation; rotate and save it again; during the temporary passwordless validity period no Key is needed; external `/v1` calls should use the tenant-level inference API Key.
- **Modifying configuration prompts to stop the endpoint first**: Before modifying load parameters such as backend/precision/device/LoRA/GPU memory/context, stop or release the endpoint first; Base Model and artifact changes require creating a new endpoint and do not support in-place modification.
- **Wake times out or concurrent wakes reach the limit**: Retry later; the global GPU policy limits the maximum number of concurrent cold starts; you can view the idle unload policy and resource usage on the GPU governance page.
- **Chat endpoint not shown or switch list empty**: The chat page only polls `running` endpoints; confirm the endpoint has started. Cold endpoints need to be woken first.
- **`/v1` calls return `model_not_found`/`model_not_allowed`**: Confirm the alias is created and enabled in the current tenant, the Key's allowed models include the alias, and the alias target endpoint/route is accessible.

## Related Documents

- [Model Artifacts](./06-model-artifacts.en.md) · [Evaluation](./08-evaluation.en.md) · [Model Playground](./16-model-playground.en.md)
- Model Service Client Contract
- Inference Service M0 Acceptance Freeze (Chinese)
- Inference Service Step 1 Lifecycle (Chinese)
- Inference Service Step 2 Routing and Rollback (Chinese)
- Inference Service Step 3 API Key (Chinese)
- Inference Service Step 4 Chat and Streaming (Chinese)
- [Deployment Environment Variables Specification](../ref/deploy-env.en.md)
- [Platform Troubleshooting](../ref/troubleshooting.en.md)
