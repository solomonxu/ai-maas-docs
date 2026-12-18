# Translation

[English](./13-translation.en.md) | [简体中文](./13-translation.md)

> Intended audience: business users, algorithm engineers, tenant operators
> Prerequisites: signed in to the platform; the tenant can access the translation service and gateway routes; high-quality/standard modes depend on `translation-llm-worker`, while CPU engines depend on `translation-worker`
> Verified version: current repository implementation (48 languages, 2256 ordered directions; `TranslationView.vue` and `translation-service`)

## Overview

The Translation page provides private-deployment multilingual translation of short texts. It offers source/target language selection, route hints for direct translation or pivoting via English, automatic source-language detection, quality/resource mode selection, glossaries, asynchronous jobs, long-text chunking, quality feedback, and local history.

The page only shows the available languages and directions actually returned by the running service; by default it starts with `简体中文 → English`, prefers direct routes, and pivots via English when no direct route exists. Translation requests are never sent automatically; the user must click "Translate" or press `Ctrl/⌘ + Enter` to submit. Translation API responses set `Cache-Control: no-store`, runtime logs do not record source text, and translation quality feedback does not accept source or translated text either.

Relationship with other chapters: in the Speech Center, clicking "Go to Translate" on an ASR result brings the text and language suggestion into this page (prefill only, no automatic translation); message translation in Meta Chat is performed by `chat-service` calling the translation service and does not use this page's UI.


![Translation application](../images/user-guide/en/translation.png)

*Figure 1: Translation application*

## Entry Points

- Left navigation "Translation", or visit `/translation` directly.
- "Go to Translate" on the ASR result card in the Speech Center: carries the `text`, `source`, and `target` query parameters to prefill the source text and languages.
- API endpoints: `GET /api/v1/translation/languages`, `GET /api/v1/translation/glossaries`, `POST /api/v1/translation/detect`, `POST /api/v1/translation/translate`, `POST /api/v1/translation/jobs`, `GET/DELETE /api/v1/translation/jobs/{id}`, `POST /api/v1/translation/feedback`.

## Steps

1. Select the source and target languages. Languages are grouped into "Common, Asian, Southeast Asian, South Asian, European, Middle East, Other"; target languages are labeled "via English" or "quality degraded". Click the swap button in the middle to swap the languages; the button is clickable only when the reverse route is available, and when there is an existing translation it is filled as the new source text and the result is cleared.
2. Turn "Auto-detect source language" on/off as needed (on by default). 500 ms after input stops, `/api/v1/translation/detect` is called using only the first 2000 characters; on high confidence the source language is switched automatically, while on low confidence or detection failure the current source language is kept with a prompt to select manually. Manually changing the source language automatically turns off auto-detection.
3. Turn "Allow pivot via English" on/off as needed (on by default, hidden when the source language is English). When on, both direct and pivot targets are listed; when off, only direct targets remain, and the current target is cleared with a prompt if it cannot be reached directly. The route bar shows the actual chain name (e.g., `日本語 → English → Français`) and a "Direct / Via English" badge.
4. Select a mode: `Auto` (default, prefers standard, then fast, then high), `Fast`, `Standard`, `High-quality`. The dropdown only shows enabled modes actually supported by the current target; the mode affects resource usage and latency.
5. If glossaries are configured on the service, select a glossary profile. Each option shows its name and term count; common profiles include `all` (all terms), `general` (general), `business` (business), `heritage` (cultural heritage), `automotive` (automotive/new energy), `dance` (dance/culture), `korean` (Korean culture), subject to what the service returns. The selection is used to control terminology/proper-noun consistency; an unknown glossary makes the backend return `INVALID_GLOSSARY`.
6. Enter text in the source box (up to 5000 characters) and click "Translate" to submit:
   - For short text with an effective mode of "Fast", the synchronous API is used, requesting sequentially in 1200-character chunks, showing the number of completed segments, and allowing cancellation;
   - In other cases (default Auto/Standard/High-quality modes, or text longer than 300 characters), an asynchronous job is used; after submission the status is polled once per second and can be cancelled while in progress.
7. View the translation. The result area shows the route, quality risk (`Quality may degrade`), effective mode, elapsed time, and character count; click "Copy" to copy the translation, and click "Details" to view the full route, glossary, requested mode → effective mode, engine, whether a fallback engine was used, elapsed time, request ID, and the per-engine attempt chain `fallbackChain`.
8. If the translation is unsatisfactory, click "Report issue" and choose a type (meaning error, terminology/proper noun, grammar/tone, format/line break, other), optionally enter a description of up to 500 characters, and submit. Feedback uploads only metadata such as direction, route, engine, quality status, mode, glossary, issue type, and description—not source or translated text.
9. Open "History" in the top-right corner to view successful translation records saved in the current browser; you can search by source/translation keyword, filter by source/target language, reuse parameters, delete a single record, or clear all. History keeps up to 500 records and is stored only in the local browser.
10. After changing the source text, language, mode, pivot, or glossary, the old result is marked "Parameters changed, please translate again", and you can click "Translate again"; on error the source text is retained and "Retry" is shown.

## Field Reference

| Field | Description | Required | Default |
|---|---|---|---|
| Source language | Source text language; may be updated by auto-detection | Yes | `zh-CN` or last preference |
| Target language | Translation language; limited by direct/pivot routes and available modes | Yes | `en` or last preference |
| Mode | `auto` / `fast` / `standard` / `high`; displayed in the UI as Auto/Fast/Standard/High-quality | Yes | `auto` |
| Allow pivot via English | Whether `source → en → target` is allowed when there is no direct route | No | On |
| Auto-detect source language | Whether to detect the source language automatically from input | No | On |
| Glossary | Glossary profile ID returned by the service | No | Default profile returned by the service |
| Source text | Text to translate, up to 5000 characters per request | Yes | Empty |
| Translation | Translation result, supports copying and history reuse | — | Empty |
| Feedback issue type | `meaning` / `terminology` / `grammar` / `format` / `other` | Required when submitting feedback | Empty |
| Feedback note | Up to 500 characters; source/translated text is not accepted | No | Empty |

Result field descriptions:

| Field | Description |
|---|---|
| `route` | `direct` (direct), `pivot` (via English), `identity` (same language, no translation needed) |
| `via` | Pivot language; `null` for direct routes |
| `engine` | Actual engine name (e.g., `argos`, `llm`, `pivot:argos+argos`) |
| `qualityStatus` | `enabled` / `degraded` / `disabled`; `degraded` shows "Quality may degrade" |
| `modeRequested` / `modeEffective` | Requested mode and final effective mode |
| `fallbackUsed` / `fallbackReason` / `fallbackChain` | Whether fallback occurred, reason, and route/engine/status/elapsed time/error code for each engine attempt |
| `requestId` / `processingTimeMs` / `charCount` | Request ID, elapsed time, character count |
| `glossary` | Glossary ID used this time |

Async job states: `QUEUED`, `WAITING_GPU`, `RUNNING`, `FALLBACK`, `SUCCEEDED`, `FAILED`, `CANCELLED`. By default, an async job switches to a non-LLM CPU engine (Argos/OPUS/M2M100) if a GPU/LLM call does not complete within 30 seconds, with `fallbackUsed=true` and `fallbackReason=GPU_TOKEN_TIMEOUT`; this strict degradation can be disabled via deployment configuration.

## Verify Result

- A translation appears after submission; the result area shows route, mode, elapsed time, and character count; "Quality may degrade" is shown only when `degraded`.
- Click "Details" to confirm the engine and mode are as expected; pivot requests have the route `source → en → target`; on fallback, `fallbackChain` contains the failed attempts and reasons.
- Chunked long-text translation shows `completed/total segments`; after cancellation, completed segments are kept with a prompt and are not written to history.
- After refreshing the page, preferences such as language, mode, pivot, auto-detection, and glossary remain; history records can be searched/reused/deleted.

## FAQ

- Translate button disabled: check whether the source text is empty, the target is available, and the corresponding mode exists; the page shows the reason for disabling.
- Some directions only have "via English": this means the current service has no direct model; after turning off pivot, that direction becomes unavailable. Pivot results are a normal capability but display a quality risk.
- "Quality may degrade" is shown: that direction/mode is marked `degraded`, commonly for pilot languages, Argos/OPUS, or fallback to a CPU engine; manual review is recommended for terminology and tone, using "High-quality" and warming up the model when necessary.
- After submitting, it stays on "Waiting for GPU resources" or "Translating": you can cancel and retry from the async job state; check `translation-llm-worker` and GPU lease status, or contact the administrator and see `docs/ref/translation-runbook.md`. Async jobs automatically degrade to CPU after 30 seconds.
- Long-text translation is incoherent across segments or slow: frontend chunking by paragraph/punctuation reduces cross-segment context; important long texts need manual review, and a single source text cannot exceed 5000 characters.
- Errors `MODEL_NOT_READY`, `QUEUE_TIMEOUT`, `UNSUPPORTED_LANG_PAIR`, `MODE_UNAVAILABLE`, `INVALID_GLOSSARY`, `TEXT_TOO_LONG`: these relate respectively to translation service initialization/queueing, the current language pair or mode not being enabled, an invalid glossary ID, and overly long text; check the error message or contact the administrator to inspect the translation runtime.
- Feedback submission fails: when the service returns `FEEDBACK_UNAVAILABLE`, the feedback file is usually not writable; retry later or contact the administrator. Feedback does not contain source/translated text, and sensitive information should not be entered in the note.
- Language support is subject to the service catalog: currently 48 languages and 2256 ordered directions (including direct and via-English); language quality/license status is determined by the server-side manifest, and deployment must warm up the required models and Argos language packs per `docs/ref/translation-runbook.md`.
- Known quality/license limitations: pilot languages mostly use Argos direct routes or pivoting via English, and real business corpora have not yet been fully accepted; the Japanese Argos license is still marked UNVERIFIED; the current license gate is warning mode rather than hard blocking; M2M100 Japanese/Korean direct quality is better than Argos, but proper nouns and honorifics still require post-processing and this does not equate to passing production acceptance.

## Related Documents

- Translation Service Runbook and Rollback
- Shared Language Catalog and Validation
- Translation Tool Interaction Design
- [Speech Center](./12-speech.md)
- [Meta Chat](./11-chat.md)
- [Platform Troubleshooting](../ref/troubleshooting.md)
