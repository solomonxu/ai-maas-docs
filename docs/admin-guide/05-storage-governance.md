# 存储治理

[简体中文](./05-storage-governance.md) | [English](./05-storage-governance.en.md)

> 适用对象：平台管理员与租户管理员
> 前置条件：已部署 `compress-service` 与 `artifact-service`；两者可访问对象存储桶 `ARTIFACT_BUCKET`（默认 `maas-artifacts`）并共享当前数据库；已配置 MinIO 凭据；具备管理员权限
> 风险级别：高（清理请求进入 7 天缓冲后到期会物理删除对象与记录，涉及压缩失败前缀、DEV 制品与训练制品保留）
> 验证版本：基于当前仓库代码与存储治理记录核对（2026-12-15）

## 概述

存储治理页面 `/settings/storage` 面向管理员，提供只读存储概览、孤儿 MinIO 前缀扫描、清理候选 dry-run，以及人工确认的清理请求/批量清理/条件清理/清理历史。后端能力分布在两个服务：

- **`compress-service`（`/api/v1/compression-storage/**`）**：统计 `artifact.model_artifact`、`compression_plan_run`、`compression_step_log` 等元数据；扫描 `ARTIFACT_BUCKET` 下 `compress/`（配置项 `maas.storage.artifact-prefix`）前缀并与 `compression_job`/`model_artifact.storage_uri` 比对；处理 `failed_run_prefix`（失败/取消压缩任务残留前缀）清理请求。
- **`artifact-service`（`/api/v1/artifacts/**`）**：处理 `dev_artifact`（压缩/训练的 DEV 制品）清理请求，执行引用检查、软删除、7 天缓冲、取消恢复、到期物理删除；提供 legal hold / 保留期后端 API；定时任务 `ArtifactRetentionScheduler` 按保留策略自动提交训练 DEV 制品清理请求。

关键边界：

- 所有清理请求都进入 **7 天缓冲**（`purgeAfter = now + 7d`），期间可取消恢复；到期由后台每小时巡检重新检查引用后物理删除。
- 孤儿 MinIO 前缀**当前只统计、不提供物理删除**：页面仅展示，dry-run 中 `orphan_prefix` 无 `sourceId`、不可勾选或提交单条/批量清理，条件清理也会跳过它。
- dry-run 不是删除授权：即便候选未显示阻断，提交清理时服务端仍会再次执行引用检查。
- 概览中的 Artifact 总量来自数据库元数据 `size_bytes`，不是实时 MinIO 桶占用；真正对象体积需以对象存储侧或孤儿扫描结果为准。


![存储治理](../images/admin-guide/zh/storage-governance.png)

*图 1：存储治理*

## 入口

- 前端导航：**基础设施 → 存储治理** `/settings/storage`；仅 `PLATFORM_ADMIN` / `TENANT_ADMIN` 显示入口。
- 页面区域：受控清理提示、概览统计卡与分面、孤儿 MinIO 前缀、清理候选 dry-run、待清理请求 / 清理历史。
- 主要接口：
  - 只读治理：`GET /api/v1/compression-storage/overview`、`GET /api/v1/compression-storage/orphan-prefixes?limit=200`、`GET /api/v1/compression-storage/dry-run?days=30&type=all&limit=100`
  - 单条清理：`POST /api/v1/compression-storage/cleanup/failed-run/{jobId}`、`POST /api/v1/artifacts/{id}/cleanup`
  - 取消与查询：`POST /api/v1/compression-storage/cleanup/jobs/{id}/cancel`、`GET /api/v1/compression-storage/cleanup/jobs?status=`、`POST /api/v1/artifacts/cleanup/{jobId}/cancel`、`GET /api/v1/artifacts/cleanup/jobs?status=`
  - 批量：`POST /api/v1/compression-storage/cleanup/batch-preview`、`POST /api/v1/compression-storage/cleanup/batch`（支持 `Idempotency-Key`）、`POST /api/v1/compression-storage/cleanup/conditional`
  - 制品检查/保留：`GET /api/v1/artifacts/{id}/cleanup/check`、`POST /api/v1/artifacts/{id}/retention-policy`
- 清理结果站内通知：物理删除成功/失败/阻断会写站内通知，链接 `/settings/storage`。

## 操作步骤

### 1. 查看存储使用概览

1. 进入「存储治理」。顶部黄色提示说明「受控清理（7 天缓冲）」：dry-run 与提交请求不会立即删除，提交后可取消。
2. 统计卡展示：
   - **Artifact 总量**：未删除制品数量与元数据大小合计；
   - **压缩 Run**：压缩运行总数与状态种类数；
   - **Step 日志**：`compression_step_log` 行数与表占用估算；
   - **孤儿前缀**：扫描后的前缀数量与字节（未扫描显示「尚未扫描」）。
3. 分面面板展示 Artifact 按阶段（`stage`）、按来源（`source_type`）、按年龄（`<7d`、`7-30d`、`>30d`）分布，以及压缩 Run 按状态分布；无数据时显示「暂无数据」。
4. 点击「刷新概览」或页面刷新控件可手动刷新，成功会提示「存储概览已刷新」。概览只查数据库，不扫描对象存储。

### 2. 扫描孤儿 MinIO 前缀（只读）

1. 在「孤儿 MinIO 前缀」面板点击「扫描」，调用 `GET /api/v1/compression-storage/orphan-prefixes?limit=200`（后端限制 1–1000）。
2. 扫描会列出桶 `ARTIFACT_BUCKET` 下 `compress/` 前缀对象，按 `compress/tenant-*/<job-slug>/` 聚合对象数与字节，再与 `compression_job`（按 id/tenant/name 生成 slug）和未删除 `model_artifact.storage_uri` 比对，找出无对应记录的前缀。
3. 结果展示扫描对象数、前缀数、孤儿数与字节；表格列出前缀、对象数、体积（最多返回 `limit` 条，超出时接口 `truncated=true`）；未发现时显示「未发现孤儿前缀」。
4. 该扫描只读、不删除；大桶扫描为同步请求，可能较慢，建议避开高峰并先用较小范围验证。

### 3. 生成清理候选 dry-run

1. 在「清理候选 dry-run」面板设置筛选条件：
   - 「早于」天数：默认 30 天，页面允许 1–3650；
   - 候选类型：`all` / `failed_run_prefix` / `orphan_prefix` / `dev_artifact`；
   - 点击「生成预览」，调用 `GET /api/v1/compression-storage/dry-run?days=&type=&limit=100`（后端限制 1–500）。
2. 候选生成规则：
   - `failed_run_prefix`：`compression_job` 状态为 `failed` 或 `cancelled`、无 `output_artifact_id`、创建时间早于截止时间，且对应前缀下存在对象；警告提示提交后进入 7 天缓冲。
   - `orphan_prefix`：无对应压缩任务/未删除制品记录的前缀；警告提示无对应压缩任务，当前仅展示不可提交。
   - `dev_artifact`：未删除、`source_type=compression`、`stage=DEV`、创建早于截止时间、无未删除子制品且未被 `compression_job` 的 `source_artifact_id`/`output_artifact_id` 引用的制品；警告提示提交时 artifact-service 会再次执行引用检查。
3. dry-run 结果显示扫描前缀数、候选数量与字节、提示语以及候选表（类型、目标、体积、阻断/警告、操作）；超出 `limit` 时 `truncated=true`，候选表只展示部分结果。**dry-run 不执行任何删除**。

### 4. 提交单条清理请求（进入 7 天缓冲）

1. 在 dry-run 候选表中，仅 `dev_artifact` 与 `failed_run_prefix` 且带 `sourceId` 的行可勾选/显示「提交清理」；`orphan_prefix` 显示 `—`。
2. 点击「提交清理」并确认：
   - `dev_artifact` 调用 `POST /api/v1/artifacts/{id}/cleanup`（原因 `storage governance P1`）；artifact-service 先做前置检查，通过后把制品软删除为 `deleted=1`、`status=deleted`，保留 `previous_status`，并创建 `pending` 清理任务。
   - `failed_run_prefix` 调用 `POST /api/v1/compression-storage/cleanup/failed-run/{jobId}`（原因 `storage governance P1`）；要求任务仍为 `failed/cancelled`、无产物、前缀下有对象且无其他 `pending` 请求；记录前缀、对象数、字节与 `purge_after=now+7d`。
3. 提交成功后页面提示进入 7 天缓冲，并刷新「待清理请求 / 清理历史」列表与 dry-run 预览。
4. 在「待清理请求 / 清理历史」中，`pending` 请求可点击「取消」：
   - 制品清理取消会把制品恢复为 `previous_status`（默认 `registered`）并清除删除标记，任务置 `cancelled`；
   - 压缩前缀清理取消把任务置 `cancelled`，前缀对象不动。

### 5. 批量清理与预览

1. dry-run 列表中勾选多个可清理候选（仅 `dev_artifact`/`failed_run_prefix` 且带 `sourceId`），或点击「全选可清理」；页面显示已选数量。
2. 点击「预览选中」调用 `POST /api/v1/compression-storage/cleanup/batch-preview`，返回 `ready`、总字节与每项 `eligible`/`blockers`/`target`；单次最多 100 项。
3. 仅当 `ready=true` 时「提交选中清理（7 天缓冲）」可用；提交调用 `POST /api/v1/compression-storage/cleanup/batch`，前端自动生成 `Idempotency-Key`（后端按租户+用户+键缓存 24 小时；同键同请求返回缓存结果，同键不同请求报错）。
4. 批量提交采用补偿式 Saga：先整体预览，全部通过后逐项提交；中途失败时对已提交项执行取消补偿，结果展示 `requested`、`failures` 与 `compensated`；不会立即物理删除，最终仍进入 7 天缓冲。

### 6. 按条件清理

1. 在 dry-run 工具栏点击「按条件清理」，确认提示「按当前类型和天数提交清理？阻断项会自动跳过，请求进入 7 天缓冲。」
2. 前端调用 `POST /api/v1/compression-storage/cleanup/conditional`，请求参数为当前 `candidateType`、`days`、`limit=100` 与原因 `storage governance P2 conditional`。
3. 后端按天数/类型生成 dry-run 候选，只保留 `failed_run_prefix` 与 `dev_artifact` 中带 `sourceId` 的项；对全部候选项做批量预览，自动跳过有阻断项的条目，只提交可清理项，返回结果消息会包含跳过阻断数量。
4. 若没有候选或全部被阻断，返回失败消息并提示；成功后刷新清理任务列表与预览。

### 7. 查看待清理请求 / 清理历史与通知

1. 「待清理请求 / 清理历史」面板可筛选状态：`pending`（待清理）、`purged`（已完成）、`blocked`（已阻断）、`cancelled`（已取消）、`all`（全部）；点击「刷新」重新加载两个服务的清理任务并合并展示。
2. 表格列：来源（`artifact` 或 `compression`）、目标（`artifact:<id>` 或压缩前缀）、状态、删除时间（`purgeAfter`）、操作（仅 `pending` 可取消）。
3. 物理清理成功/失败/阻断会写入站内通知（类型 `artifact_cleanup` / `storage_cleanup`，链接 `/settings/storage`），可在通知中心查看；审计日志记录清理请求/取消/清理/阻断动作。
4. 后台到期巡检：`artifact-service` 与 `compress-service` 默认首启延迟 5 分钟、每小时扫描一次（每次最多 50 条），处理 `pending` 且 `purge_after <= now()` 的任务。

### 8. 制品保留策略、legal hold 与训练 DEV 自动保留

1. 制品保留策略由 `ArtifactRetentionScheduler` 执行：默认启用（`maas.artifact.retention.enabled=true`，部署变量 `MAAS_ARTIFACT_RETENTION_ENABLED`），保留天数默认 30 天（`MAAS_ARTIFACT_RETENTION_DAYS`）；首次延迟 10 分钟、每日扫描一次。
2. 扫描对象为 `source_type=training`、`stage=DEV`、状态 `registered` 或 `available`、创建时间早于保留截止时间的训练制品；命中后调用 `ArtifactCleanupService.request` 提交 7 天缓冲清理请求（原因 `retention policy <days>d`），跳过被引用/阻断项。
3. legal hold 与保留期当前仅提供后端 API，尚未提供制品详情前端入口：
   - `POST /api/v1/artifacts/{id}/retention-policy`，请求体 `{ "legalHold": true/false, "reason": "...", "retentionUntil": "<ISO-8601 时间，可空>" }`；
   - `legal_hold=true` 阻止清理；`retention_until` 未到期阻止清理；前置检查会返回对应阻断原因；
   - 设置动作写 `ARTIFACT_RETENTION_POLICY` 审计。

### 9. 到期物理删除与阻断恢复

1. 到期时 artifact-service 重新执行前置检查；若出现新的阻断项（如新增子制品、公开卡发布/导出、被压缩/推理/图像生成/评测引用、存在运行中训练任务引用等），会把制品从软删除恢复为 `previous_status`、清除删除标记，任务置 `blocked` 并记录 `error_message`、审计与通知。
2. 通过检查后，artifact-service 删除 `storageUri` 对应 MinIO 前缀下所有对象，将引用该制品的训练任务 `output_artifact_id` 置空，物理删除 `model_artifact` 行，任务置 `purged` 并记录 `purged_at`。若对象存储删除抛错，任务保留 `pending` 并写入 `error_message`，等待下一轮巡检重试并发送失败通知。
3. 压缩失败前缀到期时重新确认任务仍无 `output_artifact_id`；有产物则置 `blocked` 并通知，否则删除该前缀下所有对象、任务置 `purged`。清理过程写压缩审计与通知。

## 字段与权限

| 字段/类型 | 说明 | 默认/取值 | 风险 |
|---|---|---|---|
| 概览 `artifactCount` / `artifactBytes` | 未删除制品数量与元数据大小合计 | 数据库统计 | 不是 MinIO 实际桶占用 |
| 概览 `artifactsByStage` / `artifactsBySource` / `artifactsByAge` | 按阶段/来源/年龄分面 | `<7d` / `7-30d` / `>30d` | 仅展示未删除制品 |
| 概览 `runsByStatus` / `logRows` / `logBytes` | 压缩运行状态分布与 Step 日志表占用 | 数据库统计 | 日志表大小随任务增长 |
| 概览/dry-run `deletionEnabled` | 只读语义标志（当前接口固定 `false`） | `false` | 实际删除只通过清理请求进入 7 天缓冲实现 |
| 孤儿扫描 `scannedObjects` / `prefixCount` / `orphanCount` / `orphanBytes` / `truncated` | 压缩前缀扫描结果 | 按 `limit` 截断 | 只读统计，不提供删除 |
| 候选类型 | `failed_run_prefix` / `orphan_prefix` / `dev_artifact` | `all` 包含三类 | `orphan_prefix` 不可提交清理 |
| 清理任务状态 | `pending` / `purged` / `blocked` / `cancelled` | 新请求 `pending` | 仅 `pending` 可取消；`purged` 不可恢复 |
| 制品的清理阻断项 | 非 DEV、非 training/compression 来源、legal hold、仍在保留期、状态非 registered/available、存在子制品、公开卡导出/发布记录、被压缩任务/方案引用、被推理实例/图像生成任务引用、被评测任务/结果引用、被运行中训练任务引用 | 任一命中即阻断；引用查询失败 fail-closed | dry-run 与服务端检查不一致时以服务端为准 |
| 压缩失败前缀阻断 | 仅 `failed/cancelled`、无产物、前缀有对象、无其他 `pending` 请求 | 不满足返回错误 | 到期若出现产物会转 `blocked` |
| `purgeAfter` | 计划物理删除时间 | 提交时间 + 7 天 | 期间可取消；到期后按小时巡检处理 |
| `Idempotency-Key` | 批量提交幂等键（自动生成） | 24 小时缓存 | 同键不同请求报错；重复提交返回缓存结果 |
| 批量/预览上限 | 单次最多预览/清理 100 项；dry-run 默认 100、后端上限 500；孤儿扫描后端上限 1000 | 以请求与后端钳制为准 | 大请求可能耗时，建议分批 |
| `ARTIFACT_BUCKET` / 压缩前缀 | 压缩产物桶与 `compress/` 前缀 | `maas-artifacts` / `compress` | 配置不一致会导致扫描/清理目标错误 |
| `MAAS_ARTIFACT_RETENTION_ENABLED` / `_DAYS` | 训练 DEV 制品自动保留清理开关与天数 | `true` / `30` | 开启后旧训练 DEV 制品会自动进入 7 天清理缓冲（仍受引用检查阻断） |
| legal hold / `retention_until` | 阻止制品清理的保留策略（API 设置） | 无 | 当前无前端入口；需通过 API/运维流程设置并记录审计 |

权限说明：`StorageGovernanceController` 与 `ArtifactCleanupController` 使用 `@RequireRole({"TENANT_ADMIN"})`，`RoleInterceptor` 对 `PLATFORM_ADMIN` 始终放行，因此平台管理员与租户管理员均可访问。需要特别注意：当前概览/孤儿扫描/清理任务列表与按 ID 提交/取消在服务端未显式按租户过滤（查询与对象检查以全局或对象自身租户字段为准），多租户部署中请将管理员权限授予可信人员，并在提交前核对目标制品 ID、任务 ID 与前缀。页面入口只对管理员显示；普通用户无法进入 `/settings/storage` 办理清理。

## 验证结果

- 打开页面概览卡与分面显示数据库统计；点击「刷新概览」提示成功并更新数值；无数据分面显示「暂无数据」。
- 点击「扫描」后显示扫描对象数、前缀数、孤儿数与字节；无孤儿显示「未发现孤儿前缀」；大桶时可看到结果被截断的提示。
- 生成 dry-run 后候选数量/字节与页面筛选一致；`orphan_prefix` 无提交按钮；勾选候选「预览选中」返回每项字节与阻断项，全部可清理时才能提交。
- 提交单条/批量/条件清理后，在「待清理请求 / 清理历史」出现 `pending` 任务与删除时间；取消 `pending` 后制品恢复可见或压缩任务变为 `cancelled`，前缀对象保持不变。
- 检查接口可核对制品前置检查：
  ```bash
  curl -s -H "Authorization: Bearer <token>" -H "X-Tenant-Id: <tenantId>" \
    http://<gateway>/api/v1/artifacts/<artifactId>/cleanup/check
  ```
- 到期后任务变为 `purged`，对应 MinIO 前缀对象与数据库记录消失，训练任务 `output_artifact_id` 被置空；若出现新引用则任务变为 `blocked` 且制品恢复可见。
- 通知中心出现清理结果通知，审计日志/压缩审计可查到请求、取消、清理或阻断记录；批量幂等验证：同一 `Idempotency-Key` 重复提交返回相同清理任务 ID。

## 风险与回滚

- **7 天缓冲是唯一撤销窗口**：请求提交后制品立即软删除（列表不可见/状态 `deleted`），压缩前缀仍在对象存储；取消可恢复，但一旦到期 `purged` 则无法从平台恢复，只能依赖对象存储/数据库备份。
- **孤儿前缀暂不支持平台清理**：不要在 MinIO 控制台手工删除未经确认的对象；应保留扫描证据与台账，待后续专门流程（无引用确认/双人确认或工单）处理。
- **dry-run 不是删除授权**：其引用范围与提交时检查可能不同（新增引用、跨服务引用），务必以提交返回与到期阻断结果为准。
- **引用检查 fail-closed**：任一引用查询异常都会阻断清理，属于安全设计；请先排查数据库/服务可用性，不要绕过检查强行删对象。
- **批量提交失败**会自动补偿已提交请求，但补偿本身也可能失败（结果中未出现在 `compensated` 的项需手工检查并取消）；建议先小批量验证并保留幂等键与返回结果。
- **训练 DEV 自动保留**默认开启且 30 天，可能自动提交历史训练制品清理请求；如需保留更长周期，应调整 `MAAS_ARTIFACT_RETENTION_DAYS`/关闭开关，并对重要制品设置 legal hold / `retention_until` 或纳入备份。
- **legal hold 无前端入口**：通过 API 设置后请在清理任务页面核对制品不再出现为候选/清理被阻断；误设置需调用同一 API 取消 `legalHold` 或调整 `retentionUntil`。
- **MinIO 桶/前缀配置错误**会导致扫描到错误前缀或删除错误对象；变更 `ARTIFACT_BUCKET` 前确认所有服务一致并做好对象存储备份。
- **多租户边界**：当前存储治理查询与清理接口未按请求租户过滤目标对象；多租户部署下请限制管理员范围，并在提交/取消前人工核对目标制品、压缩任务与前缀。
- **删除失败任务保持 `pending`**：对象存储异常会记录 `error_message` 并在下轮巡检重试；排查 MinIO 连通性/权限后观察任务状态，避免重复提交产生混淆。

## 相关文档

- 压缩存储治理 P0b（只读看板/孤儿/dry-run）
- 压缩数据生命周期 P1（失败前缀/DEV 制品/7 天缓冲）
- 用户自助批量清理 P2（预览/批量/补偿）
- 制品清理收口 P3（训练清理/引用/幂等/通知/条件批量）
- 公开发布快速通道 P2（legal hold / 保留期）
- MinIO 侧车布局
- [部署环境变量规范](../ref/deploy-env.md)
- [通知与审计](./07-notifications-and-audit.md)
- [系统设置](./02-system-settings.md)
