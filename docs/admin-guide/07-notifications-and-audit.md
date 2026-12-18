# 通知与审计

[简体中文](./07-notifications-and-audit.md) | [English](./07-notifications-and-audit.en.md)

> 适用对象：平台管理员、租户管理员；普通用户可使用顶部站内通知中心
> 前置条件：已登录；查看审计日志与体验审计需要 `PLATFORM_ADMIN` 或 `TENANT_ADMIN` 角色；外发邮件/Webhook 需要先完成对应环境变量配置并重启相关服务
> 风险级别：中（涉及审计留痕、告警触达与外部 Webhook/SMTP 配置）
> 验证版本：基于当前仓库代码与部署配置核对（2026-12-15）

## 概述

通知与审计由三部分组成：

- **站内通知**：存储在 `admin` 服务 `notification` 表，按租户与用户隔离，通过页面右上角通知铃铛展示未读数与通知列表；通知支持国际化 `titleKey/contentKey/paramsJson` 与跳转链接。当前由流水线终态/审批/超预算、制品清理、存储清理、压缩方案执行、产物打包等业务写入。
- **审计日志**：存储在 `admin` 服务 `audit_log` 表；admin-service 自身记录租户/用户/角色/登录/系统设置等管理操作，`/internal/admin/audit` 接收 serving、pipeline、compress、speech 等服务的跨服务审计。管理面板提供「审计日志」与「体验审计」两个入口。
- **告警与外发渠道**：按业务分别实现——GPU 阈值告警（scheduler-service，支持 webhook/wecom/email，含持续窗口与 firing/resolved 事件）、配额告警（admin-service，80%/100% 阈值事件与确认）、推理路由 Canary 回滚告警（webhook/邮件）、镜像拉取/扫描事件 Webhook、可选 Prometheus/Alertmanager 监控栈告警。

边界：当前**没有独立的“通知偏好设置”页面或 API**；站内通知对当前登录用户自动可见，不提供按类型订阅、静音或邮件频率配置。可配置项分布在 GPU 告警规则弹窗、租户配额页面与部署环境变量中。站内通知与业务审计均为 best-effort：通知/审计写入失败只记录日志，不阻断主业务流程。


![审计日志](../images/admin-guide/zh/notifications-audit.png)

*图 1：审计日志*

## 入口

- 站内通知：所有登录页面右上角「通知」铃铛；后端 `/api/v1/notifications`、`/api/v1/notifications/unread-count`、`/api/v1/notifications/{id}/read`、`/api/v1/notifications/read-all`。
- 管理面板 → 计量与审计 → **审计日志**：`/admin/audit`（接口 `GET /api/v1/admin/audit-logs`）。
- 管理面板 → 计量与审计 → **体验审计**：`/admin/model-audit`（复用 `/api/v1/admin/audit-logs`，固定 `resource=model-service`）。
- 配额告警：管理面板 → 计量与配额 `/admin/usage`，页面内「配额告警」面板；接口 `GET /api/v1/admin/alerts`、`POST /api/v1/admin/alerts/{id}/ack`。
- GPU 告警：`/gpu` 页面顶部「GPU 告警」按钮打开规则/事件悬浮窗；接口 `/api/v1/gpu-alert-rules`、`/api/v1/gpu-alert-events`。
- 部署级配置：`deploy/docker-compose/.env` / `.env.example` 与 [部署环境变量规范](../ref/deploy-env.md)；监控栈配置位于 `deploy/monitoring/`。

## 操作步骤

### 1. 使用站内通知中心

1. 页面顶部铃铛显示未读数（超过 99 显示 `99+`），前端每 30 秒轮询未读数；打开面板时拉取最近 50 条通知。
2. 未读通知高亮显示；点击某条通知会标记为已读、关闭面板，并在存在 `link` 时跳转到对应页面（例如流水线运行详情、存储设置、压缩方案详情、制品/数据集详情）。
3. 点击「全部已读」将当前用户全部通知置为已读；列表加载失败时保留未读红点并提示重试，不会静默清空。
4. 通知内容本地化：优先使用 `titleKey/contentKey/paramsJson` 渲染，缺少 key 时回退后端 `title/content`；简体中文下保留后端原文细节，非中文环境会避免展示未翻译中文内容。

### 2. 通知与告警设置（按实际入口配置）

1. **GPU 告警规则**：在 `/gpu` 点击「GPU 告警」→「规则」→「新增规则」或编辑已有规则。可配置名称、指标、比较符（`>`/`>=`/`<`/`<=`）、阈值、持续秒数（默认 60）、级别（`info`/`warning`/`critical`）、渠道（`webhook`/`wecom`/`email`）、通知目标（邮箱逗号分隔或目标 URL）、范围（`all`/`node`/`device`）、节点 ID、卡序号与启用开关。前端可选指标包括 `temp_c`、`util_percent`、`memory_utilization`、`power_w`、`vram_used_bytes`、`idle_unload_count`、`cache_eviction_count`、`guard_unload_count`、`observed_mismatch_count`、`known_resident_count`；其中 `idle_unload_count`、`cache_eviction_count` 属正常后台运维事件，界面会提示“不建议告警”。后端白名单还支持 `lease_timeout_count`、`orphaned_count` 事件指标。
2. **告警事件查看**：同一弹窗「事件」页签按 `firing`/`resolved` 筛选，展示状态、级别、节点/卡、指标、值、消息与时间。规则仅在持续窗口内全部样本满足条件时触发，窗口内不再满足则恢复为 `resolved`；停用或删除规则会把其仍处于 `firing` 的事件闭环为 `resolved`。
3. **邮件/Webhook/企微目标**：规则中的 `target` 优先；未填写 webhook 目标时回退全局默认（`maas.gpu.alert.webhook`，环境变量 `MAAS_GPU_ALERT_WEBHOOK`，需在 scheduler-service 运行环境注入），企微同理可使用 `MAAS_ALERT_WECOM`。邮件依赖 scheduler-service 的 `MAAS_ALERT_SMTP_HOST/PORT/USER/PASS/STARTTLS/SSL` 与 `MAAS_ALERT_MAIL_FROM`（Compose 已传入），未配置 SMTP 或目标时跳过并写 WARN 日志。
4. **GPU 审计摘要**：默认关闭；需在部署环境设置 `GPU_AUDIT_REPORT_ENABLED=true`，并配置 `GPU_AUDIT_REPORT_CRON`、`GPU_AUDIT_REPORT_CHANNEL`（webhook/wecom/email）与 `GPU_AUDIT_REPORT_TARGET`，邮件可复用告警邮件 HTML 模板。
5. **配额告警**：在 `/admin/usage` 查看按 `(period,type)` 分组的告警，显示触发阈值徽标与实际百分比，可单条「确认」或「全部确认」；阈值事件由配额计算在 80% 与 100% 时幂等写入。
6. **其他外发渠道**：
   - Canary 回滚告警：`MAAS_SERVING_ROUTE_ALERT_WEBHOOK`、`MAAS_SERVING_ROUTE_ALERT_WEBHOOK_SECRET`（配置后携带 `X-MaaS-Signature` HMAC-SHA256 签名）、`MAAS_SERVING_ROUTE_ALERT_WEBHOOK_ATTEMPTS`、`MAAS_SERVING_ROUTE_ALERT_WEBHOOK_BACKOFF_MS`、`MAAS_SERVING_ROUTE_ALERT_EMAIL`；未配置 webhook 与邮件时只落 WARN 日志。
   - 镜像拉取/扫描事件：`MAAS_IMAGE_NOTIFY_WEBHOOK`。
   - 监控栈告警：启动 `deploy/monitoring/docker-compose.monitoring.yml`，Alertmanager 通过 `SMTP_HOST/SMTP_FROM/SMTP_USER/SMTP_PASSWORD/ALERT_EMAIL_TO/ALERT_WEBHOOK_URL` 注入通知目标。

### 3. 查询与核对审计日志

1. 进入 `/admin/audit`，页面默认按时间倒序展示时间、操作者、动作、资源、资源 ID、IP；可按「动作」与「资源」文本筛选并分页（每页条数可调）。
2. 后端查询支持 `tenantId/action/resource/page/size`；接口返回还包含 `detailJson`（管理面板列表当前未展开详情列，可通过接口查看或按 ID 查询）。
3. 数据范围：租户管理员固定查询本租户；平台管理员未传 `tenantId` 时查询租户 `0`，可显式传 `tenantId` 查看指定租户。
4. 常见动作与资源：管理面写入用户（`create/update/delete/assign-roles/reset-password/change-password`）、角色（`create/update/delete`）、租户（`create/update/delete/enable/disable`）、登录（`login/login-failed`，资源为 `auth`）、系统设置（`update`，资源为 `config`）；跨服务写入流水线（`create/start/approve/reject/cancel/retry`）、压缩方案（`plan.*`）、体验调用（`chat.*`/`imagegen.*`）、语音（`speech.*`）等。
5. 注意：审计表包含 `ip`、`user_agent` 字段，但当前管理操作审计写入未填充来源 IP/User-Agent，页面 IP 列可能显示为空；审计界面当前不提供删除或导出操作。

### 4. 使用体验审计

1. 进入 `/admin/model-audit`，按动作筛选（对话开始/完成/失败/取消、生图提交/完成/失败/取消）或输入服务/任务 ID 过滤；列表展示时间、操作者、动作、资源 ID、结果摘要（状态、tokens、耗时、图片尺寸等）。
2. 点击「详情」查看格式化后的 `detailJson`。后端记录的是安全摘要，不应包含 prompt 明文或凭据；生图使用参考图时服务端还会写入 `imagegen.create_with_reference` 动作，选择“全部”时可见。
3. ID 过滤在当前页结果上做包含匹配，启用 ID 过滤时页面使用过滤后的行数；需要完整检索时建议结合动作或分页逐页核对。

## 字段与权限

| 字段/权限 | 说明 | 默认值 | 风险 |
|---|---|---|---|
| 通知 `type` | 当前写入类型：`pipeline`、`artifact_cleanup`、`storage_cleanup`、`compress_plan`、`artifact_export` | 无 | 类型由各业务服务写入 |
| 通知 `title/content/link` | 展示文本、本地化 key/参数与跳转路径 | 无 | 链接错误会影响点击跳转 |
| 通知 `is_read/read_at` | 已读状态与已读时间 | `false` | 仅本人可标记已读 |
| 审计 `action/resource/resourceId` | 动作、资源类型与资源标识 | 无 | 页面筛选为精确匹配 |
| 审计 `detailJson` | 详情 JSON（管理操作多为空，跨服务记录安全摘要） | 空 | 接口返回，页面列表未展示 |
| 审计角色 | `PLATFORM_ADMIN`、`TENANT_ADMIN` | 仅管理员 | 其他角色无审计查询权限 |
| GPU 告警权限 | 规则读取 `gpu:read`，新建/更新/删除 `gpu:update`；事件读取 `gpu:read` | 按角色 | 权限拦截开启时生效 |
| GPU 告警规则 `durationSeconds` | 连续满足窗口（秒） | `60` | 过短易抖动，过长延迟告警 |
| GPU 告警规则 `channel` | `webhook`/`wecom`/`email` | `webhook` | 渠道目标配置错误会静默跳过 |
| `MAAS_ALERT_SMTP_*` | GPU/路由告警邮件 SMTP 参数 | 空（端口 587、STARTTLS 开） | 凭据需保密；未配置不发送邮件 |
| `MAAS_GPU_ALERT_WEBHOOK` / `MAAS_ALERT_WECOM` | GPU 告警全局默认目标 | 空 | 需在运行环境注入 |
| `MAAS_SERVING_ROUTE_ALERT_WEBHOOK*` | Canary 回滚 Webhook 与签名/重试 | 空 / 3 次 / 1000ms | 密钥与接收方需一致 |
| `MAAS_IMAGE_NOTIFY_WEBHOOK` | 镜像拉取/扫描事件 Webhook | 空 | 仅外发通知，不阻断任务 |

权限补充：站内通知接口基于当前登录用户上下文（`tenantId` + `userId`）隔离；审计日志与平台/租户告警接口使用 `@RequireRole` 限制为平台管理员或租户管理员；GPU 告警接口使用 `@RequirePermission`。权限拦截开关 `security.permission_enabled` 默认关闭，平台管理员始终放行。

## 验证结果

- 站内通知：触发一次流水线运行或压缩方案执行后，对应创建者可在铃铛看到未读增加、点击后跳转并变为已读、未读数归零；接口核对：
  ```bash
  curl -s -H "Authorization: Bearer $TOKEN" http://localhost:18080/api/v1/notifications/unread-count
  curl -s -H "Authorization: Bearer $TOKEN" "http://localhost:18080/api/v1/notifications?limit=50"
  ```
- 审计日志：完成一次租户/用户/系统设置修改或登录后，在 `/admin/audit` 或接口 `GET /api/v1/admin/audit-logs?action=update&resource=config` 能看到新记录；跨服务审计可观察服务日志中的 `[AUDIT] write failed` 是否出现。
- GPU 告警：规则创建后等待持续窗口，事件页出现 `firing`；恢复后变为 `resolved`。scheduler 日志可观察 `[GPU ALERT] email sent`、`email skipped` 或 `notify failed`；规则停用/删除后原 firing 事件自动关闭。
- 外发渠道：Canary 回滚日志出现 `[ROUTE ALERT] webhook sent`/`email sent`；镜像 Webhook 可在接收端核对事件；监控栈启动后访问 `http://localhost:19090`（Prometheus）、`http://localhost:19093`（Alertmanager）、`http://localhost:13000`（Grafana）。

## 风险与回滚

- 删除或停用 GPU 告警规则会立即把该规则下 `firing` 事件置为 `resolved`，且规则历史不保留；需要保留时优先选择「停用」前记录规则内容，误删后需重新创建。
- 修改 Webhook 目标/密钥可能造成签名校验失败或通知丢失；轮换 `MAAS_SERVING_ROUTE_ALERT_WEBHOOK_SECRET` 时需与接收方同步切换，并观察重试日志。
- 邮件配置错误可能导致告警无法触达；Compose 已默认关闭 `MANAGEMENT_HEALTH_MAIL_ENABLED`，避免未配置 SMTP 时健康检查被判 DOWN，但邮件通道本身仍需单独验证。
- 审计日志当前没有界面删除/导出能力；如确需归档或清理，应先备份数据库并评估合规要求，禁止直接修改已写入记录。跨服务审计/通知失败不会回滚业务，需要结合业务日志排查。
- 告警规则阈值/持续窗口设置过窄会导致告警风暴，过宽会漏报；变更后先在事件页观察一个窗口周期。
- 监控栈与告警通知（Alertmanager）使用独立的 SMTP/Webhook 环境变量，与应用内 GPU 告警配置互不复用，部署时需分别核对。

## 相关文档

- [GPU 治理](./04-gpu-governance.md)
- [部署环境变量规范](../ref/deploy-env.md)
- [部署 FAQ：安全与访问](../ref/deployment-faq/08-security-access.md)
- [故障排查（Troubleshooting）](../ref/troubleshooting.md)
- [AI 流水线运维 Runbook](../ref/pipeline-operations-runbook.md)
- 监控与告警说明
- GPU 告警邮件 P0+P1 记录
- 会话协议（体验调用事件背景）
