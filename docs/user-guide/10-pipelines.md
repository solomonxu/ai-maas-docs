# 训推流水线

[简体中文](./10-pipelines.md) | [English](./10-pipelines.en.md)

> 适用角色：算法工程师、模型工程师、租户操作员；审批与成本规则配置需具备相应管理权限
> 前置条件：已准备基座模型、数据集、制品或评测金标集等对应资源；训练/推理运行时在线；`MAAS_PIPELINE_EXECUTOR_ENABLED=true`（默认开启）
> 验证版本：基于当前仓库代码与接口核对（2026-12）

## 概述

训推流水线把「基座模型 / 数据集 / 模型制品 → 训练 → 制品 → 推理服务 → 模型评测」串成受控路径。它不是任意 DAG，而是按固定路径类型生成固定阶段序列，并在每个阶段复用或创建对应领域资源。

流水线覆盖以下闭环：

- 统一预检与运行绑定预检，提前发现资源、许可证、训练兼容性、运行时与镜像问题；
- 创建草稿 → 预检快照 → 启动（入队）→ 阶段执行 → 成功/失败/取消；
- 失败从失败阶段重试（默认最多 3 次）或复制配置「重新运行」；
- 阶段资源、GPU 归属、实时日志（SSE）、日志检索与归档恢复；
- 流水线模板（定义保存/复用/版本/可见性）与定时/Webhook 触发器；
- 成本中心、月度预算、历史成本估算与可选审批规则。


![训推流水线运行记录](../images/user-guide/zh/pipeline-runs.png)

*图 1：训推流水线运行记录*

## 适用角色与前置条件

- **业务/算法用户**：新建流水线、查看预检与运行详情、取消、重试、重新运行、查看日志与资源。
- **管理员**：配置成本中心、审批规则、模板共享与运行审批。
- **前置条件**：
  1. 按路径准备资源：训练路径需可用基座模型与数据集；部署路径需可用基座或已注册制品；评测路径还需评测金标集。
  2. 对应运行时组件在线（训练阶段需要 `model-trainer` 等训练运行时，推理阶段需要推理运行时），且镜像/引擎能力可用。
  3. 数据集扫描状态不能为 `blocked`；训练数据集 `taskType` 需与训练方法匹配（LoRA/QLoRA/SFT 需要 SFT 数据集），模态需为文本。
  4. 流水线执行器已开启：`MAAS_PIPELINE_EXECUTOR_ENABLED=true`（compose 默认 `true`）。审批规则默认关闭，仅在 `MAAS_PIPELINE_APPROVAL_ENABLED=true` 时启用自动规则。

## 页面入口

左侧导航「模型研发 → 训推流水线」，首页路径 `/pipeline` 提供路径卡片、最近运行、新建与自动触发入口。完整页面如下：

| 页面 | 路径 | 用途 |
|---|---|---|
| 训推流水线首页 | `/pipeline` | 选择路径、查看最近运行、进入新建/触发器 |
| 新建流水线 | `/pipeline/new` | 选择目标、资源、流水线定义并创建预检与启动 |
| 运行记录 | `/pipeline/runs` | 按名称/状态/路径/日期/创建人筛选、列设置、分页 |
| 运行详情 | `/pipeline/runs/:runId` | 审批、启动、取消、重试、阶段、资源、日志 |
| 统一预检 | `/pipeline/preflight` | 手动输入 ID 做统一预检，查看血缘、基线、运行记录 |
| 自动触发 | `/pipeline/triggers` | 创建/删除 Cron、Webhook 触发器并查看 Webhook 地址 |
| 成本中心与预算 | `/pipeline/cost-centers` | 部门/项目树、月度预算、审批规则 |

## 操作步骤

### 1. 执行统一预检（可选但推荐）

1. 打开 `/pipeline/preflight`。
2. 输入 `baseModelId`、`datasetId`、`artifactId`（可选）、`nodeId`（可选），选择推理引擎 `vllm`、`ollama` 或 `llama-cpp`，点击「开始预检」。
3. 页面调用 `POST /api/v1/pipeline/preflight`，展示 `PASS`/`WARN`/`BLOCK` 结论与逐项检查说明。
4. 页面还可查看全链路血缘（基座 → 数据集 → 训练 → 制品 → 推理 → 评测）、关联评测任务、最近运行、归档记录与最近成功运行基线（TTFT p95、吞吐、平均成本）。
5. 结论含义：`BLOCK` 必须先修复；`WARN` 仅提示风险，不阻断；`PASS` 可继续。

### 2. 新建并启动流水线

1. 打开 `/pipeline/new`（或从首页路径卡片进入，URL 通过 `path` 预选路径）。页面会自动在本地保存草稿（`maas.pipeline.newDraft`），离开前会提示确认。
2. **选择目标（路径类型）**：从前述 5 种路径中选择一种；页面按路径自动决定需要哪些资源。
3. **选择资源**：支持按名称或 ID 搜索；选择基座模型、数据集、模型制品、评测金标集。可选填写成本归属部门/项目（成本中心编码或 ID）、队列优先级（`0–100`，默认 `0`），并勾选是否「启动前需要管理员审批」。
4. **流水线定义**：
   - 选择训练模板 `LoRA`、`QLoRA`、`全参`、`DPO`（写入 `templateKey` 与训练配置）；
   - 可将当前配置保存为模板：填写名称并选择可见性 `PRIVATE`（私有）、`TENANT`（租户共享）、`GLOBAL`（平台共享，仅平台管理员可管理）；
   - 可套用已有模板、更新选中模板或删除模板；
   - 触发器引用的是这里保存的完整流水线定义，而不是临时表单。
5. 观察右侧「本次运行」摘要与自动预览预检（`POST /api/v1/pipeline/preflight`，不创建运行）。
6. 点击「创建并预检」：创建草稿运行并执行运行绑定预检（`POST /api/v1/pipeline/runs/{runId}/preflight`）。预检会返回快照 `snapshotId`、计划节点、计划镜像与检查项。
7. 若预检存在 `BLOCK`，启动按钮不可用；若运行处于 `PENDING` 审批状态，会提示审批通过后才能启动。点击「开始运行」调用 `/start`，成功后跳转运行详情。

### 3. 处理预检与审批

1. **运行绑定预检检查项**包括：
   - 基座模型存在且 `available`，许可证商用/缺失给出 `WARN`；
   - 数据集存在且 `available`，`scanStatus=blocked` 为 `BLOCK`，扫描未知为 `WARN`；
   - 制品状态为 `registered`/`available`，且其 `baseModelId` 与所选基座一致；
   - 训练运行时、推理运行时是否有在线节点；
   - 训练兼容性：当前镜像不支持 Qwen3（需改用 Qwen2.5 或升级 transformers ≥ 4.51）、LoRA/QLoRA/SFT 需要 `taskType=sft`、非文本模态、镜像与节点架构不匹配（Jetson/arm64/AMD 提示或阻断）；
   - 引擎能力：所选引擎必须启用；LoRA `adapter` 制品仅支持 `vLLM`；
   - 计划节点在线且磁盘不足 5GiB 为 `WARN`；无法选择节点或解析训练镜像为 `BLOCK`；
   - 评测路径未选择金标集为 `BLOCK`。
2. 启动接口会校验预检快照未变化；若重新预检，需使用新的 `preflightSnapshotId` 启动。
3. 若勾选需要审批或命中审批规则，运行 `approvalStatus` 为 `PENDING`。有权限用户在运行详情点击「审批通过」或「驳回」，可填写备注；同一审批层级同一审批人不能重复审批；多层级规则需逐层满足人数要求。驳回后运行不可启动。

### 4. 监控运行、阶段与资源

1. 在 `/pipeline/runs` 按关键词、状态（`QUEUED`/`RUNNING`/`SUCCEEDED`/`FAILED`/`CANCELLED`）、路径类型、创建日期、创建人筛选；支持列设置与分页。
2. 打开 `/pipeline/runs/:runId`：
   - 顶部显示运行状态、当前阶段、当前节点、审批状态/层级、创建/开始/结束时间；
   - 阶段条按顺序展示每个阶段的 `stageName`、状态、耗时、是否复用（`reused`）、尝试次数 `attempt` 与执行节点；
   - 评测摘要卡片展示关联评测任务与结果；
   - 「实时资源」展示本次运行 GPU 归属、实际显存占用和设备列表（无归属时说明可能已释放或尚未调度）；
   - 「日志」默认通过 SSE（`GET /api/v1/pipeline/runs/{runId}/logs/stream`）实时追加，可检索日志（`/logs/search`，暂停实时流）并返回实时流，或「恢复归档」（`/logs/restore`）恢复已归档日志。
3. 页面操作按钮随状态显示：
   - `PENDING` 审批：审批通过 / 驳回；
   - 已预检且未审批阻塞：启动；
   - 非终态：取消（运行中为请求取消，由取消调度器处理）；
   - `FAILED`：重试（显示剩余次数）；
   - 可按权限使用「重新运行」复制配置创建新运行并自动预检。

### 5. 取消、重试与重新运行

1. **取消**：对非终态运行点击取消。尚未运行/排队的阶段会被置为 `CANCELLED`，运行进入 `CANCELLED`；运行中运行提交取消请求，后续由执行器取消并结束。
2. **重试**：仅 `FAILED` 运行可重试，从第一个失败阶段开始重置该阶段及之后序号大于等于它的失败阶段，原成功阶段不重复执行；每次重试增加 `retryCount`，默认上限 `maxRetry=3`，次数用尽界面提示「重试次数已用完，请使用重新运行」。
3. **重新运行**：调用 `POST /api/v1/pipeline/runs/{runId}/rerun`，以原运行配置复制创建新运行并自动预检；不受原运行重试次数限制，新运行名称追加 `-rerun`，不影响原记录。

### 6. 配置流水线模板与自动触发

1. 在 `/pipeline/new` 保存的流水线定义会出现在「自动触发」页的可选列表中。只有资源完整（按路径所需字段齐全）的定义可用于创建触发器；未就绪定义会列出缺少的字段并提供「去补全」链接。
2. 进入 `/pipeline/triggers`：
   - 选择完整流水线定义，填写触发器名称；
   - 类型选择 `WEBHOOK` 或 `CRON`；
   - `CRON` 使用 Spring 6 段表达式：`秒 分 时 日 月 周`，例如 `0 0 2 * * *`；
   - 创建后列表显示类型、下次/最近触发时间与完整 Webhook 地址（`POST /api/v1/pipeline/triggers/webhook/{token}`，无需登录令牌）。
3. 触发器只保存流水线引用与创建时配置快照。触发时系统创建运行、执行运行绑定预检，预检不是 `BLOCK` 时自动启动；若运行因审批处于 `PENDING`，启动会被拒绝并返回错误。删除触发器后不再调度/接受该令牌。

### 7. 配置成本中心、预算与审批规则

1. 打开 `/pipeline/cost-centers`。
2. 在成本中心区域创建部门（`DEPARTMENT`）或项目（`PROJECT`）：填写类型、编码（如 `dept-ml` / `project-alpha`）、名称、父级（项目可挂部门下）。项目成本中心 ID 可在新建流水线时填写到成本归属项目。
3. 选择预算月份，查看各中心「实际/预算/剩余」，为每个成本中心填写月度预算（元）并保存。
4. 当 `MAAS_PIPELINE_APPROVAL_ENABLED=true` 时，页面显示自动审批规则区域：可创建规则，填写名称、适用路径（可全部）、最低预估成本 `minEstimatedCny`、审批人数 `requiredApprovals`、层级 JSON（默认 `[{"role":"TENANT_ADMIN","count":1}]`）并启用；规则按路径和预估成本匹配创建时的运行，符合条件即置为待审批。页面可查看规则列表并删除。
5. 成本与估算是可选的：运行创建时基于最近成功运行历史生成预估成本与时长；运行结束后可生成计费成本。单价默认由部署环境变量配置为 0（`MAAS_PIPELINE_GPU_HOURLY_CNY`、`MAAS_PIPELINE_TOKEN_PER_1K_CNY`、`MAAS_PIPELINE_STORAGE_GB_MONTH_CNY` 等），未配置时不影响状态链路。

## 字段与参数说明

### 路径类型与阶段

| `pathType` | 页面名称 | 阶段顺序 | 所需核心资源 |
|---|---|---|---|
| `TRAIN_DEPLOY` | 训练并部署 | `BASE_MODEL` → `DATASET` → `TRAINING` → `ARTIFACT` → `INFERENCE` | 基座模型、数据集 |
| `TRAIN_ONLY` | 只训练，产出制品 | `BASE_MODEL` → `DATASET` → `TRAINING` → `ARTIFACT` | 基座模型、数据集 |
| `DEPLOY_ARTIFACT` | 部署已有制品 | `ARTIFACT` → `INFERENCE` | 模型制品 |
| `DEPLOY_BASE` | 直接部署基座 | `BASE_MODEL` → `INFERENCE` | 基座模型 |
| `EVAL_ARTIFACT` | 评测制品 | `ARTIFACT` → `INFERENCE` → `EVALUATION` | 模型制品、评测金标集 |

### 运行与阶段状态

| 对象 | 状态值 | 说明 |
|---|---|---|
| 运行 `status` | `DRAFT`、`PREFLIGHTED`、`QUEUED`、`RUNNING`、`SUCCEEDED`、`FAILED`、`CANCELLED` | 终态为后三者；创建先为 `DRAFT`，预检后进入已预检，启动入队 |
| 阶段 `status` | `PENDING`、`RUNNING`、`SUCCEEDED`、`FAILED`、`SKIPPED`、`CANCELLED` | 阶段复用时不重复执行并标记 `reused` |
| 预检 `status` | `PASS`、`WARN`、`BLOCK` | `BLOCK` 禁止启动；`WARN` 仅提示，不要求额外确认 |
| 审批 `approvalStatus` | `NOT_REQUIRED`、`PENDING`、`APPROVED`、`REJECTED` | `PENDING`/`REJECTED` 禁止启动 |

### 新建/运行字段

| 字段 | 说明 | 必填 | 默认值 |
|---|---|---|---|
| `pathType` | 路径类型 | 是 | 无（界面默认 `TRAIN_DEPLOY`） |
| `name` | 运行名称 | 否 | 不填时自动生成 `pipeline-<pathType>-...` |
| `templateKey` | 训练模板键 | 否 | 界面默认 `lora`，可选 `qlora`/`full`/`dpo` |
| `baseModelId` / `datasetId` / `artifactId` / `evalSetId` | 运行引用资源 | 按路径必填 | 无 |
| `priority` | 队列优先级 | 否 | `0`，限制在 `0–100` |
| `departmentId` / `projectId` | 成本归属部门/项目 | 否 | 空 |
| `requiresApproval` | 是否启动前需要审批 | 否 | `false` |
| `engine` | 推理引擎 | 否 | 界面默认 `vllm`，预检页可选 `ollama`/`llama-cpp` |
| `training` | 训练配置（方法、超参、镜像覆盖、节点等） | 否 | 由界面根据模板生成基础配置 |
| `deploy` | 部署配置 | 否 | 界面默认 `{ "gpuCount": 1 }` |
| `evaluation` | 评测配置 | 否 | 空 |

运行响应还包含：`runId`、`preflightStatus`、`preflightSnapshotId`、`currentStage`、`approvalLevel`/`approvalTotalLevels`、`retryCount`/`maxRetry`、`canRetry`/`retryRemaining`、`canRerun`、`errorCode`/`errorMessage`、`stages`、`resources`、`costEstimateJson`/`costActualJson`。

### 模板、触发器与成本字段

| 字段/对象 | 说明 |
|---|---|
| 模板 `visibility` | `PRIVATE` 仅创建人；`TENANT` 同租户；`GLOBAL` 所有租户只读可见（平台管理员管理） |
| 模板 `version` | 模板更新自动递增版本；平台可回滚/版本管理 |
| 触发器 `triggerType` | `CRON` 或 `WEBHOOK`；`webhookToken` 为不可猜测令牌 |
| 触发器 `pipelineId` | 关联保存的完整流水线定义 |
| 触发器 `nextRunAt` / `lastRunAt` | 下次/最近触发时间 |
| 成本中心 `type` | `DEPARTMENT` 或 `PROJECT`；`code`、`name`、`parentId` |
| 预算 `periodMonth` / `amountCny` | 月度预算（`yyyy-MM`，单位元） |
| 审批规则 | `name`、`pathType`、`minEstimatedCny`、`requiredApprovals`、`levelsJson`、`enabled` |

### 关键环境变量

| 变量 | 默认值 | 说明 |
|---|---|---|
| `MAAS_PIPELINE_EXECUTOR_ENABLED` | `true` | 是否启用流水线执行器 |
| `MAAS_PIPELINE_EXECUTOR_MAX_CONCURRENT` | `1` | 单副本并发运行数 |
| `MAAS_PIPELINE_APPROVAL_ENABLED` | `false` | 是否启用自动审批规则 |
| `MAAS_PIPELINE_LEASE_SECONDS` / `MAAS_PIPELINE_HEARTBEAT_SECONDS` | `60` / `20` | 执行器数据库租约与心跳 |
| `MAAS_PIPELINE_POLL_INTERVAL_MS` | `5000` | 执行器轮询间隔 |
| `MAAS_PIPELINE_GPU_HOURLY_CNY` 等成本单价 | `0` | 成本计费单价 |

## 结果验证

1. 运行详情显示 `status=SUCCEEDED`，阶段条所有阶段为 `SUCCEEDED` 或预期的复用/跳过状态。
2. 按路径验证资源回填：训练结束产生并注册制品；部署路径产生推理端点；评测路径产生评测任务并在评测摘要中可见。可点击详情中的资源链接跳转对应页面。
3. 在运行详情「实时资源」看到对应 GPU 台账/实际占用（若已释放或尚未调度会明确提示）；日志可实时追加、搜索，归档后可恢复。
4. 失败路径：阶段显示 `FAILED` 与 `errorCode`/`errorMessage`；点击重试后 `retryCount` 增加、失败阶段重新执行；次数用尽可使用「重新运行」生成新 `runId`。
5. 触发器触发后可在运行列表看到新运行；成本中心/预算页显示对应月份实际与预算；启用审批时运行详情显示审批状态与层级。

## 常见问题

- **预检被 `BLOCK` 拦截**：根据检查项修复资源；常见包括基座/制品/数据集不存在或不可用、制品与基座不匹配、无在线训练/推理运行时、引擎未启用、LoRA 制品选择了非 vLLM 引擎、LoRA/QLoRA 使用非 SFT 数据集、Qwen3 基座与当前训练镜像不兼容、无可用训练节点/无法解析镜像。
- **运行一直停在 `QUEUED`**：确认 `MAAS_PIPELINE_EXECUTOR_ENABLED=true`、执行器副本存活、数据库租约字段正常（`lease_until`/`available_at`），并检查运行所需运行时是否仍在线。
- **审批卡住或无法启动**：`approvalStatus=PENDING` 时必须有权限用户审批通过；被驳回为 `REJECTED` 需重新创建/重新运行。自动审批规则仅在 `MAAS_PIPELINE_APPROVAL_ENABLED=true` 时匹配生效。
- **重试按钮禁用**：仅 `FAILED` 可重试，默认最多 3 次；次数用尽请「重新运行」，或先排查镜像/模型兼容等非瞬态问题（重复重试通常无效）。
- **预检提示 WARN 是否需要额外确认**：当前 `WARN` 仅提示风险，不要求额外确认；`BLOCK` 才禁止启动。
- **找不到历史日志**：热日志超过保留天数会归档；在运行详情点击「恢复归档」，或调用 `POST /api/v1/pipeline/runs/{runId}/logs/restore`。也可通过 `/logs/search` 检索。
- **触发器创建按钮禁用/提示缺少字段**：触发器只能引用资源完整的流水线定义；在 `/pipeline/new` 或点击「去补全」补齐资源并保存模板后再创建。
- **自定义成本为 0**：默认部署单价为 0，需要按部署环境配置 `MAAS_PIPELINE_GPU_HOURLY_CNY` 等单价后才会产生计费成本。

## 相关文档

- [AI 流水线统一预检](../ref/pipeline-preflight.md)
- AI 流水线最小闭环 Runbook
- [流水线运维 Runbook](../ref/pipeline-operations-runbook.md)
- 训推流水线架构决策（ADR-0027）
- P0-A 流水线平台底座
- P0-D 流水线生产化收口
- P2 流水线审批
- [模型训练](./05-training.md)
- [推理与 OpenAI 接入](./07-inference-and-openai.md)
- [平台故障排查](../ref/troubleshooting.md)
