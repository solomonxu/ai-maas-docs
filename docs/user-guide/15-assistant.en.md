# Assistant

[English](./15-assistant.en.md) | [简体中文](./15-assistant.md)

> Intended audience: signed-in users, platform/tenant administrators
> Prerequisites: `assistant-service` is running and the gateway route `/api/v1/assistant/**` is reachable; an available OpenAI-compatible model (Base URL, API Key, model) has been configured in "Settings → Assistant Model" or the panel gear; to save an API Key, the deployment environment must configure the encryption key `MAAS_SECRET_KEY` or `MAAS_ASSISTANT_SECRET`
> Verified version: current repository implementation (`assistant-service`, `components/assistant/*`, `SettingsView`, `AdminAssistantView`)

## Overview

Assistant is an online assistant available site-wide after sign-in: a floating ball in the bottom-right corner expands a panel supporting multi-turn conversations, SSE streaming replies, Markdown rendering, conversation history, copy/export Markdown, page context awareness, platform knowledge-base retrieval, and model configuration.

It calls an external or self-hosted large model through an OpenAI-compatible interface (`POST {baseUrl}/chat/completions`); conversations, messages, and context snapshots are stored in the `assistant` schema and isolated by tenant. The knowledge base consists of built-in platform seeds and administrator-maintained entries; replies can include reference sources and show Tokens and elapsed time below the message.


![Assistant panel](../images/user-guide/en/assistant.png)

*Figure 1: Assistant panel*

## Entry Points

- The "Assistant" floating ball in the bottom-right corner across the site (main layout after sign-in); shortcut `Ctrl+Shift+H` toggles expand/collapse.
- Panel top buttons: copy the entire conversation, export Markdown, new conversation, conversation history, model configuration (gear), minimize/close.
- "Settings → Assistant Model": embeds the same model configuration form.
- Admin panel "Assistant Model" (`/admin/assistant`, visible to platform/tenant administrators): configure a model for a specified tenant or the system default (tenant 0) and run a connectivity test.
- The image spec editor also provides "Assistant Generate / Assistant Fix / Explain / Assistant Chat" entries (reusing `assistant-service`'s spec assistant and knowledge base); see the model image related chapters.

## Steps

1. Open Assistant: click the bottom-right floating ball or press `Ctrl+Shift+H`. The floating ball and panel title bar can be dragged and snap to the nearest corner on release; position and minimized state are saved in browser local storage.
2. Configure the model on first use: click the panel gear, or go to "Settings → Assistant Model". Enter the OpenAI-compatible API Base URL (default `https://api.deepseek.com/v1`), API Key (required on first save; when a Key already exists only a mask is shown, and leaving it empty keeps the original Key), model name (default `deepseek-chat`), temperature (0–2, default 0.7), and max tokens (default 2048), then click "Save".
3. Create/select a conversation:
   - "New conversation" at the top of the panel clears the current view; the conversation is only actually created when the first message is sent, with its title truncated from the first message (up to 40 characters).
   - Click "Conversation history" to expand the list, where you can switch or delete (soft delete). The list loads the most recent 50 by default, and the API supports keyword and time-range queries.
4. Enter a message and send: `Enter` sends, `Shift+Enter` inserts a newline; while sending, click the stop button to interrupt the current streaming reception. Assistant replies are displayed chunk by chunk via SSE (event order `meta → delta… → done`, or `error` on exception), with minimal Markdown rendering supporting code blocks, inline code, bold, links, lists, and tables; HTML is escaped first to prevent XSS.
5. Page context: on GPU, Inference Services, Training list/detail, Dataset, Metering and Quota, and other pages, the panel shows guided question buttons related to the current page (click to send) and collects the page identifier and structured fact summary (route, title, module, action, key metrics, etc.). On send, `page` and `context` are sent with the message to the backend, which saves a context snapshot and writes the page context into the system prompt (the context JSON is truncated to about 2000 characters when too long).
6. Knowledge-base references: the backend retrieves the knowledge base by UI language and page module (first match by module + user input, falling back to that module's Top-N when no match; at most 3 entries injected, each body truncated to 400 characters, total snippets 2400 characters). On hit, a "Reference sources" heading link is shown in the reply (mappable to Training/Inference/GPU/Dataset/Quota pages).
7. View message information: assistant messages show time, Markdown content, reference sources, `Tokens: prompt + completion`, and elapsed time; failed messages appear in a red error bubble with the failure reason and remain in the conversation.
8. Copy/export: once there are messages, the top of the panel can copy the entire conversation as Markdown or export it as an `assistant-<title>-<time>.md` file; exported content includes the title, user/assistant sections, error information, and the Tokens/elapsed-time footer for assistant messages.
9. After modifying/switching the model configuration, it takes effect without restarting the conversation; if the platform has permission-level interception enabled, calling Assistant requires the role to have the `assistant:call` permission (otherwise 403 is returned).

## Field Reference

| Configuration/Field | Description | Required | Default/Range |
|---|---|---|---|
| API Base URL | OpenAI-compatible service address; requests append `/chat/completions` | Yes | `https://api.deepseek.com/v1` |
| API Key | Model service key; stored encrypted, only a mask and `hasApiKey` are returned | Required on first save | Empty |
| Model | Model name passed upstream | Yes | `deepseek-chat` |
| Temperature | Sampling temperature | No | 0.7; 0–2 |
| Max tokens | Per-generation limit | No | 2048; positive number |
| Configuration source `source` | Effective configuration source: `tenant` (tenant override), `system` (system default), `none` (built-in default) | — | — |
| `secretConfigured` | Whether the encryption key is configured; saving an API Key is disallowed when `false` | — | — |
| Conversation | Tenant-scoped conversation containing title, model snapshot, message count, last message time | — | — |
| Message role | `user` / `assistant` / `system` | — | — |
| Reference sources `references` | `slug` and `title` of knowledge-base hits | — | — |
| Context snapshot | Saved `page` and `context_json` each time page context is carried | — | — |

Capability boundaries:

- Conversations/messages carry the most recent `maas.assistant.max-context-messages` (default 20) history entries; before sending to the model, key-value pairs such as `api_key`, `password`, `token`, `secret`, and `authorization` in history text are masked (values replaced with `***`). However, page context and knowledge-base text do not replace your own checks, and you should still not paste secrets or other confidential information.
- The SSE timeout is about 180 seconds; on upstream connect/read timeout or model HTTP error, an assistant message with `success=false` is persisted and `LLM_ERROR` is returned; when the model or API Key is not configured, `MODEL_NOT_CONFIGURED` is returned.
- Model configuration resolution: first the current tenant override, then the system default (`tenant_id=0`), finally the deployment built-in default; when the built-in default has no API Key, it must still be configured before chatting.
- List/history: the current panel loads 50 messages when opening a conversation by default, and `GET /api/v1/assistant/conversations/{id}/messages` supports forward loading with `beforeId`.

## Verify Result

- After sending a message, the assistant bubble appends text in streaming mode and the conversation list refreshes when finished; Tokens and elapsed time appear below the message (if the upstream returns usage).
- On a knowledge-base hit, "Reference sources" appears at the bottom of the message; clicking the corresponding title navigates to the related platform page.
- After creating/switching/deleting a conversation and refreshing the page, history remains (tenant-isolated); the exported Markdown file opens normally.
- After saving in "Settings → Assistant Model" and reopening, Base URL/model/temperature/max tokens are retained, and the API Key is shown only as a mask; administrators clicking "Connectivity test" at `/admin/assistant` can see the model name and elapsed time or failure reason.

## FAQ

- **After sending, it says "No large model configured (API Key/baseUrl)"**: fill in Base URL, API Key, and model in the panel gear or "Settings → Assistant Model" and save; administrators can check whether the system default (tenant 0) is configured.
- **Saving the API Key reports no encryption key configured**: the deployment environment has not set `MAAS_SECRET_KEY` (or fallback `MAAS_ASSISTANT_SECRET`), so `secretConfigured=false`; contact the administrator to configure it and restart `assistant-service`.
- **`LLM_ERROR` or request timeout**: check whether the API Base URL points to an OpenAI-compatible interface, the model name is correct, the upstream service network is reachable, and the API Key is valid; administrators can use the connectivity test at `/admin/assistant` to diagnose.
- **403 or unable to call**: the role has not been granted `assistant:call` and the platform has permission-level interception enabled; contact the administrator to enable the Assistant call permission in role permissions.
- **No reference sources in replies**: the knowledge base is searched by the current UI language and module/keywords, falling back to `zh-CN` if the language is missing; sources may be absent when the question does not match knowledge entries, entries are archived, or module filtering misses—this is normal.
- **How to maintain knowledge-base entries**: platform administrators can create, update, archive, and query entries through the management API `/api/v1/assistant/kb` (fields include `module`, `subModule`, `slug`, `tags`, `relatedIds`, `sortNo`, `locale`, `title`, `content`); the frontend currently provides no standalone knowledge-base management page; built-in seeds cover topics such as Training, Inference, GPU, Dataset, Quota, Platform, and Image Spec.
- **Streaming output interrupted**: click the stop button to terminate this reception and resend; failed messages retain the error reason. If there is no response for a long time, check gateway SSE passthrough, upstream model timeout, and `assistant-service` logs.

## Related Documents

- Assistant P0 Implementation Plan
- Code Index: assistant-service
- [Deployment Environment Variable Specification](../ref/deploy-env.md)
- User Manual: Assistant
- [Settings and Account](./02-navigation-and-account.md)
- [Model Playground](./16-model-playground.md)
- [Platform Troubleshooting](../ref/troubleshooting.md)
