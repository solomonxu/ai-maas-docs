# Image Generation

[English](./14-image-generation.en.md) | [简体中文](./14-image-generation.md)

> Intended audience: business users, algorithm engineers, tenant operators
> Prerequisites: the platform has enabled the `imagegen` service and at least one online `imagegen-worker`; an available image base model has been registered and pulled (`taskType=text-to-image`, with schedulable variants); for LoRA, an available adapter artifact matching the base model is required
> Verified version: current repository implementation (`ImageGenView.vue`, `ImageGenPreview.vue`, `serving-service`, `imagegen-worker`)

## Overview

The Image Generation page is used to submit asynchronous text-to-image tasks, manage the queue and worker-resident models, view task progress, intermediate snapshots, final images, source comparison images, and generation reference images, and supports favorites, retry, parameter reuse, regeneration with a fixed seed, hiding, and deletion.

Tasks follow a "enqueue in the database first, then dispatch to a single worker for serial generation" model: a worker executes only one generation task at a time; task states and the queue take the server-side database as the single source of truth, so tasks are not lost on refresh or re-entry. Relationship with "Model Playground": the "Image Generation" service entry at `/playground` reuses this page with default parameters from service metadata.


![Image generation](../images/user-guide/en/image-generation.png)

*Figure 1: Image generation*

## Entry Points

- Left navigation "Image Generation", or visit `/imagegen` directly.
- Image generation service in Model Playground: `/playground/media-gen/imagegen` (same behavior, can return to Model Playground).
- Task deep link: `/imagegen?taskId=<taskId>` opens the corresponding task preview directly (GPU lease task context also provides a deep link).
- Main APIs: `POST /api/v1/imagegen/generations`, `POST /api/v1/imagegen/generations/with-reference`, `GET /api/v1/imagegen/tasks`, `GET /api/v1/imagegen/tasks/{id}`, `GET /api/v1/imagegen/queue/status`, `GET /api/v1/imagegen/workers`, `POST /api/v1/imagegen/workers/{nodeId}/unload`.

## Steps

1. Select base model, variant, and LoRA:
   - "Select base model" lists only `text-to-image` base models with schedulable image variants; common/recommended models come first, while test models such as `test/tiny-random/demo/example/mock` are placed later. When no models are available, the page provides a "Go to Base Models" entry.
   - "Select variant" selects the recommended variant by default and shows precision, size, single-file/directory, and whether it is recommended; when Qwen-Image is distributed as a full pipeline, a virtual variant is shown. The selected card shows model size, estimated peak VRAM, and whether the current worker has loaded/released it.
   - "Select LoRA artifact" lists only adapter artifacts associated with the current base model whose status is `available`; leave this field empty when not using LoRA. Switching the base model clears the selected variant and LoRA.
2. Add reference images as needed (optional, in two tabs):
   - "Subject reference (used in generation)": only 1 image is supported, JPEG/PNG/WebP, up to 20 MiB, and can be uploaded, dragged, or pasted; it participates in model conditioned generation and does not represent source comparison. This capability is jointly gated by `MAAS_IMAGEGEN_GENERATION_REFERENCE_ENABLED`, `MAAS_IMAGEGEN_GENERATION_REFERENCE_MODELS` (default allowlist `Qwen/Qwen-Image-2.1`, `Qwen/Qwen-Image-2.1-Turbo`), and worker conditional capability; when not satisfied, the page shows the reason and allows one-click switching to a supported model. Currently only single-image subject is supported; multiple images, weights, masks, ControlNet, or precise poses are not supported, and VRAM usage is significantly higher than pure text-to-image.
   - "Source comparison (comparison only)": enter a source link (up to 2048 characters) or upload a comparison image (JPEG/PNG/WebP, up to 20 MiB); an uploaded image is used only for comparison and does not participate in generation. If not uploaded, it can be added later by uploading or pasting in the preview; the source auto-fetch status may be importing/not imported, and if not imported you can upload manually.
3. Fill in the prompt and negative prompt (negative prompt is optional; positive prompt is required; the server allows up to 4000 characters each). Prompts support expanded editing; prompt and negative prompt are cached in the browser localStorage and retained after refresh.
4. Set generation parameters:
   - Aspect ratio and size: common ratios `1:1`, `3:4`, `4:3`, `9:16`, `16:9`; clicking a ratio fills in the first size for that ratio; you can also enter width/height directly, range 512–2048, step 8, and must be a multiple of 8. If width or height exceeds the `maxResolution` reported by currently online workers, it is disabled/rejected; when there are no online workers, the platform limit of 2048 is allowed, subject to backend queueing and capability preflight.
   - Steps: range 1–100; quick values are given by model family (SDXL class 8/20/30/40/50, Qwen-Image-Turbo 4/6/8/12, Qwen-Image 20/25/30/40, Z-Image 6/10/15/20).
   - CFG: range 1–20, step 0.5; quick values 1/2/3/4/5/7.
   - Seed: leave empty for automatic; you can enter an integer or click "Random" to generate one.
   - Sampler: non-Qwen models can choose `DPM++ 2M Karras` (`dpmpp-2m-karras`), `Euler` (`euler`), `Euler a` (`euler-a`), `DDIM` (`ddim`); Qwen-Image uses read-only `FlowMatch (fixed)`.
   - Intermediate snapshots: off by default; when on, snapshots start at about 30% of steps at an interval, and the interval can be 1–50 steps (empty means automatic, about 20% of steps with at most a 5-step interval), max snapshots 1–30 (default 12), and the page shows the expected count; exceeding the limit downsamples uniformly and keeps the end. Snapshots consume extra VRAM, can be viewed progressively during running, and snapshots blocked by global NSFW are not displayed.
5. Click "Submit task". The frontend generates an `Idempotency-Key` on submission, so retrying with the same key does not create duplicate tasks; after successful submission the task enters the queue and returns to page 1. When the queue is full (`queued` count reaches `maxQueueLen`, default 50), submission is disabled and returns `IMAGEGEN_QUEUE_FULL`; when there are no online workers the task can still enter the queue, and the page prompts waiting for a worker to come online.
6. View queue occupancy, idle/total workers, residency status, and head-of-queue wait seconds in the top queue area. When there is an idle worker with a loaded model, you can click "Release model VRAM"; busy workers cannot be released and return `IMAGEGEN_WORKER_BUSY`. After the model is released, the next generation reloads it.
7. Switch the lifecycle scope in the task area: `Active`, `Last 7 days` (default, including active tasks and terminal tasks from the last 7 days), `All history`, `Hidden`, `Favorites`; you can filter by status, switch between card/list views, and adjust the page size to 10/20. List/card views show status, progress/wait time, model/parameters, source markers, failure reason, and action buttons; manual refresh shows loading feedback, while background refresh is silent every 8 seconds (2 seconds when there are active tasks).
8. Click a task to open the preview: the top allows switching between "Final result", "Intermediate snapshots", "Source image" (when a comparison image exists), and "Compare" (source comparison image and final image side by side with a split slider); supports zoom, pan, previous/next (across all pages of the current filter), drag/maximize/minimize. The final result can be downloaded as PNG (`imagegen-<taskId>.png`); you can copy the full prompt/negative prompt, copy the task ID, favorite/unfavorite, reuse parameters, regenerate with a fixed seed (shown only for tasks with a seed, requires confirmation and consumes generation quota), and cancel the task.
9. Failed tasks can be retried with "Retry" (copies full parameters to create a new task and consumes one quota, requires confirmation; only available for non-hidden failed tasks); terminal tasks that succeeded/failed/cancelled can be "Hidden", and after hiding they appear only under "Hidden" and can be "Restored"; only failed or cancelled tasks can be deleted (single or batch from the list), and deletion also cleans up the task, snapshots, and output objects irreversibly while audit records are retained.
10. A running task can be cancelled by clicking "Cancel". `queued` tasks are cancelled directly; `leased/loading/running/postprocessing` tasks record the cancellation intent and dispatch cancellation, showing "Cancelling" until the worker confirms; late success results after cancellation do not override the cancellation semantics. The model loading thread cannot be forcibly killed, so cancellation may need to wait for the current loading to return.

## Field Reference

Generation parameters:

| Field | Description | Required | Default/Range |
|---|---|---|---|
| Base model | Registered image base model with weights on the platform | Yes | None |
| Variant | Schedulable image variant (or Qwen full pipeline virtual variant) | Yes | Recommended variant |
| LoRA artifact | Available adapter artifact matching the current base model | No | Not used |
| Positive prompt | Describes the image to generate | Yes | Up to 4000 characters |
| Negative prompt | Content that should not appear | No | Up to 4000 characters |
| Width / Height | Output size, must be a multiple of 8 and within worker capability | Yes | 1024×1024; 512–2048 |
| Steps | Diffusion inference steps | Yes | 30; 1–100 |
| CFG | CFG scale | Yes | 7; 1–20 |
| Seed | Fixed random seed; generated by the platform when empty | No | Automatic |
| Sampler | `dpmpp-2m-karras` / `euler` / `euler-a` / `ddim`; Qwen fixed FlowMatch | No | `dpmpp-2m-karras` |
| Intermediate snapshots | Whether to capture intermediate steps | No | Off |
| Snapshot interval steps | Step interval for capture | No | Automatic; 1–50 |
| Max snapshots | Snapshot count limit | No | 12; 1–30 |
| Source link | Source webpage or image URL, used only for source comparison | No | Empty, up to 2048 |
| Subject reference image | Single subject conditioning image, used in generation | No | Empty; ≤20 MiB |
| Source comparison image | Reference image used only for comparison | No | Empty; ≤20 MiB |

Task states and result fields:

| Field/State | Description |
|---|---|
| `queued` | Enqueued in the database waiting for scheduling; remains waiting when no worker is online |
| `leased` | Assigned to a worker, waiting for worker ACK |
| `loading` | Accepted by the worker, loading the base model/LoRA |
| `running` | Sampling/generating; shows progress, current/total steps, ETA |
| `postprocessing` | Performing classification/watermark/upload and other postprocessing |
| `succeeded` | Succeeded; final PNG uploaded to object storage; `outputUri` must exist |
| `failed` / `cancelled` | Failed or cancelled; error code/message can be viewed, and failed tasks can be retried |
| `progress` / `phase` / `currentStep` / `totalSteps` / `etaSeconds` | Progress percentage, phase, current step, total steps, and estimated seconds remaining |
| `prompt` / `promptSummary` | Details return the full prompt; lists return a summary |
| `negativePrompt` / `seed` / `scheduler` / `cfg` | Task parameter snapshot |
| `hasComparisonImage` / `comparisonStatus` | Whether a source comparison image exists and its fetch/import status |
| `hasGenerationReference` / `generationReferenceStatus` | Whether a generation reference image exists and its status |
| `hiddenAt` / `favorite` / `retryOfTaskId` | Hidden time, favorite marker, source task of a failed retry |
| `errorCode` / `errorMessage` | Failure reason; common codes `GPU_OOM`, `MEMORY_INSUFFICIENT`, `IMAGE_NSFW_BLOCKED`, `WORKER_RESTARTED_EXHAUSTED`, `IMAGEGEN_OUTPUT_MISSING` |

Progress phases: loading start 5%, loading complete 20%, sampling 20%–85% (linearly mapped by `step/totalSteps` with ETA reported), generation complete 85%, classification complete 90%, watermark complete 95%, output push complete 100%. When NSFW or watermarking is not enabled, the corresponding phase progress is still filled in automatically.

## Verify Result

- After submission the task first appears in the queue/task list, and its state transitions from `queued` through `leased → loading → running → postprocessing → succeeded`.
- After success, opening the preview shows the final image and allows PNG download; if snapshots are enabled, they can be viewed step by step in the "Intermediate snapshots" tab and are labeled "Not final result".
- When a source comparison image exists, "Source image / Compare" can be opened; tasks with a subject reference image show the generation reference image on the right side of the details.
- Failed tasks show the failure reason and error code; cancelled tasks eventually enter `cancelled`; hidden tasks appear only under "Hidden"; deletion applies only to failed/cancelled tasks.

## FAQ

- **No base model or variant is selectable**: confirm the base model is registered, pulled successfully, and has schedulable `text-to-image` variants; if not pulled or variants are missing, handle it under "Base Models" first and rescan.
- **"Base model variant is not schedulable or missing entry URL"**: usually caused by incomplete variant status/entry information or missing asset data; contact the administrator to check the variant's `storagePrefix`, `entryPath`, `entryDigest`, and scan results per `docs/ref/troubleshooting.md`.
- **Submission reports unsupported resolution / online worker does not support these task parameters**: lower width/height within the `maxResolution` reported by the worker, or wait for a worker supporting the corresponding resolution/LoRA/sampler/conditioning image to come online; if the backend cannot satisfy it, it returns `IMAGEGEN_NO_CAPABLE_WORKER`.
- **Queue is full / task keeps queuing**: the default queue limit is 50 (`MAAS_IMAGEGEN_QUEUE_MAX_LEN`); `queued` tasks do not fail due to wait timeout by default (`MAAS_IMAGEGEN_QUEUE_MAX_WAIT_SECONDS=0`), and tasks are retained when workers are busy or offline so users can cancel manually. If workers are completely offline, contact the administrator to check worker registration and runtime.
- **Failure reason is `GPU_OOM` / `MEMORY_INSUFFICIENT`**: these indicate insufficient GPU VRAM or insufficient node host/cgroup memory, respectively. First release resident model VRAM of idle workers on the Image Generation page or `/gpu`, stop other heavy tasks on the same card, or switch to a smaller model (such as SDXL) and reduce resolution/steps before retrying; `MEMORY_INSUFFICIENT` may also be a preflight failure when host memory protection is enabled. See the image generation memory and VRAM sections in `docs/ref/troubleshooting.md`.
- **Task fails with `IMAGE_NSFW_BLOCKED`**: global NSFW detection is enabled on the Settings page (`imagegen.nsfw.enabled`), and the classifier judged the content over threshold; if the classifier is not configured/unavailable it fails closed directly. Contact the administrator to confirm platform policy and threshold.
- **Generation reference image cannot be submitted after upload**: confirm the feature switch is enabled, the current model is in the allowlist, and the worker reports support for conditioning images; currently only 1 subject reference image is supported, with no multiple images/weights/mask/ControlNet/pose control. Reference images noticeably increase VRAM usage and latency, so ensure the node has sufficient VRAM.
- **LoRA error `PEFT backend is required`**: the worker image lacks `peft`, so upgrade to an image containing PEFT; a LoRA loading failure does not silently fall back to the base model and fails directly.
- **Task runs slowly or is affected by others**: a worker executes tasks serially; interactive tasks on a shared GPU (such as translation/inference) register interactive demand, and imagegen yields computation at sampling step boundaries, with a single yield cap of 120 seconds and a 900-second window accumulated budget of 180 seconds (adjustable via `IMAGEGEN_QOS_*`), so long task durations are affected by concurrent load. When GPU VRAM is insufficient, tasks may also wait for a GPU lease or fail.
- **Model residency and VRAM release**: after loading, the model is automatically unloaded after 180 seconds idle by default (`IMAGEGEN_IDLE_TTL_S=180`, `0` means resident); while resident it holds a `RESIDENCY` GPU lease (TTL 600 seconds, heartbeat 60 seconds) and reports actual VRAM; when the model is released, the lease moves via reconciliation from `RELEASING` to `RELEASED` or `ORPHANED`. Manual release only takes effect on idle workers.
- **Task state after worker restart**: tasks can be automatically recovered back to the queue, with retries controlled by a cap (default recovery limit 3 times, then `WORKER_RESTARTED_EXHAUSTED`); task attempts default to at most 2. Use "Retry" to create a new task when necessary.
- **Status shows "Cancelling" for a long time**: usually the worker is still loading the model and will abort at a checkpoint after loading completes; if it does not finish for a long time, contact the administrator to check worker logs or task lease reclamation.

## Related Documents

- Image Generation Task State Machine (ADR-0018)
- ImageGenWorker Runtime Protocol (ADR-0019)
- Image Generation Progress Contract
- [Deployment Environment Variable Specification](../ref/deploy-env.md)
- Image Generation Record: Reference Images, Qwen Single-Image Reference E2E
- [Model Playground](./16-model-playground.md)
- [Platform Troubleshooting](../ref/troubleshooting.md)
