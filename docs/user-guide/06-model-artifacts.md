# 模型制品

[简体中文](./06-model-artifacts.md) | [English](./06-model-artifacts.en.md)

> 适用角色：算法工程师、模型发布/治理人员；公开卡审批与驳回需要租户管理员（`TENANT_ADMIN`）
> 前置条件：已有训练、压缩或导入产生的制品；评测与 Model Card 已按治理要求补齐（晋级 `PROD` 前必须满足发布门禁）
> 验证版本：OpenMaas 当前主线版本（以控制台实际显示为准）

## 概述

模型制品（Artifact）是训练、压缩和导入产生的模型产物，是推理端点与模型评测的输入。制品列表与详情页提供：

- 制品检索、治理状态与阶段筛选；
- 阶段晋级 `DEV → STAGING → PROD`（只前进；晋级 `PROD` 前执行发布门禁）；
- 内部 Model Card 的填写、校验、模板、高级 JSON 与实时预览；
- 评测摘要回写与发布门禁展示；
- 公开发布治理：公开卡草稿、公开预检、敏感信息检查、提交/审批/驳回、导出 Hugging Face / ModelScope 公开包、快速发布通道、版本历史/diff/回滚；
- 操作记录（审计）、产物文件预览/下载/校验、血缘关系与下游动作入口。


![模型制品列表](../images/user-guide/zh/artifacts.png)

*图 1：模型制品列表*

## 页面入口

- 侧边栏「模型制品」：`/artifacts`；
- 制品详情：`/artifacts/{id}`（从制品列表名称、训练任务产物、评测/压缩结果等处进入）；
- 制品详情页动作入口：「部署为服务」进入 `/pipeline/new?path=DEPLOY_ARTIFACT&artifactId={id}`；「用于压缩」进入 `/compress?sourceArtifactId={id}`（仅 `available`、非 `adapter` 且非 `gguf` 制品显示）。

## 操作步骤

### 1. 浏览与筛选制品

1. 进入 `/artifacts`，按名称关键字搜索，或按以下条件过滤后点击「重置」清除：
   - 制品类型：`LoRA 适配器`（`adapter`）、`融合模型`（`fused`）、`量化模型`（`quantized`）、`合并模型`（`merged`）、`基座模型副本`（`base_copy`）；接口同时支持 `pruned` 类型；
   - 阶段：`DEV`、`STAGING`、`PROD`；
   - 状态：`registered`、`available`、`deprecated`、`deleted`；
   - 治理缺失：`缺评测`、`缺模型卡`、`任意缺失`。
2. 列表展示名称、类型、阶段、状态、来源（`training`/`compression`/`import`）、大小、基座模型、评测（已有/缺失）、模型卡（完整/待补）、门禁（可晋级/待补）与创建时间。
3. 行操作提供「详情」与「晋级 STAGING」/「晋级 PROD」；`PROD` 阶段不再显示晋级按钮。列表支持自动刷新、分页与排序。

### 2. 查看制品详情

详情页顶部提供阶段与状态标签，以及：

- **治理面板**：显示是否已满足治理门禁、当前阶段、评测与模型卡检查结果、阻断项（`releaseBlockers`）；未完成评测时提供「快速评测」，缺模型卡时提供「补全模型卡」。
- **制品信息**：类型、来源、基座模型、登记大小、格式、运行模式（如 GPU/CPU/Dry-run）、精度、创建时间与描述。
- **评测摘要**：解析展示 `evalSummaryJson` 中的分数字段、`gatePassed` 等键值；无数据显示「暂无评测数据」。
- **Model Card**：见下节。
- **发布门禁**：展示评测分数与通过状态（或缺失）以及 Model Card 是否完整，并列出阻断原因。
- **公开发布**：提示公开卡是内部卡的去敏投影，仅 `PROD` 制品可导出公开包。
- **操作记录**：倒序展示审计动作（常见动作包括 `PROMOTE` 阶段晋级、`MODEL_CARD_UPDATE` 更新 Model Card、`EVAL_SUMMARY_UPDATE` 回写评测摘要）、阶段/状态变化、操作人与时间。
- **文件列表**：可点击「校验存储」重新拉取对象存储文件；文件可点击预览或「下载」。大产物（超过 500MB）在文件打包服务可用时支持「异步打包下载」；登记大小大于 0 但未发现文件时会给出缺失提示。
- **血缘关系**：展示父制品或来源训练任务，独立导入制品标注为「独立导入」；子制品与晋级历史当前仅作占位说明，实际变更记录以「操作记录」为准。

### 3. 阶段晋级（DEV → STAGING → PROD）

1. 在列表或详情点击「晋级 STAGING」/「晋级 PROD」，在确认框中确认。
2. 阶段只允许逐级前进，不能回退或跳过：`DEV → STAGING → PROD`。
3. 晋级 `PROD` 前，后端强制校验发布门禁，不满足时返回阻断原因并拒绝晋级：
   - 评测摘要（`evalSummaryJson`）必须存在、为合法 JSON、包含数值型 `score`，且 `gatePassed=true`；
   - Model Card 必须存在、为合法 JSON 对象、`schemaVersion=1`，且 `intendedUse`、`outOfScope`、`trainingData`、`limitations`、`license` 均非空，字段长度不超过 4000，说明类字段不能是「无/待定/测试」等占位内容。
4. 晋级 `PROD` 成功后制品状态会标记为 `available`，并写入一条 `PROMOTE` 审计记录。

### 4. 编写内部 Model Card

1. 在详情页「Model Card」区域点击「编辑」（`PROD` 制品只读，不显示编辑按钮；后端也会拒绝修改）。
2. 表单模式支持选择制品类型模板并「套用模板」（仅填充空白字段，不覆盖已填内容）；页面实时显示必填完成度与待填写/示例待替换字段。字段旁可查看填写说明与示例，点击示例可填入。
3. 必填字段为 `intendedUse`（预期用途）、`outOfScope`（不适用范围）、`trainingData`（训练数据）、`limitations`（限制与风险）、`license`（许可）；可选字段包括 `ethicalConsiderations`（伦理与合规说明）与 `contact`（联系人）。许可字段提供内部/公开/自定义等选择控件。
4. 校验规则：必填项不能为空；说明字段不能使用占位词或示例文本；单字段不超过 4000 字符。校验失败会定位到首个错误字段。
5. 可切换到「高级 JSON」直接编辑完整 JSON，再用「应用 JSON 并返回表单」校验并回填；保存前可查看右侧「实时预览」。
6. 点击「保存 Model Card」提交；存在未保存修改时切换路由或关闭页面会提示确认。保存成功写入审计 `MODEL_CARD_UPDATE`。

### 5. 公开发布与导出

在详情页点击顶部「公开发布」打开公开卡对话框。公开卡是内部卡的去敏投影，保存、预检、审批与导出均针对公开卡本身。

1. **确认发布通道**：对话框顶部展示「快速通道」或「标准发布通道」及原因/警告。快速通道要求制品来源为公开基座衍生的非训练型压缩链、使用公开校准集、租户策略启用快速发布且基座许可允许公开等；否则走标准通道。
2. **填写公开卡**：
   - 必填：公开模型名称（`publicName`）、公开版本（`publicVersion`，默认 `v1.0.0`，可按补丁/次版本/主版本升级）、公开许可证（`license`）、基座模型仓库 ID（`baseModel`）；建议填写 `baseModelLicense`（可一键与公开许可证相同）、语言（支持多选与自定义 BCP-47 代码，如 `pt-BR`）、`taskType`、`pipelineTag`、`intendedUse`、`outOfScope`、`trainingDataSummary`、`limitations`、`evaluationSummary`、公开联系人等；还可填写标签、伦理说明、引用方式、访问类型（`open`/`gated`）与是否允许商业使用。
   - 点击「从内部卡生成草稿」可按内部元数据生成公开草稿；快速通道下生成快速公开卡（草稿带出基座、许可、压缩参数与评测摘要），仍需按实际业务补全。
3. **保存与预检**：点击「保存公开卡」落盘；有未保存修改时需先保存再执行「公开预检」。预检结果按 `PASS`/`WARN`/`FAIL` 列出检查项，存在 `FAIL` 时阻止提交/导出；存在 `WARN` 时必须勾选「我已确认预检警告项」后才能提交或导出。
4. **标准流程**：
   - 状态为 `draft` 或 `rejected` 时可「提交审批」，进入 `pending_approval`；
   - 审批人（`TENANT_ADMIN`）可填写审批意见并「批准」或「驳回」；驳回后回到 `rejected`，修改后可再次提交；
   - 状态为 `approved`/`exported` 且制品处于 `PROD`、预检通过、警告已确认、无未保存修改时，可选择导出目标（`huggingface`/`modelscope`）并「导出公开包」；导出成功后状态变为 `exported`，对话框展示生成的 `README.md`，支持复制/下载，并记录发布快照；
   - `exported` 状态可点击「标记已发布」，状态变为 `published`。
5. **快速发布**：仅当发布通道判定为 `eligible` 时显示「快速发布」按钮。需先勾选「我确认未使用内部数据、未包含内部信息，并已确认基座许可允许衍生发布」，系统会按租户策略自动审批并导出；若租户策略要求人工审批，则提示并进入待审批流程。
6. **版本历史**：右侧列出公开卡版本、发布版本、状态与操作人，可「对比最近版本」查看字段 diff，也可回滚到历史版本（回滚后需重新审批）。

## 字段说明

| 字段 | 说明 | 必填 | 默认值 |
|---|---|---|---|
| `artifactType` | `adapter`/`fused`/`quantized`/`pruned`/`merged`/`base_copy` | 由来源生成 | 无 |
| `sourceType` | `training`/`compression`/`import` | 由来源生成 | 无 |
| `stage` | `DEV`/`STAGING`/`PROD`，只能逐级晋级 | 是 | `DEV` |
| `status` | `registered`/`available`/`deprecated`/`deleted` | 是 | `registered` |
| `releaseReady` | 是否已满足发布门禁（评测通过且 Model Card 完整） | 后端计算 | `false` |
| `evalSummaryJson` | 评测回写摘要，含 `score`、`gatePassed`、`evalSetId`、`metrics` | 晋级 PROD 必需 | 空 |
| `intendedUse` 等 Model Card 字段 | 预期用途、不适用范围、训练数据、限制与风险、许可 | 是 | 空 |
| `publicName` | 公开模型名称 | 是 | 空 |
| `publicVersion` | 公开版本（语义版本，用于版本历史与发布） | 否 | `v1.0.0` |
| `license` / `baseModel` | 公开许可证 / 基座模型仓库 ID | 是 | 空 |
| `publicationStatus` | `draft`/`pending_approval`/`approved`/`rejected`/`exported`/`published` | 系统维护 | `draft` |
| 导出目标 | `huggingface` 或 `modelscope`（来自平台模板列表） | 导出时必填 | `huggingface` |

## 结果验证

1. 晋级成功后制品列表与详情阶段标签更新，操作记录出现 `PROMOTE` 及 `from → to`。
2. 保存 Model Card 后治理面板的「模型卡」变为「完整」，发布门禁不再提示相关阻断项；操作记录出现 `MODEL_CARD_UPDATE`。
3. 完成一次评测且门禁通过后，评测摘要显示分数与 `gatePassed`，制品可晋级 `PROD`；操作记录出现 `EVAL_SUMMARY_UPDATE`。
4. 导出公开包成功后公开卡对话框显示 `exported` 状态与 `README.md` 内容，可复制/下载；可进一步标记为 `published`。
5. 详情页「文件列表」能列出并预览/下载产物文件；对象缺失时显示缺失提示。

## 常见问题

- **晋级 `PROD` 被拒绝**：查看治理面板与发布门禁中的阻断项。常见原因为评测摘要缺失或 `gatePassed=false`、Model Card 未填写、字段为空/占位内容/超过 4000 字符。
- **没有「编辑」Model Card 按钮**：制品已处于 `PROD`，Model Card 只读；需要修改时应在晋级前在 `DEV`/`STAGING` 完成。
- **公开预检未通过或提交按钮不可用**：先保存公开卡并重新预检；存在 `WARN` 时需勾选确认警告；存在 `FAIL` 时需修正后再提交。非 `PROD` 制品不能导出公开包。
- **看不到「快速发布」**：制品不满足快速通道条件，页面会列出标准通道原因（如非公开基座、非压缩来源、租户未启用快速发布等）；可走标准公开卡审批流程。
- **制品文件缺失**：登记大小大于 0 但对象存储无文件，可能是 dry-run/测试制品、上传未完成或对象已清理；点击「校验存储」重试并检查对象存储与压缩/训练任务产物。
- **无法用于推理或压缩**：检查制品类型与格式、基座模型是否匹配、状态是否为 `available`（部分动作要求非 `adapter`/非 `gguf`）。

## 相关文档

- [训练](./05-training.md) · [模型评测](./08-evaluation.md) · [推理与 OpenAI 接入](./07-inference-and-openai.md) · [模型压缩](./09-model-compression.md)
- Model Card 与发布门禁设计
- 公开 Model Card 与导出 MC-P1
- 公开发布快速通道 P0
- 模型服务客户端契约
- [平台故障排查](../ref/troubleshooting.md)
