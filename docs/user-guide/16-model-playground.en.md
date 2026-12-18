# Model Playground

[English](./16-model-playground.en.md) | [简体中文](./16-model-playground.md)

> Intended audience: business users, algorithm engineers, tenant operators
> Prerequisites: signed in to the platform with model service invocation permission (platform sessions require `inference:read`); the service catalog contains inference endpoints, an image generation queue, or enabled speech services; the debug endpoint API Key mode requires holding the endpoint API Key
> Verified version: current repository implementation (`ModelServicesView`, `ModelServiceChatView`, `ModelServiceDetailView`, `ModelServiceDebugView`, `serving-service`)

## Overview

"Model Playground" is the unified entry for using model services (`/playground`), aimed at "using services" rather than "managing instances". The page aggregates the current tenant's inference endpoints, image generation queue, and speech services, providing a unified catalog, favorites and recently used, client shells (chat/image generation/speech), service details, an API debug console, and platform session experience quota and auditing.

Catalog metadata comes from `GET /api/v1/model-services`: `serving-service` aggregates inference endpoints (mapped to `chat`), image queues (`media_gen`), and optional speech services (`speech`), without exposing containers, nodes, internal endpoints, or credentials.


![Model playground](../images/user-guide/en/model-playground.png)

*Figure 1: Model playground*

## Entry Points

- Left navigation "Model Playground", or visit `/playground` directly.
- Service details: `/playground/service/:serviceId`.
- Chat client: `/playground/chat/:endpointId` (full-page ChatClient).
- Image generation client: `/playground/media-gen/imagegen` (reuses the Image Generation page).
- Speech client: `/playground/speech/:serviceId` (ASR/TTS).
- API debug console: `/playground/debug/:serviceId`.
- Management entries: chat services can jump to inference endpoint details `/inference/:id`; image generation can jump to the task list `/imagegen`; experience auditing is in the admin panel "Experience Audit" `/admin/model-audit`.

## Steps

1. Browse the service catalog: cards show service name, status, capability, maturity, base model/engine/context (chat) or worker/max edge/queue (image generation), and tags; services requiring endpoint authentication show "API Key required". Supports keyword search (service name, description, base model, engine, tags), capability filtering (chat/image generation/speech), status filtering (available/stopped/abnormal), and "Favorites only".
2. Sorting and filtering: default order is "Favorites > Recently used > Available status > Name"; by default only available services (`ready`/`degraded`) are shown, with a hint of the number of hidden unavailable services. Favorites and recently used (at most 12 each) are stored in `maas.playground.favorites.v1` and `maas.playground.recent.v1` respectively (browser local).
3. Enter a client: click the card's primary button. Chat services enter the full-page chat client; image generation enters the Image Generation page with default parameters from service metadata; speech services enter the corresponding ASR/TTS client. Currently unavailable services (e.g., no online image worker) cannot be entered.
4. Chat client (platform session):
   - Automatically uses the platform login session (JWT + `inference:read`), no need to enter an endpoint API Key; the top of the page shows "Platform session".
   - If the endpoint has LoRA configured, you can select the base or a loaded LoRA name; after entering a message, replies stream via SSE, supporting stop generation, regenerate, copy, clear, and export Markdown.
   - Automatically splits ` thinking`/`<think>` reasoning content and shows elapsed time; automatically trims history by endpoint context budget; bottom shows Tokens, elapsed time, and context/output limits.
   - When the endpoint is cold/not ready, it prompts to "Wake up" first (calls the wake-up API after confirmation); chat messages are saved in sessionStorage (at most 100 per endpoint) and restored on refresh.
5. Service details: view overview (status, capability, maturity, interface, revision, base model, engine/context or worker/max edge), parameter defaults, and copyable curl examples. Chat examples call `/api/v1/inference/console/chat` by default (platform session JWT); image generation examples call `/api/v1/imagegen/generations`; speech examples call `/api/v1/speech/tts/jobs` or `/api/v1/speech/asr/jobs`. The page notes that external systems should use the endpoint API Key to call `/api/v1/inference/chat`.
6. Use the API debug console:
   - **Chat**: choose authentication "Platform session (JWT)" or "Endpoint API Key" (fill `X-API-Key`), enter System Prompt / User Prompt and `temperature`, `top_p`, `max_tokens`, `seed`, choose whether to "SSE stream", send/cancel. The result area shows reply text, usage, elapsed time, and expandable raw SSE events; errors show platform error codes and messages.
   - **ImageGen**: select base model and schedulable variant (Qwen provides a full pipeline virtual variant), fill Prompt/Negative Prompt and `width`, `height`, `steps`, `cfg`, `seed`, `scheduler`; after submission the task is polled every 2 seconds, can be cancelled, and on success the image is previewed and task JSON expanded; submission carries an idempotency key. Debug defaults use fast small parameters (Chat `max_tokens=512`; image default 512×512, SDXL 8 steps, Qwen 4 steps).
   - **Detailed mode**: click "Detailed mode" to view the network timeline, recording each request's time, method, type, public gateway URL, status code, elapsed time, request/response headers (sensitive headers masked), request/response bodies, `traceId`, SSE events, and image generation polling records; at most 100 records retained, can be cleared.
   - **Full example scripts**: the page generates directly runnable curl/Python scripts including `MAAS_URL`, login token acquisition (platform session mode) or `ENDPOINT_API_KEY` (endpoint API Key mode), request body, image generation idempotency key, and polling logic. Supports switching between "Host" (derived from the current access address by default, editable) and "In container" (`http://maas-gateway:8080`), copying, downloading the script, and copying the "write to `/tmp`" command; scripts can be overridden by reading `MAAS_URL`, `MAAS_USER`, `MAAS_PASS`, `MAAS_TOKEN`, `ENDPOINT_API_KEY`, and `IDEMPOTENCY_KEY` environment variables.
   - **Session restoration**: debug state is saved per service in sessionStorage (key `maas.debug.<serviceId>`), restoring parameters, input, output/SSE, network logs, image generation `jobId`, etc. after refresh or return; `jobId` and `detail=1` are synced to the URL. API Key, password, and Token are not written to session storage.
7. Monitor experience quota and auditing: platform session Chat and image generation creation are subject to a per-user daily experience quota, returning `42901` when exceeded; platform sessions record `chat.start/complete/fail/cancel`, and image generation records `imagegen.create/complete/fail/cancel`, including security summaries such as Tokens and GPU time, which administrators can filter and view in "Experience Audit". External API Key calls are not subject to platform experience quota.

## Field Reference

Main service catalog fields:

| Field | Description |
|---|---|
| `serviceId` / `revisionId` | Stable service ID and revision ID (e.g., `inference:<endpoint ID>`, `imagegen`, `speech:asr-zh`) |
| `capability` | Primary capability: `chat`, `media_gen`, `speech` (the contract also reserves `media_analysis`, `embedding`) |
| `status` | Service status: `draft`, `starting`, `ready`, `degraded`, `draining`, `stopped`, `failed`, `disabled` |
| `maturity` | Maturity: `ga`, `beta`, `preview` |
| `interface` / `executionModes` | Upstream style (`openai-chat`/`native`, etc.) and execution mode (`sync`/`sse`/`async_job`) |
| `controls` / `constraints` | Parameter controls and defaults/ranges; constraints such as context and max output |
| `metadata` | Source (`inference`/`imagegen`/`speech`), endpoint/engine/base model, context length, `requiresApiKey`, worker count and max edge, queue snapshot, etc. |
| `history` / `artifacts` / `governance` | History types, artifacts, and quota/audit policies |
| Status filter | "Available" = `ready`/`degraded`; "Stopped" = `stopped`/`draining`/`draft`; "Abnormal" = `failed`/`disabled` |

Main debug request fields:

| Field | Description |
|---|---|
| `endpointId` / `routeId` / `sessionId` | Chat target: endpoint ID or route ID; route mode requires a session ID for sticky routing |
| `messages` / `prompt` | OpenAI-style message array or plain text prompt |
| `model` | `base` or loaded LoRA name; empty means base |
| `temperature` / `top_p` / `max_tokens` / `seed` | Sampling parameters and output length |
| `stream` | Whether to use SSE streaming |
| `width` / `height` / `steps` / `cfg` / `scheduler` | Image generation parameters |
| `Idempotency-Key` | Image generation idempotency key; the same key returns the existing task |
| Experience quota | Default daily requests 500, images 100, Tokens 2,000,000, image task GPU seconds 36,000; platform administrators and dedicated pipeline accounts have separate quotas (higher by default); `0` disables the corresponding dimension; all adjustable via deployment environment variables |

### Differences Between Platform Session JWT and External API Key

| Channel/Credential | Entry Point and Request Headers | Use Cases | Authentication and Limits |
|---|---|---|---|
| Platform session JWT | `POST /api/v1/inference/console/chat`; `Authorization: Bearer <login JWT>` + `X-Tenant-Id` | Model Playground ChatClient, Detail curl examples, debug console "Platform session" | Validates platform login JWT and `inference:read`, **does not require endpoint API Key**; subject to daily experience quota and written to experience audit; cold endpoints need wake-up first; only for in-platform experience entry |
| Endpoint API Key | `POST /api/v1/inference/chat`; `X-API-Key: <endpoint Key>` or `Authorization: Bearer <endpoint Key>` | External systems calling a single inference endpoint directly; debug console "Endpoint API Key" | Validates the corresponding endpoint's API Key (except temporary keyless/unauthenticated configurations); does not depend on platform JWT; does not consume platform experience quota; supports passing `endpointId` or `routeId`+`sessionId`; cold endpoints still need wake-up first |
| Tenant-level inference API Key + OpenAI-compatible entry | `GET /v1/models`, `POST /v1/chat/completions`; `Authorization: Bearer <tenant Key>` or `X-API-Key` | External OpenAI client/service integration | Keys are created/rotated/revoked at `/api/v1/inference-api-keys`, can restrict allowed model aliases and expiry time, and plaintext is returned only once at creation/rotation; the requested `model` must be an enabled model alias (`/api/v1/inference-model-aliases` maps to an endpoint or route); route mode can use `X-MaaS-Session-Id` (or `user`) to maintain session stickiness; does not depend on platform JWT |

> Tip: creating/rotating an inference endpoint returns a one-time endpoint API Key (`apiKeyOnce`), after which only a prefix/hash is retained; the tenant-level inference API Key is used for the `/v1` OpenAI-compatible entry, and the two must not be mixed up. A model alias target can be an endpoint (`endpoint`) or a route (`route`); routes support stable/canary weights (0–100), session sticky, and manual rollback, with states `draft`, `canary`, `production`, `rolled_back`.

## Verify Result

- The service catalog lists the current tenant's chat endpoints, image generation, and speech services; search, capability/status filtering, favorites, and recently used work.
- Platform session chat receives streaming replies; the message area shows Tokens/elapsed time; cold endpoints pop up a wake-up confirmation; debug/chat sessions restore after refresh (API Key not restored).
- Service details allow copying curl; the debug console "Detailed mode" shows a network timeline with URL, status code, elapsed time, headers/body, and `traceId`; generated curl/Python scripts can run on the host or in a container.
- Switching the debug console to "Endpoint API Key" without entering a Key prompts that it is required; calls work after filling it; platform sessions do not need an endpoint Key.
- When the daily quota is exceeded, `42901` is returned; the admin panel Experience Audit shows the corresponding call records.

## FAQ

- **Service list is empty or says the service does not exist**: confirm inference endpoints are deployed or the corresponding App is enabled (speech services are not started by default and must be enabled by profile); the catalog only shows services visible to the current tenant, and the image generation service requires `media_gen` aggregate data.
- **Image generation service cannot be entered**: `media_gen` can only be entered when its status is `ready` and there is an online worker; check the imagegen queue and worker status.
- **Chat says the endpoint is not ready/asleep (cold)**: confirm wake-up and retry; platform sessions prompt for confirmation before calling the wake-up API, and wake-up takes time and is affected by GPU resources/leases.
- **Platform session returns 403**: when permission-level interception is enabled, the role needs `inference:read`; contact the administrator to configure role permissions.
- **Call returns `42901` today's quota exhausted**: platform sessions and platform image submissions are subject to the daily experience quota; wait for the next-day reset, contact the administrator to adjust the limit, or have external systems use an endpoint API Key / tenant-level inference API Key instead.
- **External system calling `/api/v1/inference/chat` reports invalid endpoint API Key**: confirm the Key for that endpoint is used and has not been rotated/revoked, and the request header is `X-API-Key` or Bearer; if the endpoint is configured as temporarily keyless, no Key is needed.
- **OpenAI-compatible entry `/v1/chat/completions` reports the model is not accessible or does not exist**: confirm the tenant-level API Key's `allowedModels` includes the alias, the alias is enabled, and the target endpoint/route exists; `/v1/models` only returns enabled aliases visible to the current Key.
- **The address or login information in debug scripts is unavailable**: for host debugging, change the gateway address to the control-plane host IP (auto-derived by default, editable manually); in containers use `http://maas-gateway:8080`; scripts do not embed real passwords or Tokens, so provide them via environment variables and do not commit real credentials to the repository or screenshots.
- **Some content is not restored after refreshing the debug console**: debug sessions are saved only in the current tab's sessionStorage and do not store API Key, password, or Token; closing the tab or changing browsers loses them.

## Related Documents

- Model Service Client Contract
- [Inference and OpenAI Integration](./07-inference-and-openai.md)
- [Image Generation](./14-image-generation.md)
- [Speech Center](./12-speech.md)
- [Assistant](./15-assistant.md)
- Model Service Contract Example: ImageGen
- [Platform Troubleshooting](../ref/troubleshooting.md)
