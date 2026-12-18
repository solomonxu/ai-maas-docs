# Interface and Navigation

[English](./02-navigation-and-account.en.md) | [简体中文](./02-navigation-and-account.md)

> Intended roles: all logged-in users; visibility of settings and admin entry points depends on the account role.
> Prerequisites: You have logged in (on first login, change the initial password as prompted first).
> Verified version: OpenMaas v0.2.1.

## Overview

The console uses a "single-column left navigation + right content area" layout: the left side groups business pages by model lifecycle, and the bottom provides language, theme, and account menus; the top-right corner always shows the in-site notification bell; the top of the content area contains the page title and action buttons, and list pages uniformly provide search, filter, refresh, sort, and pagination. This chapter describes the navigation structure, dashboard, theme/language, notifications, account and settings pages, as well as the access paths for each entry point.


![Dashboard home](../images/user-guide/en/dashboard.png)

*Figure 1: Dashboard home*

## Page Entry Points

| Entry | Path | Description |
|---|---|---|
| Dashboard | `/` | Default home page after login |
| Base Models | `/base-models` | In-page secondary tab switches to Pull Tasks `/pull-tasks` |
| Datasets | `/datasets` | Includes version details `/datasets/{id}/versions/{versionId}` |
| Container Images | `/images` | Base images, specs, builds, and artifact details |
| Model Pipeline | `/pipeline` | Includes create, runs, templates, triggers, preflight, and cost center |
| Model Training | `/training` | Includes creation wizard and job details |
| Model Compression | `/compress` | Includes compression plans, templates, free canvas, and quality center |
| Model Artifacts | `/artifacts` | Artifact list and details |
| Model Evaluation | `/eval` | Evaluation jobs and golden sets |
| Inference Service | `/inference` | Includes Canary rollout and OpenAI-compatible access |
| Runtime Components | `/components` | Runtime component management on nodes |
| Model Playground | `/playground` | Model service details, chat, and API debugging |
| Application Center | `/apps/chat`, `/imagegen`, `/speech`, `/translation` | Yuanjing Chat, Image Generation, Speech Center, Translation |
| Compute Nodes | `/nodes` | Node list and node details |
| GPU Governance | `/gpu` | Includes resource, lease, event, and other section parameters |
| Storage Governance | `/settings/storage` | Visible only to platform/tenant administrators |
| Settings | `/settings` | Accessed from the account menu at the bottom of the sidebar |
| Admin Panel | `/admin` | Visible only to platform/tenant administrators |

## Steps

### 1. Using the Left Navigation

- The left menu is displayed in the following groups:
  - Top level: **Dashboard**;
  - **Data & Assets**: Base Models, Datasets, Container Images;
  - **Model R&D**: Model Pipeline, Model Training, Model Compression, Model Artifacts, Model Evaluation;
  - **Delivery & Runtime**: Inference Service, Runtime Components, Model Playground;
  - **Application Center**: Yuanjing Chat, Image Generation, Speech Center, Translation;
  - **Infrastructure**: Compute Nodes, GPU Governance (administrators additionally see Storage Governance).
- Click a menu item to enter the corresponding page; the current page is highlighted; the Base Models group remains highlighted on both `/base-models` and `/pull-tasks`.
- Click the collapse button in the top-left corner to switch between expanded (240px) and icons-only (64px); the collapsed state is saved locally in the browser; narrow screens (`<1024px`) collapse automatically, and when expanded it overlays the content area with a mask.
- Click the username in the bottom-left corner to open the account menu, where you can see "Settings", "Admin Panel" (administrators), and "Log Out".

### 2. Viewing the Dashboard

After login, you enter the dashboard, which provides a "Refresh" button and includes:

- **Overview cards**: Total base models (ready / registered), in-progress pull tasks (succeeded / failed in the last 24h), online nodes, total datasets (available / importing), training jobs (running / queued / completed), storage usage (free / total, or falling back to the object storage total), component anomalies (number of `failed`/`restarting`, showing "All normal" when healthy).
- **Recent Pull Tasks**: Shows recent pull tasks, progress bars, and status; click "All" to go to `/pull-tasks`.
- **Preinstalled Runtime Components**: Lists the `platform:*` components started with the management-plane compose (role, host name, running/not deployed/stopped/failed/restarting, and version tag), making it easy to quickly determine whether the runtime is online.

### 3. Switching Theme and Language

- **Theme**: The theme button at the bottom-left cycles through `Follow system → Light → Dark`; you can also select directly with segmented buttons in "Settings → Appearance & Language". The theme preference is saved locally.
- **Language**: The "Language" button at the bottom-left opens the language list, supporting 18 interface languages: 简体中文, 繁體中文, English, Français, 日本語, 한국어, Español, Deutsch, Italiano, Português, Nederlands, Polski, Русский, Türkçe, Tiếng Việt, ไทย, Bahasa Indonesia, العربية. After selection, page text switches immediately and the choice is remembered; API requests include `Accept-Language`. On first visit, the locally saved language is preferred; otherwise the browser language is matched, falling back to English if there is no match.

### 4. Viewing In-site Notifications

- A notification bell is always shown in the top-right corner, with the unread count displayed as a red badge (showing `99+` when over 99); the unread count is polled every 30 seconds.
- Click the bell to open the notification panel and refresh the list; each notification shows its title, content, and time. Unread items are marked with a light background; clicking marks them as read, and if the notification has a jump link, it automatically navigates to the corresponding page.
- "Mark all as read" in the top-right of the panel clears unread items at once; click outside the panel or press `Esc` to close it.
- Notification sources cover asynchronous task results such as artifact packaging, artifact/storage cleanup, compression plan execution, pipeline status and approvals, and budget alerts. If loading fails, click "Retry"; if there is an unread count but the list is temporarily unavailable, the unread count is shown with a "Refresh" option.

### 5. Accessing Settings and Personal Settings

Click "Settings" in the left account menu to enter `/settings`; the left groups are linked with the right form:

- **Mirror Sites**: HuggingFace mirror, ModelScope mirror (editable by administrators; restart `model-puller` / `dataset-importer` after saving for changes to take effect).
- **Storage**: Default model bucket/path.
- **Access Tokens**: HF Token, ModelScope Token (masked input, editable only by administrators; used for gated/private repositories).
- **Assistant Model**: Configure the OpenAI-compatible endpoint for the online assistant.
- **Default Quotas**: Cost cap, token cap, GPU hour cap; 0 means unlimited, used for "Reset defaults" on the "Metering & Quotas" page.
- **Pipeline Cost**: GPU hour unit price, token unit price, storage unit price, per-evaluation cost, amortization days, allocation factor, and budget.
- **Public Release Policy**: Fast-track toggle, auto-approval, second-person approval, default contact, and tags.
- **Account Security**: Click "Change Password" to open the password change dialog; the flow matches first-time password change, but can be cancelled in normal mode.
- **Global Security** (visible only to administrators): Enable permission-level interception; the toggle is off by default, and enabling it requires a second confirmation reminding you to configure role permissions first.
- **Image Generation**: Enable global NSFW detection.
- **Appearance & Language**: Theme (system/light/dark), interface language, pull polling interval (`3s` / `5s` / `10s` / `30s`); saved to local configuration.
- **About**: Shows the version and backend health status (probed via `/api/v1/system/public-config`, showing "Normal" or "Unavailable").

> When a non-administrator opens administrator-only settings, the fields are read-only/disabled; regular users can only modify appearance, language, polling interval, and their own password.

### 6. Logging Out

Click the username in the bottom-left corner → "Log Out". The platform clears local login credentials and makes a best-effort attempt to revoke the remote refresh session, then returns to the login page. Active logout does not retain the current page location; re-login caused by session expiration automatically returns to the original page.

## Field and Area Reference

| Area/Field | Description |
|---|---|
| Sidebar groups | Organizes menus by data assets, model R&D, delivery/runtime, application center, and infrastructure |
| Collapse button | Switches the sidebar between expanded and icons-only modes; state persisted locally |
| Language panel | Selects the interface language and immediately reloads current page text |
| Theme button | Cycles between follow system, light, and dark |
| Account menu | Settings, Admin Panel (administrators), Log Out |
| Notification badge | Number of unread notifications, polled every 30 seconds |
| Pull polling interval | Selectable values controlling the list auto-refresh cadence, saved locally |
| Backend health status | Result of probing the gateway public configuration API in Settings "About" |

## Verify Result

- After refreshing the browser, the sidebar collapsed state, theme, interface language, and pull polling interval retain the last selections.
- When a new notification arrives, an unread count appears on the top-right bell; after opening the panel, clicking a notification, or using "Mark all as read", the unread count decreases or resets accordingly.
- Administrator accounts see "Admin Panel" in the account menu and "Storage Governance" in the Infrastructure group; regular users do not see them.
- After switching theme or language in "Settings → Appearance & Language", the current page and subsequent pages follow the new preference.
- After changing the password in "Settings → Account Security", you can continue using the current session; if an administrator resets or disables the account causing the session to become invalid, you return to the login page.

## FAQ

- **Can't find Admin Panel or Storage Governance in the left menu?** These two entries are shown only to `PLATFORM_ADMIN` / `TENANT_ADMIN`; if the role is correct but they are still not visible, log in again to refresh the role information in the JWT.
- **Why don't changes to mirror sites or tokens take effect?** The relevant runtimes read configuration at startup; after saving, restart the corresponding components such as `model-puller` / `dataset-importer`; see [Deployment Environment Variable Reference](../ref/deploy-env.en.md).
- **Notification list is empty but there is an unread red dot?** The unread count API and the list API are independent; click "Refresh/Retry" in the panel; if failures persist, check the gateway and notification service status.
- **Current page title or table header not refreshed after switching language?** Switching language remounts the current view to refresh the text; if old text remains, force-refresh the browser page.
- **Administrator can't see the "Global Security" group?** This group is visible only to administrators; before enabling permission-level interception, configure role permissions in "Admin Panel → Role Management", and note that platform administrators are always allowed.
- **Server validation fails when changing password in Account Security?** The server requires the new password to be 8–64 characters; use a password that meets the requirements and confirm both entries match.

## Related Documents

- [Getting Started](./01-getting-started.en.md)
- [Admin Guide](../admin-guide/README.en.md)
- [System Settings](../admin-guide/02-system-settings.en.md)
- [Deployment FAQ](../ref/deployment-faq/README.en.md)
- [Deployment Environment Variable Reference](../ref/deploy-env.en.md)
- [Platform Troubleshooting](../ref/troubleshooting.en.md)
