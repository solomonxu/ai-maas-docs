# 系统设置

[简体中文](./02-system-settings.md) | [English](./02-system-settings.en.md)

> 适用对象：平台管理员（`PLATFORM_ADMIN`）与租户管理员（`TENANT_ADMIN`）；普通用户仅可查看部分设置并修改自身的界面/账户选项
> 前置条件：已登录；具备管理权限；部署环境已配置 `MAAS_SECRET_KEY`（用于加密保存 Token/API Key）和公网访问相关环境变量
> 风险级别：中高（涉及镜像源、访问令牌、配额默认值、公开发布策略、NSFW 开关与权限拦截开关）
> 验证版本：基于当前仓库代码与接口核对（2026-12-15）

## 概述

系统设置页面为 `/settings`（侧边栏用户菜单「设置」或「管理面板」外的设置入口），由前端 `SettingsView` 与 `admin-service` 的 `/api/v1/admin/settings` 接口承载。设置项以键值对写入 `admin.system_setting`：

- 平台管理员调用设置接口未带 `tenantId` 时作用域为全局租户 `0`；带 `tenantId` 可读写指定租户。
- 租户管理员调用时自动限定为本租户（`scopeTenant`）。
- 敏感键 `token.hf`、`token.modelscope` 加密存储，列表接口只返回掩码；写入时值为空会被跳过，表示「不修改」，不会清空已有值。
- 页面还包含账户安全、安全总开关、图像生成策略、外观与语言、关于等本地或跨服务配置。

公共访问配置不是设置页表单，而是由管理面按当前请求 Host 与部署环境变量派生的只读接口 `GET /api/v1/system/public-config`；前端启动时加载该配置并用于 API/文件/WS/Webhook 地址回退。

当前版本**没有独立的公告编辑/发布页面或公告设置键**；站内通知由各业务动作产生并写入通知表（见 [通知与审计](./07-notifications-and-audit.md)）。GPU 空闲卸载策略与告警规则在 `GPU 治理`（[04 GPU 治理](./04-gpu-governance.md)）维护。


![系统设置](../images/admin-guide/zh/system-settings.png)

*图 1：系统设置*

## 入口

- 系统设置：`/settings`，左侧分组为「镜像站」「存储」「访问令牌」「智伴模型」「默认配额」「流水线成本」「公开发布策略」「账户安全」「安全」「图像生成」「外观与语言」「关于」；普通用户的「安全」分组隐藏，其余管理相关输入框禁用。
- 管理面板补充入口：
  - 「管理面板 → 智伴模型」`/admin/assistant`：平台管理员可按租户 ID 查看/保存配置并执行连通性测试，租户管理员固定本租户。
  - 「管理面板 → GPU 策略」`/admin/policies`：见 GPU 治理章节。
  - 「管理面板 → 计量与配额」`/admin/usage`：配额与用量，配合「默认配额」分组使用。
  - 「管理面板 → 概览」`/admin/overview`。
- 公共访问配置：`GET /api/v1/system/public-config`（免登录白名单）。
- 主要接口：
  - 设置读写：`GET/PUT /api/v1/admin/settings`（`tenantId` 可选）。
  - 公共访问：`GET /api/v1/system/public-config`。
  - 智伴配置：`GET/PUT /api/v1/admin/assistant/model-config`、`POST /api/v1/admin/assistant/model-config/test`。
  - 默认配额：`GET /api/v1/admin/quota/defaults`。
  - 权限开关与角色权限由 `/api/v1/admin/settings` 和 `/api/v1/admin/roles` 协同生效。

## 操作步骤

### 1. 配置镜像站、存储与访问令牌

1. 进入「设置 → 镜像站」，填写「HuggingFace 镜像」（如 `https://hf-mirror.com`）与「ModelScope 镜像」（可空），点击保存。
2. 运行时会读取这些键（`mirror.hf`、`mirror.modelscope`）：`model-puller`、`dataset-importer`、`model-trainer`、`model-compressor` 在启动或任务开始时读取，**显式环境变量优先**；保存镜像站配置后按页面提示重启对应运行时（或等待下次任务刷新）生效。
3. 进入「设置 → 访问令牌」：
   - 填写 HF Token（`token.hf`）用于 gated/私有模型；
   - 填写 ModelScope Token（`token.modelscope`）用于私有/需申请模型；
   - 已保存值只显示掩码，留空表示不修改；保存后需重启相应运行时或等待任务刷新。
   - 若未配置 `MAAS_SECRET_KEY`（兼容旧 `MAAS_ADMIN_SECRET` / `MAAS_ASSISTANT_SECRET`），后端拒绝保存敏感设置并提示「未配置加密密钥」。
4. 进入「设置 → 存储」，可编辑「默认模型桶/路径」（键 `storage.defaultPath`，页面默认显示 `s3://maas-models/base-models/`）。当前仓库中未发现其他服务消费该键，修改前请核对自定义集成，避免误以为会迁移现有模型路径。

### 2. 配置智伴模型

1. 进入「设置 → 智伴模型」或在「管理面板 → 智伴模型」中配置。
2. 查看当前来源（`system` / `tenant` / `none`）与 API Key 掩码；填写 `API Base URL`、`API Key`、`模型`、`温度`（0–2，默认 0.7）、`最大 Token 数`（正整数，默认 2048）。
3. 平台管理员在管理面板可切换租户 ID：`tenantId=0` 保存为系统默认，其他租户保存为租户覆盖；租户管理员只操作本租户。
4. API Key 留空表示不修改；保存后点击「连通性测试」，返回模型名与耗时即视为连通。若提示未配置加密密钥，请在部署环境配置 `MAAS_SECRET_KEY`（或 `MAAS_ASSISTANT_SECRET`）并重启 `assistant-service`。

### 3. 配置默认配额与流水线成本

1. 进入「设置 → 默认配额」，设置 `quota.default.cost_yuan`（元）、`quota.default.tokens`（个）、`quota.default.gpu_hours`（小时），保存。留 `0` 在计量页表示不限制。
2. 这些默认值由「管理面板 → 计量与配额」的「重置默认」读取：点击「重置默认」只回填表单，仍需点击「保存」写入租户 `quota_json`。
3. 进入「设置 → 流水线成本」，设置：
   - `cost.gpu_hourly_cny`（GPU 小时单价，元）
   - `cost.token_per_1k_cny`（每千 completion token 单价，元）
   - `cost.storage_gb_month_cny`（存储 GB/月单价，元）
   - `cost.eval_cny`（单次评测成本，元）
   - `cost.storage_retention_days`（存储摊销天数，默认 30）
   - `cost.gpu_share_factor` / `cost.storage_share_factor`（分摊系数，默认 1）
   - `cost.budget_cny`（运行成本预算，元）
   保存后可用于流水线成本预估/成本中心；流水线 Runner 仍可用环境变量覆盖。
4. 计量服务的单价键为 `price.assistant.call_yuan`、`price.assistant.token_k_yuan`、`price.training.hour_yuan`、`price.gpu.hour_yuan`；当前设置页未提供这些键的可视化编辑，未配置时按 0 计算。计量任务默认每日 `01:10` 汇总昨日（`maas.admin.metering-cron` 可覆盖），也可在「计量与配额」手动刷新。

### 4. 配置公开发布策略

1. 进入「设置 → 公开发布策略」，设置：
   - 「启用公开快速通道」：`artifact.publication.fast_enabled`（默认开启）
   - 「快速通道自动审批」：`artifact.publication.fast_auto_approve`（默认开启；快速通道关闭时禁用）
   - 「要求第二人审批」：`artifact.publication.fast_require_second_confirm`（默认关闭；自动审批关闭时禁用）
   - 「默认公开联系人」：`artifact.publication.public_contact`
   - 「默认公开标签」：`artifact.publication.default_tags`（逗号分隔）
2. 关闭自动审批或要求第二人审批后，快速发布保存公开卡并完成预检后会进入待审批，不自动导出；第二人审批时审批人不能等于提交人。
3. 事件写入审计日志；策略明细与公开卡流程见 Model Card 与发布门禁。

### 5. 配置图像生成与安全开关

1. 「设置 → 图像生成」：开启「启用 NSFW 全局检测」会写 `imagegen.nsfw.enabled=true`；serving 向 `imagegen-worker` 下发 `postprocess.nsfw=true`。若 worker 未配置分类器，任务按 fail-closed 失败，开启前确认已部署 NSFW 模型。
2. 「设置 → 安全」（仅管理员可见）：「开启权限级拦截」写 `security.permission_enabled`，默认关闭；开启前会二次确认。网关缓存权限约 10 秒，平台管理员始终放行；配置不当可立即关闭回滚。
3. 「设置 → 账户安全」：点击「修改密码」，输入旧密码与新密码（后端要求 8–64 位）；成功后撤销会话，强制改密场景需重新登录。密码规则与账号管理见 [01 租户、用户与角色](./01-tenants-users-roles.md)。

### 6. 外观、语言与关于

1. 「设置 → 外观与语言」：主题在 `system/light/dark` 间切换；界面语言从语言下拉选择；「拉取轮询间隔」可选 3/5/10/30 秒，保存后写入浏览器 `localStorage`（键 `poll-interval`），仅影响当前浏览器。
2. 「设置 → 关于」：版本显示前端内置值 `0.1.0`；「后端健康状态」通过请求 `GET /api/v1/system/public-config` 是否成功显示正常/不可用，可作为管理面连通性快速检查。

### 7. 查看公共访问配置

1. 公共访问配置由 `PublicConfigService` 解析：若设置 `MAAS_PUBLIC_BASE_URL` 则以其为基础地址；否则按当前请求 Host + `MAAS_PUBLIC_PORT`（默认 18080）派生。`instanceId` 取 `MAAS_PLATFORM_INSTANCE_ID`（默认 `default`）。
2. 返回字段：`instanceId`、`gatewayBaseUrl`、`apiBaseUrl`、`apiPath`（`/api/v1`）、`fileServiceBaseUrl`、`fileServicePath`（`/api/v1/files`）、`wsBaseUrl`、`webhookBaseUrl`；不包含任何密钥或内部服务地址。
3. 若反代/域名环境返回的地址不正确，请调整部署变量 `MAAS_PUBLIC_BASE_URL`、`MAAS_PUBLIC_PORT`、`MAAS_HOST_IP` 并重启相关服务，详见 [部署环境变量规范](../ref/deploy-env.md)。

## 字段与权限

| 字段/键 | 说明 | 默认/取值 | 风险 |
|---|---|---|---|
| `mirror.hf` / `mirror.modelscope` | 模型/数据集拉取镜像站 | UI 默认 `https://hf-mirror.com` / 空 | 仅在未显式设置运行时 env 时作为默认值；保存后需重启/等待任务 |
| `storage.defaultPath` | 默认模型桶/路径设置项 | `s3://maas-models/base-models/` | 当前仓库未见其他服务消费该键，修改前核对集成 |
| `token.hf` / `token.modelscope` | HuggingFace/ModelScope 访问令牌 | 空 | 加密存储；留空不修改；更换加密密钥后旧密文不可解 |
| 智伴 `baseUrl` / `apiKey` / `model` | OpenAI 兼容接口配置 | `baseUrl` 与 `model` 必填 | API Key 加密存储、仅回掩码；未配密钥禁止保存 |
| 智伴 `temperature` / `maxTokens` | 采样温度与单次上限 | `0.7` / `2048`（温度 0–2） | 过大影响成本与输出稳定性 |
| `quota.default.cost_yuan` / `.tokens` / `.gpu_hours` | 计量页重置默认配额 | `0` / `0` / `0`（0=不限制） | 修改只影响后续重置默认，不自动写历史租户 |
| `cost.*` | 流水线成本单价/系数/预算 | 多为 `0`，天数 `30`，系数 `1` | 直接影响成本预估；Runner 环境变量可覆盖 |
| `artifact.publication.*` | 公开快速通道/审批/联系人/标签 | 快速通道与自动审批默认开，第二人确认默认关 | 放宽审批会改变公开流程门禁 |
| `imagegen.nsfw.enabled` | NSFW 全局检测开关 | 关闭 | 开启且分类器缺失时任务 fail-closed |
| `security.permission_enabled` | 权限拦截总开关 | `false` | 开启后角色权限不足会 403；平台管理员放行 |
| `/api/v1/admin/settings` | 设置读写成对接口 | 需 `PLATFORM_ADMIN` 或 `TENANT_ADMIN` | 平台管理员不传 `tenantId` 作用全局 `0`；租户管理员自动限定本租户 |
| `/api/v1/system/public-config` | 公共访问配置接口 | 免登录 | 依赖 Host/端口/反代头；返回错误地址会影响脚本、WS、Webhook |

注意：后端更新设置时跳过空字符串，因此不能在页面上通过留空来删除已有配置项；如需清除 `storage.defaultPath`、已保存 Token 或公开策略文本，应由管理员在确认影响后通过数据库维护流程处理。当前设置页没有公告配置项。

## 验证结果

- 保存镜像站/Token/成本/配额/公开发布/NSFW 后重新进入对应分组，值正确回显；Token 仅显示掩码；审计日志可查到 `resource=config` 的更新记录。
- 智伴配置保存后来源显示 `system` 或 `tenant`，连通性测试返回 `ok=true`、模型名与耗时；未配置加密密钥时页面出现黄色提示且保存 API Key 被拒绝。
- 修改默认配额后，在「管理面板 → 计量与配额」点击「重置默认」应回填新的默认值，再点击「保存」写入租户配额；用量统计可通过「刷新统计」触发。
- 开启 `security.permission_enabled` 后约 10 秒内生效；未授权角色调用受保护接口返回 403，平台管理员正常；关闭开关后恢复放行。
- 开启 NSFW 后，新建图像生成任务按 serving 策略携带检测参数；分类器未接入时任务失败并给出原因。
- 公共访问配置可用以下命令核对返回地址是否与浏览器/反代访问一致：
  ```bash
  curl -s http://<管理面地址>:18080/api/v1/system/public-config
  ```
- 「关于」页显示后端健康状态为「正常」；公共访问配置请求失败时会显示「不可用」。

## 风险与回滚

- **Token/API Key 加密密钥变更**会导致既有密文无法解密；变更 `MAAS_SECRET_KEY`（或旧回退变量）后需重新保存系统 Token 与智伴 API Key。
- **系统设置无法通过留空清空**；若写入错误值只能覆盖为新的非空值，或按数据库变更流程谨慎清理并记录审计。
- **权限拦截开启**可能导致非管理员用户被拒绝访问；先配置好角色权限矩阵，出现问题时立即关闭 `security.permission_enabled`。
- **镜像站/Token** 错误会导致模型或数据集拉取失败/403；回滚为原地址或清空运行时显式环境变量冲突后重启运行时。
- **NSFW 开启**会引入分类器依赖与额外耗时；若缺少分类器可能阻断所有生图任务，可按需关闭开关回滚。
- **公开发布策略**放宽/收紧会影响公开审批与导出门禁；变更后抽查公开卡快速通道判定与审批人规则。
- **公共访问配置**错误会影响节点一键接入、文件预览、WebSocket 与 Webhook；优先通过部署变量修正，避免在页面中直接修改数据库。
- 修改成本/配额/公开策略前建议导出当前 `admin.system_setting` 键值与审计记录，便于误配后恢复。

## 相关文档

- [部署环境变量规范](../ref/deploy-env.md)
- [部署时区指南](../ref/deployment-timezone.md)
- 用户手册：管理面板与设置
- [租户、用户与角色](./01-tenants-users-roles.md)
- [GPU 治理](./04-gpu-governance.md)
- [通知与审计](./07-notifications-and-audit.md)
- Model Card 与发布门禁设计
- [部署常见问题](../ref/deployment-faq/README.md)
