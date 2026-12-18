# Notifications and Audit

[English](./07-notifications-and-audit.en.md) | [简体中文](./07-notifications-and-audit.md)

> Audience: platform administrators and tenant administrators; ordinary users can use the top in-app notification center
> Prerequisites: logged in; viewing audit logs and experience audit requires `PLATFORM_ADMIN` or `TENANT_ADMIN` role; outgoing email/webhook requires configuring the corresponding environment variables and restarting related services first
> Risk level: Medium (involves audit trail, alert delivery, and external Webhook/SMTP configuration)
> Verified version: checked against the current repository code and deployment configuration (2026-12-15)

## Overview

Notifications and audit consist of three parts:

- **In-app Notifications**: stored in the `admin` service `notification` table, isolated by tenant and user, displayed via the notification bell at the top right of pages with unread count and notification list; notifications support i18n `titleKey/contentKey/paramsJson` and link navigation. Currently written by pipeline terminal state/approval/over-budget, artifact cleanup, storage cleanup, compression plan execution, artifact packaging, and other businesses.
- **Audit Logs**: stored in the `admin` service `audit_log` table; admin-service itself records management operations for tenants/users/roles/login/system settings, and `/internal/admin/audit` receives cross-service audits from serving, pipeline, compress, speech, and other services. The admin panel provides two entries: "Audit Logs" and "Experience Audit".
- **Alerts and Outbound Channels**: implemented separately per business—GPU threshold alerts (scheduler-service, supporting webhook/wecom/email, with sustained windows and firing/resolved events), quota alerts (admin-service, 80%/100% threshold events and acknowledgement), inference route Canary rollback alerts (webhook/email), image pull/scan event Webhook, and optional Prometheus/Alertmanager monitoring stack alerts.

Boundaries: there is currently **no standalone "Notification Preferences" page or API**; in-app notifications are automatically visible to the current logged-in user, with no per-type subscription, mute, or email frequency configuration. Configurable items are distributed across the GPU alert rules dialog, tenant quota page, and deployment environment variables. In-app notifications and business audits are both best-effort: notification/audit write failures only log and do not block the main business flow.


![Audit logs](../images/admin-guide/en/notifications-audit.png)

*Figure 1: Audit logs*

## Entry Points

- In-app notifications: the "Notifications" bell at the top right of all logged-in pages; backend `/api/v1/notifications`, `/api/v1/notifications/unread-count`, `/api/v1/notifications/{id}/read`, `/api/v1/notifications/read-all`.
- Admin panel → Metering and Audit → **Audit Logs**: `/admin/audit` (API `GET /api/v1/admin/audit-logs`).
- Admin panel → Metering and Audit → **Experience Audit**: `/admin/model-audit` (reuses `/api/v1/admin/audit-logs` with fixed `resource=model-service`).
- Quota alerts: Admin panel → Metering and Quota `/admin/usage`, the "Quota Alerts" panel within the page; APIs `GET /api/v1/admin/alerts`, `POST /api/v1/admin/alerts/{id}/ack`.
- GPU alerts: the "GPU Alerts" button at the top of `/gpu` opens the rules/events hover window; APIs `/api/v1/gpu-alert-rules`, `/api/v1/gpu-alert-events`.
- Deployment-level configuration: `deploy/docker-compose/.env` / `.env.example` and the [Deployment Environment Variables Specification](../ref/deploy-env.md); monitoring stack configuration is in `deploy/monitoring/`.

## Steps

### 1. Use the in-app notification center

1. The bell at the top of the page shows the unread count (shows `99+` when over 99); the frontend polls the unread count every 30 seconds; opening the panel fetches the latest 50 notifications.
2. Unread notifications are highlighted; clicking a notification marks it as read, closes the panel, and navigates to the corresponding page when a `link` exists (such as pipeline run details, storage settings, compression plan details, artifact/dataset details).
3. Clicking "Mark all as read" marks all notifications of the current user as read; if list loading fails, the unread red dot is retained with a retry prompt rather than silently clearing.
4. Notification content localization: preferentially rendered using `titleKey/contentKey/paramsJson`; when keys are missing, falls back to backend `title/content`; Simplified Chinese retains backend original text details, while non-Chinese environments avoid displaying untranslated Chinese content.

### 2. Notification and alert settings (configure per actual entry)

1. **GPU alert rules**: on `/gpu` click "GPU Alerts" → "Rules" → "New Rule" or edit an existing rule. Configurable: name, metric, comparator (`>`/`>=`/`<`/`<=`), threshold, duration seconds (default 60), severity (`info`/`warning`/`critical`), channel (`webhook`/`wecom`/`email`), notification target (comma-separated emails or target URL), scope (`all`/`node`/`device`), node ID, device index, and enable switch. Selectable frontend metrics include `temp_c`, `util_percent`, `memory_utilization`, `power_w`, `vram_used_bytes`, `idle_unload_count`, `cache_eviction_count`, `guard_unload_count`, `observed_mismatch_count`, `known_resident_count`; among these, `idle_unload_count` and `cache_eviction_count` are normal background ops events, and the UI warns "not recommended for alerting". The backend allowlist also supports `lease_timeout_count` and `orphaned_count` event metrics.
2. **Alert event viewing**: the "Events" tab in the same dialog filters by `firing`/`resolved`, showing state, severity, node/device, metric, value, message, and time. Rules trigger only when all samples within the sustained window satisfy the condition, and recover to `resolved` when no longer satisfied within the window; disabling or deleting a rule closes its still `firing` events as `resolved`.
3. **Email/Webhook/WeCom targets**: `target` in the rule takes precedence; when no webhook target is filled, it falls back to the global default (`maas.gpu.alert.webhook`, environment variable `MAAS_GPU_ALERT_WEBHOOK`, must be injected into the scheduler-service runtime environment); WeCom similarly can use `MAAS_ALERT_WECOM`. Email relies on scheduler-service's `MAAS_ALERT_SMTP_HOST/PORT/USER/PASS/STARTTLS/SSL` and `MAAS_ALERT_MAIL_FROM` (already passed in Compose); when SMTP or target is not configured, it skips and logs WARN.
4. **GPU audit summary**: disabled by default; set `GPU_AUDIT_REPORT_ENABLED=true` in the deployment environment, and configure `GPU_AUDIT_REPORT_CRON`, `GPU_AUDIT_REPORT_CHANNEL` (webhook/wecom/email), and `GPU_AUDIT_REPORT_TARGET`; emails can reuse the alert email HTML template.
5. **Quota alerts**: on `/admin/usage` view alerts grouped by `(period,type)`, showing trigger threshold badges and actual percentages, supporting single "Acknowledge" or "Acknowledge all"; threshold events are idempotently written by quota calculation at 80% and 100%.
6. **Other outbound channels**:
   - Canary rollback alerts: `MAAS_SERVING_ROUTE_ALERT_WEBHOOK`, `MAAS_SERVING_ROUTE_ALERT_WEBHOOK_SECRET` (when configured, carries `X-MaaS-Signature` HMAC-SHA256 signature), `MAAS_SERVING_ROUTE_ALERT_WEBHOOK_ATTEMPTS`, `MAAS_SERVING_ROUTE_ALERT_WEBHOOK_BACKOFF_MS`, `MAAS_SERVING_ROUTE_ALERT_EMAIL`; when neither webhook nor email is configured, only WARN logs are written.
   - Image pull/scan events: `MAAS_IMAGE_NOTIFY_WEBHOOK`.
   - Monitoring stack alerts: start `deploy/monitoring/docker-compose.monitoring.yml`; Alertmanager injects notification targets via `SMTP_HOST/SMTP_FROM/SMTP_USER/SMTP_PASSWORD/ALERT_EMAIL_TO/ALERT_WEBHOOK_URL`.

### 3. Query and verify audit logs

1. Go to `/admin/audit`; the page shows time, operator, action, resource, resource ID, IP in reverse chronological order by default; filter by "Action" and "Resource" text and paginate (rows per page adjustable).
2. Backend query supports `tenantId/action/resource/page/size`; the API response also includes `detailJson` (the admin panel list currently does not expand the detail column; view via API or query by ID).
3. Data scope: tenant administrators always query their own tenant; platform administrators query tenant `0` when `tenantId` is not passed, and can explicitly pass `tenantId` to view a specified tenant.
4. Common actions and resources: management-plane writes users (`create/update/delete/assign-roles/reset-password/change-password`), roles (`create/update/delete`), tenants (`create/update/delete/enable/disable`), login (`login/login-failed`, resource `auth`), system settings (`update`, resource `config`); cross-service writes pipelines (`create/start/approve/reject/cancel/retry`), compression plans (`plan.*`), experience calls (`chat.*`/`imagegen.*`), speech (`speech.*`), etc.
5. Note: the audit table includes `ip` and `user_agent` fields, but current management operation audits do not populate source IP/User-Agent, so the page IP column may appear empty; the audit UI currently provides no delete or export actions.

### 4. Use experience audit

1. Go to `/admin/model-audit`, filter by action (conversation start/completed/failed/cancelled, image generation submit/completed/failed/cancelled) or enter service/task ID to filter; the list shows time, operator, action, resource ID, and result summary (state, tokens, duration, image size, etc.).
2. Click "Details" to view formatted `detailJson`. The backend records a safe summary that should not contain plaintext prompts or credentials; when image generation uses reference images the server also writes the `imagegen.create_with_reference` action, visible when "All" is selected.
3. ID filtering performs a contains match on the current page results; when ID filtering is enabled the page uses the filtered row count; for complete retrieval it is recommended to combine with action filters or paginate page by page.

## Field Reference

| Field/Permission | Description | Default | Risk |
|---|---|---|---|
| Notification `type` | Currently written types: `pipeline`, `artifact_cleanup`, `storage_cleanup`, `compress_plan`, `artifact_export` | None | Type is written by each business service |
| Notification `title/content/link` | Display text, localization key/params, and navigation path | None | Wrong links affect click navigation |
| Notification `is_read/read_at` | Read state and read time | `false` | Only the owner can mark as read |
| Audit `action/resource/resourceId` | Action, resource type, and resource identifier | None | Page filters use exact match |
| Audit `detailJson` | Detail JSON (mostly empty for management ops; cross-service records safe summaries) | Empty | Returned by API, not displayed in page list |
| Audit roles | `PLATFORM_ADMIN`, `TENANT_ADMIN` | Administrators only | Other roles have no audit query permission |
| GPU alert permissions | Rule read `gpu:read`, create/update/delete `gpu:update`; event read `gpu:read` | Per role | Effective when permission interception is enabled |
| GPU alert rule `durationSeconds` | Sustained satisfaction window (seconds) | `60` | Too short causes flapping, too long delays alerts |
| GPU alert rule `channel` | `webhook`/`wecom`/`email` | `webhook` | Wrong channel target configuration is silently skipped |
| `MAAS_ALERT_SMTP_*` | GPU/route alert email SMTP parameters | Empty (port 587, STARTTLS on) | Credentials must be kept secret; no email sent if unconfigured |
| `MAAS_GPU_ALERT_WEBHOOK` / `MAAS_ALERT_WECOM` | GPU alert global default targets | Empty | Must be injected in runtime environment |
| `MAAS_SERVING_ROUTE_ALERT_WEBHOOK*` | Canary rollback Webhook and signature/retry | Empty / 3 attempts / 1000ms | Secret must match receiver |
| `MAAS_IMAGE_NOTIFY_WEBHOOK` | Image pull/scan event Webhook | Empty | Outbound notification only, does not block tasks |

Permission addendum: in-app notification APIs are isolated based on the current logged-in user context (`tenantId` + `userId`); audit log and platform/tenant alert APIs use `@RequireRole` limited to platform or tenant administrators; GPU alert APIs use `@RequirePermission`. The permission interception switch `security.permission_enabled` is disabled by default, and platform administrators always pass.

## Verification

- In-app notifications: after triggering a pipeline run or compression plan execution, the corresponding creator sees the unread count increase in the bell, clicks to navigate and mark as read, and the unread count returns to zero; API verification:
  ```bash
  curl -s -H "Authorization: Bearer $TOKEN" http://localhost:18080/api/v1/notifications/unread-count
  curl -s -H "Authorization: Bearer $TOKEN" "http://localhost:18080/api/v1/notifications?limit=50"
  ```
- Audit logs: after a tenant/user/system settings modification or login, new records are visible in `/admin/audit` or via `GET /api/v1/admin/audit-logs?action=update&resource=config`; for cross-service audits observe whether `[AUDIT] write failed` appears in service logs.
- GPU alerts: after creating a rule, wait for the sustained window and a `firing` event appears in the Events page; after recovery it becomes `resolved`. Scheduler logs show `[GPU ALERT] email sent`, `email skipped`, or `notify failed`; after disabling/deleting a rule, original firing events close automatically.
- Outbound channels: Canary rollback logs show `[ROUTE ALERT] webhook sent`/`email sent`; image Webhook events can be verified at the receiver; after starting the monitoring stack access `http://localhost:19090` (Prometheus), `http://localhost:19093` (Alertmanager), `http://localhost:13000` (Grafana).

## Risk and Rollback

- Deleting or disabling a GPU alert rule immediately sets `firing` events under that rule to `resolved`, and rule history is not retained; record rule content before "Disabling" if retention is needed, and recreate after accidental deletion.
- Changing Webhook target/secret may cause signature verification failures or lost notifications; rotate `MAAS_SERVING_ROUTE_ALERT_WEBHOOK_SECRET` in sync with the receiver and observe retry logs.
- Email misconfiguration may prevent alerts from being delivered; Compose disables `MANAGEMENT_HEALTH_MAIL_ENABLED` by default to avoid health checks being marked DOWN when SMTP is unconfigured, but the email channel itself still needs separate verification.
- Audit logs currently have no UI delete/export capability; if archiving or cleanup is truly needed, back up the database first and assess compliance requirements, and never directly modify written records. Cross-service audit/notification failures do not roll back business; investigate with business logs.
- Alert rule thresholds/sustained windows set too narrow cause alert storms, too wide cause missed alerts; after changes observe one window cycle on the Events page first.
- The monitoring stack and alert notifications (Alertmanager) use independent SMTP/Webhook environment variables and do not share the in-app GPU alert configuration; verify them separately during deployment.

## Related Documents

- [GPU Governance](./04-gpu-governance.md)
- [Deployment Environment Variables Specification](../ref/deploy-env.md)
- [Deployment FAQ: Security and Access](../ref/deployment-faq/08-security-access.md)
- [Troubleshooting](../ref/troubleshooting.md)
- [AI Pipeline Operations Runbook](../ref/pipeline-operations-runbook.md)
- Monitoring and Alerting Guide
- GPU Alert Email P0+P1 Record
- Conversation Protocol (experience call event background)
