# Chat

[English](./11-chat.en.md) | [简体中文](./11-chat.md)

> Intended audience: Regular business users; external LLM and role settings require a tenant admin/platform admin
> Prerequisites: App Plane has `chat` enabled (compose profile `chat` or Helm `appPlane.chat.enabled=true`); the user is logged in; voice requires `speech` enabled and ASR/TTS workers ready; text-to-image requires image generation capability enabled
> Verified version: Checked against the current repository code and APIs (2026-12)

## Overview

Chat is the platform's built-in multimodal demonstration application, providing human-AI conversations (built-in role cards), same-tenant human-to-human conversations, streaming text replies, voice messages and dictation, TTS playback, AI image generation, AI draft composition, cross-language translation, and AI delegation (auto-reply/demo delegation). It provides REST and SSE APIs via `chat-service`, and calls `speech-service`, image generation (`serving-service`), `translation-service`, and platform/external OpenAI-compatible LLMs as needed.

The application does not start with Core by default, and capabilities may degrade depending on deployment configuration:

- When voice is unavailable it automatically falls back to plain text; when image capability is unavailable the "Generate Image" entry is disabled and shows the reason;
- Text replies and voice/images are decoupled pipelines: text is generated and retained first, TTS failure does not swallow the text, and images are independent asynchronous tasks that do not block the main conversation;
- A conversation allows at most one active turn at a time, and the client can queue 1 locally; SSE disconnection does not cancel the task, and reconnection fills in by event sequence number.

For related protocols and design, see Chat App Protocol, SSE Protocol, State Machine, and Chat M0 Scope.


![Chat application](../images/user-guide/en/chat-app.png)

*Figure 1: Chat application*

## Intended Audience and Prerequisites

- **Regular users**: Start conversations, send text/voice/image messages, translate, read aloud, AI drafts, AI delegation, and maintain personal voice preferences and avatar.
- **Tenant admins**: Enter "Model Settings" to configure external LLM, confirm data egress, and adjust role models and role personas.
- **Platform admins**: Additionally manage the external domain allowlist (`/api/v1/chat/external-allowlist`).
- **Prerequisites**:
  1. The tenant has enabled App Plane `chat` and gateway routing is available; the page can open `/apps/chat`.
  2. Voice capability requires `MAAS_APP_SPEECH_ENABLED=true` and healthy `speech-service` and ASR/TTS workers; image capability requires `MAAS_APP_IMAGEGEN_ENABLED=true` and an available worker in the image generation queue.
  3. Browser recording requires HTTPS or a secure context such as `http://localhost`, and microphone permission granted.
  4. External LLM requires an admin to first complete data egress confirmation, configure base URL/model/API Key, and ensure the domain is in the platform allowlist.

## Page Entry Points

| Page | Path | Description |
|---|---|---|
| Chat | `/apps/chat` | Left role/conversation list, right conversation and input area |
| Model Settings | `/apps/chat/settings` | Entry visible only to `PLATFORM_ADMIN`/`TENANT_ADMIN`; manages external LLM, role models/personas, allowlist, and audit |

The top capability bar of the page shows the tri-state "Transcription / Voice / Image Generation" and "Demo Mode/Standard Mode"; the sidebar supports adjusting the conversation list width, searching same-tenant users to start human conversations, cleaning empty conversations, and viewing recently deleted.

## Steps

### 1. Select a Role and Manage Conversations

1. In the left "Chat Role" dropdown, select a built-in role and click `+` to create a new bot conversation with the current role.
2. The left conversation list shows the latest message, message count, and bot/human online status; click a conversation to switch and load history messages (supports scrolling up to load older messages).
3. Click "Chat with Someone": enter a username or nickname to search same-tenant users and select one to create a human conversation (`kind=HUMAN`); human conversations support exchanging text, images, and voice, showing online/offline, read/unread, and voice played status.
4. Bot conversations support deletion (soft delete): within 120 seconds after deletion you can click "Undo", or restore from "Recently Deleted". "Clean Empty Conversations" deletes bot conversations with no user messages (also provides undo). Human conversations do not provide a deletion API.
5. Conversation/message/attachment retention is controlled by `MAAS_CHAT_RETENTION_DAYS` by default (default 30 days), and background cleanup runs periodically according to the configuration.

### 2. Send Text Conversations

1. In the input area, select text mode and enter content (single message limit 4000 characters), supporting Markdown and a toolbar (bold, italic, code, link, preview); `Enter` sends, `Shift + Enter` inserts a newline.
2. Select the message language in the language dropdown: `Auto Detect`, Chinese, English, Japanese (`auto`/`zh-CN`/`en-US`/`ja-JP`).
3. After clicking "Send", the page subscribes to the conversation SSE to display streaming generation status (thinking/generating/retrying); after the message completes you can copy, view original/rendered, translate, and read aloud.
4. If the current conversation already has an active turn, the UI prompts and allows queueing 1 locally (coordinated across tabs via BroadcastChannel); multi-tab contention or server conflict returns `CHAT_TURN_BUSY`, and you can retry later.
5. On reply failure, the user message is retained and you can click "Retry"; retry reuses the original user message without adding a duplicate question.
6. The conversation header can toggle "Translate" and "Speak": when translation is enabled, messages asynchronously generate target-language translations, supporting expand/collapse, copy translation, read translation aloud, and manual translation retry; you can also manually click "Translate" in a single message's actions.

### 3. Use Voice Input, Voice Messages, and Playback

1. **Voice dictation** (text mode): Click "Dictate" to open the recording/upload panel; after recording or uploading audio it is transcribed, and the result is inserted into the input box but not sent automatically; the button is disabled with a hint when ASR is unavailable.
2. **Voice message** (voice mode): Switch to "Voice" mode, hold/use the recording control to record (max 60 seconds), or use upload as a fallback; you can check "Voice Reply". After sending, the original audio, transcription status, and text reply are shown; text arrives first and voice later; on TTS failure it prompts "Text retained, voice generation failed".
3. Below a message you can play the original/synthesized voice and view the voice played status; the voice playback bar can pause, resume, stop the current, or stop all, and shows the queue length.
4. Click "Voice Settings" in the conversation header to adjust account-level voice preferences:
   - Voice (selected by current account preference and message language), speech rate (default `1.0`);
   - Auto-play peer voice/my voice, auto-read peer text/my text, allow voice download;
   - My native language, second language, my persona;
   - My avatar: upload JPEG/PNG or fill in an `http(s)` avatar URL.
5. Autoplay is restricted by browser gestures; when blocked it prompts to click to play the voice; when a language has no available reading voice it prompts "No reading voice available for this language".

### 4. Generate AI Images and Send Images

1. In text mode, click "Generate Image" to open the generation panel: enter a prompt or fill in supplementary requirements, click "AI Rewrite" to let the model suggest/rewrite the prompt, confirm, and click "Generate Image" to submit.
2. Images are shown in an independent asynchronous card with status: `queued`/`running`/`succeeded`/`failed`/`cancelled` and progress; supports "Refresh Status", "Cancel", and "Regenerate". Image failure does not affect text conversation; default demo parameters are controlled by environment variables (default 512×512, 4 steps).
3. Generated images carry an "AI Generated" label and can be enlarged for viewing.
4. In human conversations, click "Image" in the input area to select a local image to send: only JPEG/PNG, max 10MB per image.

### 5. Use AI Draft Composition

1. In a bot conversation, click "AI Draft", enter the content you want to express and select a style (Concise/Formal/Colloquial), then click "Generate Draft".
2. The draft is shown in an "AI Draft · Pending Confirmation" bubble with an expiration time (default 24 hours), visible only to yourself; you can "Edit", "Save", "Send", and "Discard".
3. Drafts cannot be sent while a reply is in progress; if a draft has been sent/discarded/expired, a conflict error is returned and it must be regenerated.

### 6. Enable AI Delegation

1. **Human conversation**: Click "AI Delegation" in the conversation header, select the duration (30/60/120 minutes), max auto-reply turns, speaking style (Concise Direct/Professional Restrained/Relaxed Colloquial), max characters per message, and delegation persona/habits, then confirm to enable.
2. **Bot conversation**: The corresponding entry is "AI Auto Conversation Demo"; first send a message to start, after which AI automatically continues after the bot replies; the UI notes that the regular maximum is 30 minutes or 10 turns, with a hard limit of 60 minutes/20 turns.
3. During delegation, AI automatically sends replies: the message sender is still the delegator, the message carries an "AI Delegation" label visible to the peer, and delegated voice uses the delegator account's TTS voice/speech rate. The current UI delegation is `AUTO` auto-send, applies only to the current conversation, and handles text only.
4. Sending a message yourself or clicking "Take Over" immediately ends delegation; expiry, turn exhaustion, or consecutive failures also end it. Delegation statuses include `ACTIVE`, `EXPIRED`, `REVOKED`, `EXHAUSTED`, `FAILED`.
5. Click "AI Delegation History" in the conversation header to view history: start/end time, turns used, status, and end reason.

### 7. Configure Model Settings (Admins)

1. Users with administrative permissions click the sidebar settings icon to enter `/apps/chat/settings`.
2. **Data egress**: Enabling external LLM requires secondary confirmation, after which `egressAckedAt` is recorded; disabling external takes effect immediately. Platform default endpoints do not go through external.
3. **External configuration**:
   - Click "Add Configuration" and fill in name, Base URL (must start with `http://`/`https://`, do not include `/chat/completions`, appended automatically by the client), model, API Key (encrypted storage; the list only shows whether it is saved), and set it as default;
   - Presets can be used for quick fill; preview the final request URL before saving; supports connectivity testing, setting as default, editing, and deleting;
   - The hostname of the Base URL must be in the platform allowlist, otherwise saving fails.
4. **Role models**: For each role, select `PLATFORM` (platform default, forced platform), `TENANT_DEFAULT` (tenant default external/platform), or `EXTERNAL` (specified configuration); switching to external requires secondary confirmation of data egress. You can edit the role persona (name, nationality, age, native language, second language, catchphrase whitelist, second-language max characters, primary language proportion, travel, interests, personality, max characters per message, whether tables are allowed, language policy, etc.).
5. **Platform Allowlist** (platform admins only): Add/remove allowed external domain hosts.
6. **Audit**: The bottom of the page shows the latest 30 model-setting-related audit records (time, operator, action, details, without plaintext Key).
7. When external is unavailable it reports an explicit error and does not silently switch back to the platform; you can manually switch back to `PLATFORM` or fix the configuration.

## Field and Parameter Reference

### Conversation and Message Fields

| Field | Description |
|---|---|
| `conversation.kind` | `BOT` bot conversation or `HUMAN` human conversation |
| `conversation.botCode` / `botName` | Bot role code/name |
| `conversation.peerOnline` / `unreadCount` | Human conversation online status and unread count |
| `conversation.autoTranslate` / `autoSpeak` | Conversation-level auto-translate/auto-speak toggle |
| `message.status` | `streaming`, `completed`, `failed` |
| `message.language` | Source language code (e.g. `zh-CN`, `en`) |
| `message.translations[]` | Translation list: `targetLanguage`, `content`, `status` (`PENDING`/`READY`/`FAILED`), `engine`, `errorMessage` |
| `message.attachments[]` | Attachments: `AUDIO_ORIGINAL` (original voice), `TTS_AUDIO` (synthesized voice), `IMAGE` (image), including `segmentIndex`, `contentType`, `bytes`, `hasThumbnail` |
| `message.deliveryStatus` | Draft message status: `sent`, `draft`, `discarded` |
| `message.generatedBy` | `HUMAN` or `AI`; AI delegation/auto-reply/image generation related messages carry a label |
| `message.imageStatus` / `imageProgress` | Image task status `queued`/`running`/`succeeded`/`failed`/`cancelled` and progress |
| `message.draftExpiresAt` | AI draft expiration time (default 24 hours after generation) |

### Capability Detection and Errors

| Capability Status | Meaning |
|---|---|
| `available` | Downstream ready, entry available |
| `degraded` | Available but limited/busy (e.g. image generation worker busy), entry can still be attempted |
| `unavailable` | Unavailable, entry disabled and shows the reason |

Capability detection is returned by `GET /api/v1/chat/capabilities` (10-second cache); `reason` examples include `DISABLED`, `SPEECH_SERVICE_DOWN`, `ASR_WORKER_NOT_READY`, `TTS_WORKER_NOT_READY`, `SERVING_SERVICE_DOWN`, `NO_WORKER`, `QUEUE_FULL`, `WORKERS_BUSY`. Common API error codes: `CHAT_TURN_BUSY`, `CHAT_QUOTA_EXCEEDED`, `CHAT_SSE_CONNECTION_LIMIT`, `CHAT_CAPABILITY_UNAVAILABLE`, `CHAT_PROVIDER_ERROR`, `CHAT_STAGE_TIMEOUT`, `CHAT_ARTIFACT_EXPIRED`, `CHAT_RESUME_EXPIRED`.

### Voice Preference Fields (Account-level)

| Field | Description |
|---|---|
| `ttsVoiceId` / `ttsSpeed` / `ttsLanguage` | Reading voice, speech rate, language preference |
| `autoPlayVoiceSelf` / `autoPlayVoicePeer` | Auto-play my/peer voice |
| `autoReadTextSelf` / `autoReadTextPeer` | Auto-read my/peer text aloud |
| `allowDownload` | Allow downloading voice |
| `translateTarget` / `autoTranslate` | Translation target language and auto-translate toggle |
| `nativeLanguage` / `secondaryLanguage` / `userPersona` | Native language, second language, my persona |
| `delegationStyle` / `delegationPersona` / `delegationMaxChars` | Delegation speaking style, persona, max characters per message |

### AI Delegation Fields

| Field | Description |
|---|---|
| `mode` | `AUTO` auto-reply (current UI flow); `SUGGEST` is a protocol-reserved mode |
| `status` | `ACTIVE`, `EXPIRED`, `REVOKED`, `EXHAUSTED`, `FAILED` |
| `durationMinutes` | Authorization duration; bot demo delegation max 60 minutes |
| `maxTurns` | Max auto-reply turns, protocol range 1–20; default 5 turns for human, 10 for bot; bot demo max 20 turns |
| `usedTurns` / `expiresAt` | Turns used and expiration time |
| `startSeq` / `endSeq` / `endReason` | Start/end sequence numbers in the conversation message stream and end reason, used for timeline display |

### SSE, Quotas, and Limits

- **SSE endpoint**: `GET /api/v1/chat/conversations/{conversationId}/events`, replays durable events from the acknowledged sequence number using the `Last-Event-ID` header (or `?lastEventId=` fallback); `message.delta`/`media.progress` are best-effort and not guaranteed to replay; on disconnect the frontend reconnects with exponential backoff and first pulls a conversation snapshot as a fallback.
- **Quotas/allowance**: Chat text conversations do not show a separate daily quota bar. Voice messages/dictation/reading go through `speech-service`, reusing the voice audio seconds daily quota (per tenant+user+calendar day, default `SPEECH_DAILY_AUDIO_SECONDS=3600`) and are limited to one simultaneous voice task per user; image tasks go through the platform image generation service and are constrained by capability detection (worker count/whether queue is full) and the platform playground allowance/queue. When exceeded, a quota error is returned or the corresponding entry is disabled.
- **Other limits**: Message text max 4000 characters; browser recording max 60 seconds; human conversation images only JPEG/PNG and ≤10MB; drafts expire in 24 hours; conversations/messages/attachments default retention 30 days; non-goal capabilities do not support real-time voice calls, streaming ASR/TTS, VAD interruption, group chat/friends/offline push, and multi-device sync.

## Verify Result

1. Open `/apps/chat`; the left side shows roles and the conversation list, and the top shows the "Transcription/Voice/Image Generation" capability bar.
2. After sending text, the message streams and is persisted; refreshing the page restores history. On network outage it shows "Network disconnected/Reconnecting", and after recovery prompts "Connection restored" and fills in messages.
3. After sending a voice message you can see the original audio, transcribed text, and text reply; when Voice Reply is checked, synthesized voice plays afterward; on voice failure the text is still retained.
4. Image tasks show asynchronous progress and eventually the image appears; after cancellation the status is `cancelled`; when capability is unavailable the button is disabled with a reason hint.
5. After an admin saves an external configuration in `/apps/chat/settings`, clicking "Test" succeeds, setting as default or switching role models succeeds, and corresponding records appear in the audit list; after disabling external, roles return to the platform/tenant default path.
6. After enabling delegation, a delegation separator and "AI Delegation" label appear in the conversation; after takeover or expiry, the history record status and end reason are correct.

## FAQ

- **Page menu or API returns 404/503**: App Plane `chat` is not enabled or not started; enable the `chat` profile / `appPlane.chat.enabled=true` per the deployment documentation, and confirm gateway routing.
- **Voice button disabled or reports service unavailable**: Check `MAAS_APP_SPEECH_ENABLED`, `speech-service` health, and ASR/TTS worker `/readyz`; capability detection has a 10-second cache, retry later or click "Voice service temporarily unavailable · Retry" in the header.
- **Image generation button disabled**: Image generation is not enabled, serving is unreachable, there is no worker, or the queue is full; view the specific `reason` via the capability bar tooltip (e.g. `NO_WORKER`, `QUEUE_FULL`).
- **Cannot record**: Browsers only allow microphone use over HTTPS or localhost; check microphone permissions, device occupancy, or use audio upload as a fallback.
- **Sending a message reports busy/no immediate reply**: Only one active turn is allowed per conversation at a time; at most one is queued locally, and cross-tab coordination is handled. Retry later, or wait for the current reply to complete.
- **Voice message fails but text remains**: This is the expected degradation; TTS failure does not roll back the completed text reply, and you can re-trigger reading aloud later.
- **Draft cannot be sent/expired**: Drafts have a 24-hour validity period, and cannot be sent while a reply is in progress or after being sent/discarded; regenerate the draft.
- **AI delegation does not auto-send**: Confirm the current conversation type and delegation status; bot demo delegation requires first sending a message to start, triggers auto-reply while `ACTIVE`, and ends on expiry/turn exhaustion/takeover.
- **External save fails**: Check whether the Base URL starts with `http(s)://` and does not include `/chat/completions`, whether the domain host is already in the platform allowlist (maintained by platform admins), and whether data egress has been confirmed.
- **Chinese/other language reading says no voice available**: That language has no available voice in the TTS catalog or is in an unavailable state; switch the message language or wait for voice capability to recover.
- **Historical conversations disappear**: Check whether the retention period has passed (default 30 days), whether it was accidentally deleted (bot conversations can be undone within 120 seconds or restored from "Recently Deleted"), or whether the account/tenant was switched (conversations are isolated by tenant and user).

## Related Documents

- Chat App Protocol (chat-service)
- Chat SSE Event Protocol
- Chat State Machine
- Chat Demo App M0 Scope and Acceptance
- Chat Technical Report
- Optional Application Plane App Plane
- [Speech Center](./12-speech.md)
- [Translation](./13-translation.md)
- [Image Generation](./14-image-generation.md)
- [Platform Troubleshooting](../ref/troubleshooting.md)
