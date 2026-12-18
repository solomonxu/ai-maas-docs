# Speech Center

[English](./12-speech.en.md) | [简体中文](./12-speech.md)

> Intended audience: Regular business users; speech service deployment and model catalog governance are the responsibility of admins
> Prerequisites: App Plane has `speech` enabled (compose profile `speech` or Helm `appPlane.speech.enabled=true`); `speech-service` and ASR/TTS workers are healthy; model catalog/voice files are mounted
> Verified version: Checked against the current repository code and APIs (2026-12)

## Overview

The Speech Center provides file-based asynchronous speech capabilities:

- **Speech Transcription (ASR)**: Record or upload an audio file, select a language or enable auto-detection, transcribe asynchronously and display the detected language, confidence, and text; supports copy, download, retry, and one-click carrying into translation or TTS.
- **Speech Synthesis (TTS)**: Enter short text, select language, voice, and speech rate, and synthesize WAV audio asynchronously; supports play, download, and re-synthesis.
- **History**: 30-day history for only the current user and only the Speech Center source (`source=center`), supporting filtering, playback, download, copy, delete, and clear.

The speech service accepts tasks, saves tasks and results, controls quotas/concurrency and cleanup via `speech-service`, while actual inference executes in `speech-asr-worker` (SenseVoiceSmall GPU / Whisper CPU) and `speech-tts-worker` (Kokoro / Piper CPU). The Chat app's dictation, voice messages, and reading aloud also reuse the same speech service, but are marked `source=chat` and do not enter Speech Center history.


![Speech center](../images/user-guide/en/speech.png)

*Figure 1: Speech center*

## Intended Audience and Prerequisites

- **Regular users**: Use ASR/TTS in the Speech Center and manage their own history and preferences.
- **Admins**: Deploy/enable App Plane `speech`, prepare model catalogs, adjust quota/concurrency/retention environment variables, maintain the language and voice registry, and run ASR quality gates.
- **Prerequisites**:
  1. Enable the `speech` profile or Helm `appPlane.speech.enabled=true`, and set `MAAS_APP_SPEECH_ENABLED=true` so the service catalog aggregates speech capabilities.
  2. Deploy/mount models: ASR needs the SenseVoiceSmall model directory (GPU scenario), auto-detection/trial languages need the faster-whisper directory (CPU); TTS needs the Kokoro cache and Piper voice directory (optional open_jtalk dictionary).
  3. Browser recording requires HTTPS or a localhost secure context; uploaded files must not exceed 50MB.
  4. Accounts in the speech service are constrained by daily quota and single-user concurrency leases per tenant+user.

## Page Entry Points

- Left navigation "App Center → Speech Center", path `/speech`.
- Three tabs at the top of the page: `Speech Transcription ASR`, `Speech Synthesis TTS`, `History`.
- Related entries: the speech service page in Model Playground (`/playground/speech/:serviceId`), dictation/voice messages/reading aloud in Chat, and text translation on the translation page (can be navigated to with ASR results carried in).

## Steps

### 1. Speech Transcription (ASR)

1. Enter the "Speech Transcription ASR" tab. Next to the page title the ASR capability status is shown (`ASR Available` / `ASR Under Evaluation` / `ASR Unavailable`).
2. Record or upload audio:
   - Supported formats: `wav`, `mp3`, `m4a`, `flac`, `ogg`, `webm`;
   - Per-file limits: no more than 5 minutes, no more than 50MB;
   - After upload you can preview/play locally and remove the audio.
3. Select a language:
   - "Auto-detect language" (`auto`) is enabled by default; at this time the language dropdown is disabled but still shows trial languages;
   - After disabling auto-detection, you can select a specific language in the grouped dropdown (common, recently used, Asian/Southeast Asian/South Asian/European/Middle East/Other catalog groups); recently used languages are remembered (max 3);
   - Languages marked "Trial" or `degraded` can also be submitted, but the result is marked "Trial · Proofreading Recommended"; some languages not in the catalog/quality gate may be hidden.
4. After upload, the page calls language pre-detection (`POST /api/v1/speech/asr/detect`) to show the detected language and confidence; detection only uploads a temporary object and deletes it immediately, does not create a task, does not take up history, and does not count against quota; failure is only a soft hint.
5. Click "Start Auto Transcription" or "Start Transcription" to submit the task; while processing you can click "Stop Transcription" to cancel. Task statuses are `queued`/`running`/`succeeded`/`failed`/`cancelled`.
6. In the "Transcription Result ASR" card, view:
   - Detected language and confidence, transcribed text;
   - Copy and download text;
   - "Next-step Suggestions": translate to the target language (navigate to the translation page, requires user click) or carry into TTS (pre-fill only, no automatic synthesis);
   - On failure the audio is retained and you can "Retry"; when encountering `ASR_NO_SPEECH` you can use "Auto-detect Retry" or "Change Language";
   - In history/task details you can expand "Task Details" to view task metadata.

### 2. Speech Synthesis (TTS)

1. Enter the "Speech Synthesis TTS" tab. Next to the title the TTS capability status is shown (`TTS Available` / `TTS Under Evaluation` / `TTS Unavailable`).
2. Enter the text to synthesize: required, length 1–200 characters (counted by character); the top right of the page provides "Clear".
3. Select a language:
   - "Auto-detect" text language is enabled by default (reuses the translation service `/detect`; switches only when confidence is high and the language is supported by TTS; on low confidence it keeps the manual selection, and unsupported languages block synthesis with a hint);
   - You can also manually select a language; the page displays by language group and remembers recently used and per-language voices.
4. Select a voice: choose from voices available for the current language; if the language or voice is in evaluation/candidate status it prompts "Evaluation stage, listening or proofreading recommended", and non-commercial voices prompt "For evaluation only or use after obtaining authorization".
5. Adjust speech rate: slider range `0.7–1.3`, step `0.1`, default `1.0`; click "Reset" to restore `1.0`.
6. Click "Synthesize Speech" to submit; during synthesis you can click "Stop Synthesis" to cancel. On success you can play, download WAV, and re-synthesize in the "Synthesis Result" card; below the result card you can expand "Task Details".

### 3. View and Manage History

1. Enter the "History" tab; the page notes "Retained 30 days · Visible only to me".
2. Supports filtering and pagination by type (All / Transcription / Synthesis) and status (Queued / Processing / Completed / Failed / Cancelled / Expired); the list shows task status, time, speech parameters, original/transcribed text, audio duration, and actions.
3. Actions:
   - ASR: copy, download transcribed text;
   - TTS: play, download audio, copy original text (original text is stored encrypted; if the server is not configured with the encryption key `MAAS_SECRET_KEY`, history may not show the original text, and the UI prompts "Original text unavailable (encryption key not configured)");
   - Single delete, clear all: after confirmation, immediately removed from history (logical delete) and deletes MinIO input/output objects, irreversible.
4. Only `source=center` records appear in history; `source=chat` tasks from the Chat app do not appear here and are cleaned up after 24 hours by default.

### 4. Language Catalog and Capability Status

1. The shared language catalog `shared/languages.json` is the single source of truth for language identity across TTS/ASR/translation, defining `code`, `aliases`, `nativeName`/`englishName`, `group` (`common/asian/southeast_asian/south_asian/european/middle_east/other`), `order`, and `capabilities` (`tts/asr/translation`).
2. The current P0 catalog union is 49 languages: TTS 46, ASR 41 (excluding `auto`), translation 48 (translation gap `yue`; ASR gaps relative to TTS are `cy/et/eu/kk/ku/lv`). Service status, engine, voice, models, and licenses are still managed by their respective registries:
   - ASR catalog: `asr-languages.json` (`serviceId`, `language`, `engine`, `status`, `maxAudioSeconds`, `group`, `order`, `aliases`, etc.);
   - TTS catalog: `tts-voices.json` (language service, voice `voiceId`, engine, status, license `commercialUse`, default voice, etc.).
3. Service statuses:
   - `ready`: officially available (currently ASR `zh-CN`/`en` and the first batch of major TTS languages);
   - `degraded`: under evaluation/trial (e.g. ASR `ja/ko/yue/auto` and multiple batches of extended trial languages), marked "Trial/Under Evaluation" in the UI, results need proofreading;
   - `unavailable`: currently unavailable.
4. Engine routing: ASR explicit `zh-CN`/`en`/`ja`/`ko`/`yue` use SenseVoiceSmall (GPU); `auto` and other trial explicit languages use faster-whisper (CPU). When `auto`'s first result is empty, VAD is disabled and it retries once; when an explicit language result is empty it falls back once more with Whisper `auto`; if still empty it returns `ASR_NO_SPEECH`. TTS uses Kokoro for Chinese and mostly Piper for the rest (including non-commercial voices enabled on demand and compliant with licenses).

### 5. Admin: Enable, Quota, and Quality Gate

1. **Enable/Disable**: For Compose use `docker compose --profile speech up -d`; to stop use `docker compose --profile speech stop speech-service speech-asr-worker speech-tts-worker`, retaining data by default. For Helm use `--set appPlane.speech.enabled=true`. When not enabled, gateway speech routes are not registered and the speech service catalog entry is not shown.
2. **Key configuration**:
   - File size and retention: `SPEECH_MAX_INPUT_BYTES` (default 52428800), `SPEECH_RESULT_TTL_HOURS` (default 720, i.e. 30 days), `SPEECH_CHAT_RESULT_TTL_HOURS` (default 24);
   - Audio seconds quota: `SPEECH_DAILY_AUDIO_SECONDS` (default 3600, counted per tenant+user+calendar day; value ≤0 means unlimited);
   - Concurrency leases: `SPEECH_ASR_LEASE_SECONDS` (default 300), `SPEECH_TTS_LEASE_SECONDS` (default 600);
   - Cleanup: `SpeechJobCleanupScheduler` scans expired terminal tasks every 10 minutes, deletes objects, and sets status to `expired`;
   - ASR worker idle unload, timeout, and concurrency: `SPEECH_ASR_IDLE_UNLOAD_SECONDS`, `SPEECH_ASR_JOB_TIMEOUT_SECONDS`, `SPEECH_ASR_MAX_CONCURRENT_JOBS`, Whisper mount path, etc.
3. **GPU and QoS**: In GPU mode, the ASR worker, when leases are enabled, holds a process-level `WORKER_BASE` base lease (default about 512MiB configured) and a SenseVoice `RESIDENCY` model residency lease (default about 2048MiB configured), renewing by heartbeat and releasing when idle/exiting; during model loading and SenseVoice transcription it registers `INTERACTIVE` demand (`SPEECH_ASR_GPU_QOS_ENABLED`, `SPEECH_ASR_GPU_QOS_URI`, `SPEECH_ASR_GPU_QOS_TTL_S`, `SPEECH_ASR_GPU_QOS_PRIORITY`, `SPEECH_ASR_GPU_QOS_DEADLINE_MS`), used to prioritize interactive speech under GPU sharing. The Whisper CPU path does not register GPU leases, avoiding contention with GPU tasks. The TTS worker is a CPU resource.
4. **ASR quality gate**: Synthetic audio (Batch 1/2/3) is only for initial screening and cannot directly promote to `ready`; do not add ASR languages or change `degraded` to `ready` before completing human/noise/terminology sample regression. Each language needs at least 10–20 samples covering human, noise, and professional terminology, recording CER/WER, detection accuracy, failure rate, and p50/p95. Regression and gate commands:

```bash
python3 deploy/scripts/asr-quality-regression.py \
  --fixture quality/asr-cases.json --out /tmp/asr-quality.json

# trial admission
python3 deploy/scripts/check-asr-quality-gate.py \
  --report /tmp/asr-quality.json \
  --min-samples 10 --min-language-accuracy 0.8 \
  --max-cer 0.25 --max-wer 0.35 --max-failure-rate 0.1

# ready promotion (stricter, and requires 20% manual spot check)
python3 deploy/scripts/check-asr-quality-gate.py \
  --report /tmp/asr-quality.json \
  --min-samples 20 --min-language-accuracy 0.95 \
  --max-cer 0.15 --max-wer 0.25 --max-failure-rate 0.05
```

## Field and Parameter Reference

### Submission Parameters

| Scenario | Field | Description | Required | Default/Constraints |
|---|---|---|---|---|
| ASR | `file` | Audio file | Yes | `wav/mp3/m4a/flac/ogg/webm`, ≤5 minutes, ≤50MB |
| ASR | `language` | Language code or alias | No | Default `auto`; supports alias normalization (e.g. `zh-CN`, `ja-JP`, `yue`, `auto`); unsupported returns 400 |
| ASR | `idempotencyKey` | Idempotency key | No | Same user + same key returns the existing task |
| ASR | `source` | Task source | No | Default `center`; only `center`/`chat` supported |
| TTS | `text` | Text to synthesize | Yes | 1–200 characters |
| TTS | `voiceId` | Voice ID | No | Uses default Chinese voice when empty; unsupported voice returns 400 |
| TTS | `speed` | Speech rate | No | Default `1.0`, range `0.7–1.3` |
| TTS | `idempotencyKey` / `source` | Idempotency key and source | No | Same as above |

### Task Response and Status

| Field | Description |
|---|---|
| `jobId` / `mode` | Task ID; mode `asr` or `tts` |
| `status` | `queued`, `running`, `succeeded`, `failed`, `cancelled`, `expired` |
| `progress` / `queuePosition` | Progress (queued 0, running 50, terminal 100) and queue position |
| `voiceId` | Voice ID used by TTS |
| `input.bytes` / `input.durationMs` | Input size and duration (ASR or TTS input information) |
| `result.transcript` | ASR transcribed text |
| `result.detectedLanguage` / `detectedLanguageProbability` | ASR detected language and confidence (probability) |
| `result.text` | TTS original text (returned decrypted according to permissions in history/details) |
| `result.audioSeconds` | Actual audio seconds (TTS output or ASR input) |
| `artifact` | TTS output: `artifactId`, `format` (`wav`), `contentType` (`audio/wav`), `sampleRate`, `durationMs`, `bytes`, `synthetic`, `expiresAt` |
| `error.code` / `error.message` | Failure error code and description, e.g. `ASR_NO_SPEECH`, `LEASE_EXPIRED` |
| `createdAt` / `finishedAt` / `expiresAt` | Creation, finish, and expiration times |

### Quota, Concurrency, and Cleanup Rules

| Rule | Description |
|---|---|
| Daily audio seconds quota | `audio_second` field of Redis key `maas:console:usage:{tenant}:{user}:{date}`; default 3600 seconds per user per day; not shared across users |
| TTS hold/settlement | Holds `ceil(chars/3)+5` on submission, refunds or charges the difference based on actual audio seconds on success; full refund on failure/cancellation |
| ASR settlement | No hold on submission; on success charges the actual duration returned by the worker; no charge on failure/cancellation |
| Single-user concurrency | Redis `maas:speech:lease:{tenant}:{user}` value is jobId; ASR default 300 seconds, TTS default 600 seconds TTL; only one speech task is allowed per user at a time, conflict returns `SPEECH_BUSY` |
| Over-limit error | Insufficient quota returns `MODEL_SERVICE_QUOTA_EXCEEDED` (HTTP 429) |
| Task reclamation | Expired leases while running are reclaimed by the reaper as `failed/LEASE_EXPIRED`, cancelling the worker, deleting objects, refunding, and releasing the lease |
| TTL and expiration | Speech Center task results default to 720 hours (30 days); Chat `source=chat` tasks default to 24 hours; every 10 minutes expired terminal tasks are cleaned and status set to `expired`, and expired audio cannot be downloaded |

## Verify Result

1. ASR: After uploading audio the left side shows an audio preview with duration/size; after clicking start transcription the right result card shows transcribed text, detected language, and confidence; copy/download work, and on failure you can retry or see a clear error code.
2. TTS: On successful synthesis a playable WAV is generated; the downloaded file name includes language, voice, and date; the history page can play/download and shows duration and size.
3. Language and capability: The top ASR/TTS status badges match actual availability; the language dropdown displays by group and includes "Trial" marks; `auto` auto-detection can return the detected language.
4. History: Only shows the current user's `source=center` records; filtering/pagination work; after single delete or clear, records and audio are no longer accessible.
5. Governance: Exceeding the daily quota returns a 429 quota error; when the same user submits two tasks consecutively the second returns `SPEECH_BUSY`; tasks past the retention period become invisible/undownloadable in history.
6. Deployment: After `docker compose --profile speech up -d`, `speech-service` is healthy and ASR/TTS worker `/readyz` passes; after disabling speech, other Core features are unaffected.

## FAQ

- **Speech Center shows "ASR/TTS Unavailable"**: Check whether the `speech` profile is started, whether `MAAS_APP_SPEECH_ENABLED` is true, whether worker `/readyz` passes, and whether the model directories (SenseVoice, faster-whisper, Kokoro, Piper) are mounted.
- **ASR returns `ASR_NO_SPEECH`**: The audio is silent or too short to recognize text; click "Auto-detect Retry" or "Change Language", or replace with audio containing clear human voice.
- **Auto-detection is very slow or fails**: `auto` uses CPU faster-whisper; short audio usually takes 1–3 seconds but is slower under high load; confirm the Whisper model directory is mounted. When you need an explicit language and speed, disable auto-detection and select a formal language (Chinese/English use SenseVoice).
- **A language shows "Trial" or results need proofreading**: That language is in the `degraded` evaluation stage and has not yet passed the ready quality gate; for formal content, proofread or switch to Chinese/English. Languages that failed validation such as `bn/te` have been hidden from the selection entry.
- **Prompts "Today's speech quota is insufficient"**: The user's daily audio seconds quota has been reached (default 3600 seconds, adjustable via `SPEECH_DAILY_AUDIO_SECONDS`); wait until the next day or have an admin adjust the configuration. TTS failures/cancellations are refunded, but holds affect available balance before settlement.
- **Prompts `SPEECH_BUSY`**: Only one speech task is allowed per account at a time; wait for the current task to finish, cancel it, or wait for lease expiry reclamation and retry.
- **Synthesis reports text too long/invalid speech rate**: TTS text limit is 200 characters, and speech rate must be within `0.7–1.3`.
- **Cannot see the just-made voice in history**: Speech Center history only shows `source=center` and only your own; speech tasks from Chat are `source=chat`, retained 24 hours and not in Speech Center history. Also, tasks past the retention period or in expired status are not shown in the history list.
- **Historical TTS original text shows "Original text unavailable"**: The server is not configured with `MAAS_SECRET_KEY`, so history cannot decrypt the original text; after configuration, new tasks display normally.
- **Audio download returns 404/expired**: The task or output exceeded TTL and was cleaned up/set to `expired`; re-synthesize or re-transcribe.
- **Browser cannot record**: Access via HTTPS or `http://localhost` and allow microphone permission; you can also upload a file instead.

## Related Documents

- Shared Language Catalog and Validation
- ASR Quality Gate
- Speech Internal Contract
- TTS Engine Pluggable Contract
- SpeechClient Phase 1 Design
- Optional Application Plane App Plane
- Speech Center, History, and Chat Voice Enhancement Record
- ASR Multilingual Support Record
- ASR Closeout Freeze and Quality Gate Record
- [Chat](./11-chat.md)
- [Model Playground](./16-model-playground.md)
- [Platform Troubleshooting](../ref/troubleshooting.md)
