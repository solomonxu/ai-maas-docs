# 模型压缩

[简体中文](./09-model-compression.md) | [English](./09-model-compression.en.md)

> 适用角色：算法工程师、模型工程师、租户操作员（存储治理需租户管理员/平台管理员）
> 前置条件：已注册可用的源基座模型或模型制品；量化/剪枝已准备 `purpose=calibration` 的可用校准集；至少有一个在线的兼容压缩运行时
> 验证版本：基于当前仓库代码与接口核对（2026-12）

## 概述

模型压缩把已有基座模型或模型制品转换为更小、更适合部署的压缩制品，入口覆盖压缩任务、压缩方案、方案模板和压缩质量中心。压缩成功后生成来源为 `compression` 的 `quantized` 制品，可在「模型制品」查看、评测，或在「推理服务」中部署。

当前控制台实际开放的压缩方法为：

| 方法 | 界面名称 | 目标精度/形态 | 是否需要校准集 | 说明 |
|---|---|---|---|---|
| `gptq` | GPTQ | W4A16 / INT4 | 是 | 推荐量化方法，使用校准集估计量化误差 |
| `awq` | AWQ | W4A16 / INT4 | 是 | 使用校准集估计激活分布并保护关键通道 |
| `gguf` | GGUF | Q4_K_M | 否 | 生成 llama.cpp / Ollama 使用的 GGUF 文件 |
| `prune` | 剪枝 | SparseGPT 2:4 | 是 | 实验性能力，质量尚未达到生产承诺 |

> 后端 `CompressMethod` 枚举保留了 `distill`（蒸馏），但当前控制台创建入口、方案向导、画布步骤和真实压缩 worker 均未提供可用蒸馏链路；真实蒸馏尚未实现，请勿在正式任务中使用 `distill`。本指南以实际可用的 `gptq`、`awq`、`gguf`、`prune` 为准。

“压缩任务”适合单步快速执行；“压缩方案”适合先在模板/向导/画布中编排 `TRANSFORM`、`EVALUATE`、`GATE`、`REGISTER` 串联流程，再执行、重试和对比。


![模型压缩方案](../images/user-guide/zh/compression-plans.png)

*图 1：模型压缩方案*

## 适用角色与前置条件

- **算法/模型工程师**：创建压缩任务或方案、提交预检、运行、查看步骤日志与产物。
- **租户管理员/平台管理员**：管理方案模板审核与发布、导入质量报告快照、执行存储治理清理。
- **前置条件**：
  1. 源制品/基座模型状态可用；创建对话框会过滤 LoRA adapter 与 GGUF 制品，优先选择完整 HF safetensors 制品或可用基座模型。
  2. 使用 `gptq`、`awq`、`prune` 时必须选择已就绪的校准数据集；数据集用途应为 `calibration`，且扫描处置不能为 `block`/`quarantine`。
  3. 对应压缩后端有在线 worker：普通 worker 支持 `gptq`/`awq`/`prune`，GGUF 需要启用 `model-compressor-gguf`。无兼容 worker 时预检会给出警告，任务可能保持 `pending`，直到节点上线并被重派。
  4. 方案若包含 `EVALUATE`，需配置已有评测任务 `evalTaskId`，或提供评测金标集 + 运行中的推理实例；`REGISTER` 若提升到 `PROD`，还需已通过制品发布门禁。

## 页面入口

左侧导航「模型研发 → 模型压缩」，页面顶部提供四个页签：

| 页签 | 路径 | 用途 |
|---|---|---|
| 压缩任务 | `/compress` | 创建快速压缩任务、筛选任务、查看详情、取消任务、对比方案 |
| 压缩方案 | `/compress/plans` | 管理草稿/已执行方案、归档、批量删除草稿、进入方案向导 |
| 方案模板 | `/compress/templates` | 查看内置/租户模板、提交审核、审核、归档、实例化、版本对比与回滚 |
| 质量中心 | `/compress/quality` | 查看导入的 G0 阻断项、金标评估、证据与 Judge 校准快照 |

其他相关路径：

- 方案向导：`/compress/plans/new`
- 自由画布：`/compress/plans/canvas`；编辑已有方案：`/compress/plans/:id/edit`
- 方案详情：`/compress/plans/:id`；任务详情：`/compress/:id`
- 存储治理：`/settings/storage`（管理员可见）

## 操作步骤

### 1. 准备压缩校准集（按需）

1. 在「数据集 → 注册数据集」或「快速导入」中注册数据，数据用途选择「校准」（`purpose=calibration`）。
2. 推荐使用 UTF-8 JSONL，每行至少包含非空的 `text` 字段；也支持 `.json`、`.parquet`、`.csv`，压缩器支持 `.gz` 自动解压。
3. 推荐正式校准规模为 512 条，单行 128–512 tokens；校准集不得与金标/评测集重叠，不得包含密钥、手机号、身份证或客户数据。
4. 等待数据集状态变为可用（`available`/UI 显示 ready），并确认行数与文件可访问。完整可复现流程见 压缩校准集准备。

### 2. 创建并运行快速压缩任务

1. 打开 `/compress`，点击「创建压缩任务」。
2. 填写**任务名称**：3–64 位字母、数字、`_` 或 `-`，例如 `qwen2-gptq-calib512`。
3. 在「选择源」中选择源制品或基座模型（二选一）；界面会过滤 `adapter` 和 `gguf` 制品。
4. 选择压缩方法：`GPTQ`、`AWQ`、`GGUF` 或「剪枝」。
5. 选择 `gptq`/`awq`/`prune` 时，必须选择「校准数据集」；`gguf` 不需要校准集。
6. 按需展开「高级参数」：
   - 校准样本数：默认 `512`，范围 `1–4096`；
   - 最大序列长度：默认 `512`，范围 `128–4096`；
   - 剪枝稀疏率：默认 `0.5`，范围 `0–1`。
7. 观察表单底部预检摘要；预检通过后点击「创建并运行」。系统先用幂等键创建压缩方案，再立即启动运行并跳转到方案详情页。
8. 如需在已有自定义方案上继续编排，可点击「转为方案（向导）」保留当前源、方法与参数进入向导；也可从任务列表的「复制方案」基于已有方案创建新的方案草稿（只复制定义，不复制运行状态、产物或结果）。

### 3. 在压缩方案向导中创建多步骤方案

1. 进入 `/compress/plans/new`，按顶部步骤「源与模板 → 参数 → 确认」填写。
2. 选择内置模板：
   - `GPTQ 单步`、`AWQ 单步`、`GGUF 转换`；
   - `剪枝 + AWQ`；
   - `剪枝 → AWQ / GGUF 分支`（同一剪枝产物分出两条边）；
   - `剪枝 + AWQ + 评测门禁`（`EVALUATE → GATE → REGISTER`）。
3. 选择源（制品或基座模型）；除纯 GGUF 模板外需选择校准集。
4. 填写参数：方案名称、校准样本数、最大序列长度、步骤最大尝试次数（`maxAttempts`，1–5）。评测模板还需填写已有 `evalTaskId`，或选择评测金标集 + 运行中推理实例，并配置 Gate 最低 `score`（默认 `0.8`）与评测超时秒数（默认 `1800`）。
5. 可选择「创建草稿」或「创建并运行」；需要更复杂拓扑时点击「转为高级 DAG」进入自由画布。

### 4. 使用自由画布编排 DAG

1. 打开 `/compress/plans/canvas`，选择方案模板（空白画布或已发布模板）、填写方案名与源/校准集。
2. 通过按钮添加步骤：`TRANSFORM`、`EVALUATE`、`GATE`、`REGISTER`；拖动节点、拖拽连线或使用「连线」按钮建立依赖。
3. 在右侧检查器配置节点：
   - `TRANSFORM`：`subtype` 支持 `gptq`/`awq`/`gguf`/`prune`，多前驱时需指定 `sourceStepKey`；
   - `EVALUATE`：填写 `evalTaskId` 或「金标集 + 推理实例 + 打分方法/阈值」，以及 `evalTimeoutSeconds`、`maxAttempts`；
   - `GATE`：可绑定质量报告、多指标阈值 JSON、`requireGatePassed` 与必需门禁项 `gate_items`；
   - `REGISTER`：配置发布阶段（默认 `STAGING`，`PROD` 受发布门禁约束）及 Model Card 字段。
4. 连线条件支持 `always`（总是）、`on_success`（成功）、`on_failure`（失败）；失败分支在上游失败或取消后执行。
5. 点击「校验」先做本地校验与 `/api/v1/compression-plans/preflight` 预检；再点击「保存」「保存并运行」或「校验并运行」。
6. 画布会持久化布局；支持撤销/重做、缩放、自动布局、复制节点、离开保护；保存时若遇并发修改返回 409，可按提示重新加载最新方案。

### 5. 运行、监控与查看步骤日志

1. 方案详情 `/compress/plans/:id` 显示步骤列表、最近一次运行、每一步的状态、进度、关联 Job、产物、指标和错误。
2. 方案状态包括 `draft`、`validated`、`running`、`succeeded`、`failed`、`cancelled`；步骤执行状态包括 `pending`、`queued`、`running`、`succeeded`、`failed`、`skipped`、`cancelled`。
3. 运行中页面每 3 秒轮询；点击步骤的「日志」可先拉取日志快照，再通过 SSE 实时追加，支持查看步骤实时日志。
4. 操作区按方案状态提供操作：`draft`/`failed` 可「校验」；`draft`/`validated`/`failed`/`cancelled` 可「运行」；非 `draft` 且未运行可「复制为新草稿」；`succeeded` 可「另存为模板」；仅 `draft` 可「编辑」「删除」；运行中可「取消方案」。
5. 快速任务详情 `/compress/:id` 可在「概览 / 执行计划」页签之间切换，查看方法、目标量化、源、校准集、进度（0–100）、高级参数（`configJson`）、错误信息及成功后的产物链接；过渡态每 3 秒轮询。后端任务接口不提供删除与独立日志接口。

### 6. 失败重试、取消与清理

1. **任务取消**：任务处于 `pending`/`queued`/`running` 时可取消；任务列表和详情页均支持单条取消，列表支持批量取消。已结束任务无法取消。
2. **步骤重试**：方案步骤 `failed` 或 `cancelled` 时，可在方案详情点击「重试」手动重试；步骤参数 `maxAttempts` 大于 1 时，执行器会对 `TRANSFORM`/`EVALUATE` 自动重试至上限。`EVALUATE` 超过 `evalTimeoutSeconds` 会失败。
3. **复制/新建方案**：任务或方案失败后，可「复制方案」或「复制为新草稿」修改配置后重新运行；不会复制原运行状态和产物。
4. **草稿删除与归档**：仅 `draft` 方案可删除（列表支持批量删除草稿）；归档只影响默认列表可见性，不等于删除任务、制品或存储对象。方案列表提供「默认视图 / 我的任务 / 失败任务 / 最近成功 / 已归档 / 全部」快速筛选。
5. **失败前缀与制品清理**：管理员进入「存储治理」`/settings/storage`，可查看存储概览、扫描 compress 前缀下的孤儿目录、生成清理候选 dry-run。可对 `failed_run_prefix`（仅 `failed`/`cancelled` 且无产物的任务）和 `dev_artifact`（DEV 且 `source_type=compression` 的制品）提交清理请求；请求先进入 7 天缓冲，期间可取消，到期后再次检查引用再物理删除。批量/条件清理会跳过阻断项并在中途失败时补偿；孤儿前缀当前仅统计，不开放物理删除。

### 7. 查看与导入质量报告

质量中心 `/compress/quality` 为只读快照视图，包含「总览 / 金标评估 / 证据与门禁」三个页签和 Judge 校准报告抽屉：

1. 选择门禁 profile（如 `D-029`），查看必选通过数、条件通过/阻断数、Judge 有效样本数。
2. 「总览」展示 G0 阻断项、Owner、状态、条件与风险提示，并可打开「Judge 校准报告」查看准确率、FAIL recall、false-pass、McNemar 所需样本量与阈值扫描。
3. 「金标评估」展示各制品金标指标（n、baseline、candidate、diff、95% CI、p01/p10、margin、结论），支持导出 CSV；历史未绑定数据资产的报告会标记 `legacyUnlinked`。
4. 「证据与门禁」展示检查项状态、Owner、证据摘要与导入时间，支持导出。
5. 质量报告由管理员导入快照：`POST /api/v1/compress-quality/import`（平台管理员或 `TENANT_ADMIN`）。可使用脚本：

```bash
MAAS_TOKEN=<jwt> python3 deploy/scripts/import-compress-quality.py \
  --api http://localhost:18080 --profile D-029
```

长期守护可用 `--internal --watch` 走内部导入令牌；脚本默认读取仓库内的 G0 tracker、公开金标与 Judge 汇总并幂等导入。任务详情在成功且存在产物时提供「质量与门禁」入口，携带 `artifactId` 跳转到质量中心。

### 8. 方案模板与方案对比

1. 方案成功（`succeeded`）后，在方案详情点击「另存为模板」填写模板名称与编码，保存为模板草稿；租户管理员可提交审核，平台管理员可通过或驳回（驳回回到 `draft`），审核通过后为 `published`。
2. 模板状态包括 `draft`、`reviewing`、`published`、`archived`；模板范围区分 `BUILTIN`（内置）与 `TENANT`（租户）。已发布模板可在模板页「实例化」为草稿方案；归档/草稿模板不可在界面实例化。
3. 「历史」展示版本列表，可选择左侧/右侧版本查看定义差异，租户管理员可将历史版本回滚为新的草稿版本。
4. 在压缩任务列表勾选 2–5 个带执行计划的压缩任务，点击「对比方案」；仅同源、同校准集、同量化/评测维度的计划可直接比较，结果展示耗时、门禁结果、产物与体积、指标，可导出 PDF 或 CSV。

## 字段与参数说明

### 压缩任务字段

| 字段 | 说明 | 必填 | 默认值/取值 |
|---|---|---|---|
| `name` | 任务/方案名称 | 是 | 3–64 位字母、数字、`_`、`-` |
| `sourceArtifactId` / `sourceModelId` | 源制品或源基座模型 | 至少一个 | 二选一 |
| `method` | 压缩方法 | 是 | `gptq`/`awq`/`gguf`/`prune` |
| `targetQuant` | 目标量化精度 | API/后端支持 | 量化固定 `int4`；GGUF 仅 `q4_k_m`；API 仍可传 `int4`/`int8`/`fp16`，但当前量化 recipe 固定 W4A16 |
| `calibrationDatasetId` | 校准数据集 | `gptq`/`awq`/`prune` 必填 | 状态需可用且用途为 `calibration` |
| `config.numCalibrationSamples` | 校准样本数 | 否 | 默认 `512`，范围 `1–4096` |
| `config.maxSeqLength` | 最大序列长度 | 否 | 默认 `512`，范围 `128–4096` |
| `config.sparsityRatio` | 稀疏率（`prune`） | 否 | 默认 `0.5`，范围 `0–1` |
| `config.maskStructure` | 剪枝掩码结构（`prune`） | 否 | 固定 `2:4` |
| `config.quantType` | GGUF 量化类型 | 否 | 固定 `q4_k_m` |
| `config.maxAttempts` | 步骤自动尝试次数 | 否 | `1–5`，默认 `1` |
| `failFast` | API 创建参数：无 worker/派发失败时是否立即失败 | 否 | 默认 `false` |

### 压缩任务状态与响应

| 状态 | 含义 | 可执行操作 |
|---|---|---|
| `pending` | 等待调度/没有兼容在线 worker | 取消 |
| `queued` | 已分配/排队到压缩 worker | 取消 |
| `running` | 压缩执行中，`progress` 为 0–100 整数 | 取消 |
| `succeeded` | 成功并注册压缩制品，返回 `outputArtifactId` | 查看制品、质量与门禁 |
| `failed` | 失败，`errorMessage` 说明原因 | 复制方案后重跑 |
| `cancelled` | 用户取消 | 复制方案后重跑 |

任务详情/列表响应主要字段：`id`、`name`、`sourceModelId`、`sourceArtifactId`、`method`、`targetQuant`、`calibrationDatasetId`、`configJson`、`outputArtifactId`、`planId`、`status`、`progress`、`errorMessage`、`createdAt`。响应不含 `finishedAt`/`resourceSpec`。

### 方案与步骤字段

| 字段/取值 | 说明 |
|---|---|
| `stepType` | `TRANSFORM`（压缩/转换）、`EVALUATE`（提交评测并等待结果）、`GATE`（质量门禁判定）、`REGISTER`（登记/晋级制品） |
| `subtype` | `TRANSFORM` 的具体方法：`gptq`/`awq`/`gguf`/`prune` |
| `params.maxAttempts` | 步骤自动重试上限 |
| `params.evalTaskId` / `evalSetId` + `inferenceInstanceId` | `EVALUATE` 的两种评测方式，前者优先 |
| `params.evalTimeoutSeconds` | `EVALUATE` 轮询超时，默认 `1800` 秒 |
| `params.qualityReportId` / `thresholds` / `gateItems` / `requireGatePassed` | `GATE` 可用的质量报告与阈值配置 |
| `params.stage` | `REGISTER` 发布阶段，默认 `STAGING`；`PROD` 需满足制品发布门禁 |
| `condition` | 连线条件：`always`、`on_success`、`on_failure` |
| 画布结构约束 | 必须且只能有一个入口步骤且为 `TRANSFORM`；`EVALUATE`/`GATE` 只能有一个前驱；`REGISTER` 至少一个前驱；多前驱 `TRANSFORM`/`REGISTER` 必须指定直接前驱 `sourceStepKey`；DAG 按拓扑串行执行，分支不并行 |

### 预检问题代码

| `code` | 级别 | 含义 |
|---|---|---|
| `DEFINITION` | error | 定义结构不合法（根节点、环、条件边、端口等） |
| `SOURCE_REQUIRED` | error | 未指定源制品或基模 |
| `SOURCE_UNAVAILABLE` | error | 源制品已删除/不可用，或基模已废弃 |
| `CALIBRATION_REQUIRED` | error | 含 AWQ/GPTQ/prune 步骤但未配置校准集 |
| `CALIBRATION_UNAVAILABLE` | error | 校准集不可用、用途不符或扫描处置为阻断/隔离 |
| `WORKER_UNAVAILABLE` | warning | 对应方法的在线压缩 worker 不可用，任务可能保持 `pending` |

## 结果验证

1. 压缩任务详情显示 `succeeded`、进度 `100`，并出现「产物」区域；点击「查看制品详情」进入 `/artifacts/{id}`，确认来源为 `compression`、类型为 `quantized`。
2. 在「模型制品」列表能看到新制品，并可按需用于评测或推理部署。
3. 方案详情中所有步骤为 `succeeded`（或按 `on_failure` 分支产生预期终态）；`REGISTER` 步骤的 `outputs.stage` 为期望的 `STAGING`/`PROD`，`GATE` 步骤未因门禁失败。
4. 步骤日志可正常查看；失败步骤显示明确错误信息，重试后产生新的 `attempt` 并继续执行。
5. 在质量中心对应 profile 下能看到已导入的 G0/金标/证据/Judge 快照，并通过「刷新」确认数据导入时间更新。

## 常见问题

- **创建时报「需要校准数据集」或预检 `CALIBRATION_REQUIRED`**：`gptq`/`awq`/`prune` 必须选择状态可用且 `purpose=calibration` 的数据集；`gguf` 不需要校准集。
- **预检提示 `WORKER_UNAVAILABLE` 或任务一直 `pending`**：当前没有兼容的在线压缩 worker。确认节点在线且上报的 `backends` 包含对应方法；GGUF 需要启用 `model-compressor-gguf`。
- **选择 `int8`/`fp16` 但结果仍是 W4A16**：当前 GPTQ/AWQ 真实 recipe 固定 W4A16，创建对话框也按方法展示固定量化形态；位宽扩展需改 recipe。
- **任务失败后找不到「重试」**：压缩任务接口本身没有重试；请打开关联方案详情对失败步骤重试，或复制方案后重新运行。方案步骤因状态不可重试时，可复制为新草稿。
- **任务详情没有删除按钮/日志页签**：符合当前设计；任务只支持取消，步骤日志在方案详情中查看。数据清理需由管理员在存储治理提交清理并经过 7 天缓冲。
- **方案无法编辑或删除**：仅 `draft` 方案可编辑、删除；已执行方案可复制为新草稿或归档。画布保存遇到并发修改会提示重新加载（409）。
- **画布校验提示存在环/端口不兼容/入口步骤非 TRANSFORM**：按校验列表修正；`TRANSFORM` 输出 `checkpoint`，`EVALUATE` 输出 `eval_report`，`GATE` 输出 `gate_report`/`artifact_ref`，端口类型不兼容的连线会被拒绝。
- **质量中心为空或看不到最新报告**：质量中心只读展示管理员导入的快照；检查 profile 是否正确、导入脚本是否成功以及是否使用 `/api/v1/compress-quality/import`。
- **存储治理提交清理后制品仍可见/未立即删除**：清理请求进入 7 天缓冲，期间可取消；到期时还会重新检查引用，有引用则恢复或标记阻断。

## 相关文档

- 压缩产物协议与不变量
- 压缩 API 错误码与幂等
- 压缩校准集准备与使用
- [模型制品](./06-model-artifacts.md)
- [模型评测](./08-evaluation.md)
- 模型压缩 Phase 0 执行计划
- 压缩 1b 收尾记录
- 存储治理规划（P1/P2/P3 记录）
- [平台故障排查](../ref/troubleshooting.md)
