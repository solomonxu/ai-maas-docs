# 术语表

[简体中文](./appendix-glossary.md) | [English](./appendix-glossary.en.md)

> 适用角色：所有平台使用者、算法工程师、租户/平台管理员
> 前置条件：无
> 验证版本：当前仓库实现与用户指南各章节；本表作为阅读辅助，具体行为以对应章节与源码为准

## 概述

本附录汇总 OpenMaas 用户指南中频繁出现的产品、模型资产、推理、流水线、压缩、资源治理与应用能力术语。术语按领域分类，便于从任务链路或页面功能快速定位。

术语统一遵循文档规范：Base Model / 基座模型、Dataset / 数据集、Artifact / 模型制品、Inference Endpoint / 推理端点、Inference Route / 推理路由、Tenant / 租户、Pipeline / 训推流水线、Runtime Worker / 运行时 Worker、Model Card / Model Card。代码、命令、环境变量、API 路径、状态值保持原样。

## 页面入口

本页无独立菜单入口，作为附录从用户指南目录或各章节底部进入。相关章节包括 [模型体验](./16-model-playground.md)、[推理与 OpenAI 接入](./07-inference-and-openai.md)、[模型压缩](./09-model-compression.md)、[训推流水线](./10-pipelines.md)。

## 操作步骤

1. 阅读某章节遇到缩写或状态值时，回到本页按领域分类表格查找。
2. 需要具体操作步骤时，点击术语表中的相关章节链接进入正文。
3. 需要排障或部署细节时，转到 [常见问题](./17-troubleshooting.md)、[平台故障排查](../ref/troubleshooting.md) 与 [部署常见问题](../ref/deployment-faq/README.md)。

## 字段说明

### 平台与账户

| 术语 | 英文/缩写 | 说明 |
|---|---|---|
| OpenMaas | — | 本仓库的私有化大模型微调、推理与治理平台；统一经网关访问 |
| 租户 | Tenant | 资源与数据隔离单位；接口携带 `X-Tenant-Id`，数据行含 `tenant_id`，由拦截器与 RLS 兜底；默认租户 `0` 也用于系统默认配置 |
| 平台管理员 / 租户管理员 | PLATFORM_ADMIN / TENANT_ADMIN | 管理面板角色；平台管理员可跨租户与指定租户 0 配置，租户管理员通常限本租户 |
| 角色与权限矩阵 | RBAC / Permission | 角色按「模块 × 操作」授权；开启权限拦截后校验 `@RequirePermission`，平台管理员始终放行；模块含 `training`、`inference`、`gpu`、`quota`、`dataset`、`assistant` 等 |
| 审计日志 | Audit Log | 记录管理操作与关键任务/体验事件；管理面板「审计日志」与「体验审计」可查 |
| 网关 | Gateway | 统一入口（默认 `http://localhost:18080`），负责 REST/WS 路由、JWT 鉴权、刷新会话与限流 |
| 统一响应体 | `Result<T>` | REST 统一返回 `{code, message, data, traceId?}`；`boxed Long` ID 序列化为字符串，分页 `page/size/total` 保持数字 |
| 可选应用面 | App Plane | 语音、元境对话等应用默认关闭，通过 compose profile/Helm 开关启用；关闭不影响核心，默认保留数据 |

### 模型资产、训练与制品

| 术语 | 英文/缩写 | 说明 |
|---|---|---|
| 基座模型 | Base Model | 未经平台微调的模型权重与元数据；从 HuggingFace/ModelScope 或本地注册/拉取；状态含已注册、可用、离线、已废弃 |
| 模型变体 | Variant | 基座模型下的可部署权重单位（如精度/文件组织不同）；推理与图像生成需要可调度的变体 |
| 拉取任务 | Pull Task | 将基座权重从来源下载到对象存储的任务；可指定拉取器与磁盘估算，支持暂停/续传/重试 |
| 数据集 | Dataset | 注册、上传或导入的训练/评测数据；含任务类型、格式、样本数与状态；训练要求数据集可用 |
| 数据集版本 | Dataset Version | 同一数据集的不同导入/上传版本，可预览、校验与用于训练/压缩校准 |
| 训练任务 | Training Job | 基于「可用基座 + 可用数据集」执行微调的任务；状态含 `pending`、`queued`、`running`、`paused`、`succeeded`、`failed`、`abandoned`、`cancelled` |
| 配方 | Recipe / Trainer | 定义训练方法、后端、精度与超参能力；创建任务时按配方生成超参表单与运行时选择 |
| LoRA / 适配器 | LoRA / Adapter | 轻量微调产物，只训练低秩适配器，需与基座配合加载；与基座存在关联关系 |
| 全参微调 | Full Fine-tune | 更新模型全部权重，资源开销大但效果上限高；与 LoRA/QLoRA 对比选择 |
| 检查点 | Checkpoint | 训练过程保存的中间权重与状态；用于暂停/续跑与断点恢复 |
| 模型制品 | Artifact | 训练、压缩或导入产生的模型产物；类型含 `adapter`、`fused`、`quantized`、`merged`、`base_copy`、`pruned`；状态含 `registered`、`available`、`deprecated`、`deleted` |
| 制品阶段 | Stage | 制品晋级路径 `DEV → STAGING → PROD`，只前进不后退；晋级 `PROD` 需通过发布门禁 |
| 评测与金标集 | Evaluation / Golden Set | 用评测任务对制品/端点按金标集打分；打分方法如 `exact`、`contains`；结果写回制品评测摘要 |
| Model Card | Model Card | 模型用途、范围外用途、训练数据、限制、许可证等说明卡；`schemaVersion=1`，为制品晋级 `PROD` 的必填门禁之一 |
| 公开发布 | Public Publication | 公开 Model Card 导出与审批流程；状态含 `draft`、`pending_approval`、`approved`、`rejected`、`exported`、`published`；支持版本 diff/回滚与平台模板 |

### 推理与服务接入

| 术语 | 英文/缩写 | 说明 |
|---|---|---|
| 推理端点 | Inference Endpoint | 将基座模型与可选 LoRA 部署为可调用的推理服务；运行时支持多引擎（如 vLLM、transformers、Ollama、TGI）；状态含 `creating`、`deploying`、`running`、`degraded`、`stopping`、`stopped`、`failed`、`upgrading` |
| 推理路由 | Inference Route | 将 stable 与 canary 两个端点按权重（0–100）分配流量，支持会话 sticky、质量抽样与手动回滚；状态含 `draft`、`canary`、`production`、`rolled_back` |
| 模型别名 | Inference Model Alias | OpenAI 兼容入口的逻辑模型名到端点的映射；目标类型为 `endpoint` 或 `route`，可启用/禁用；供 `/v1/chat/completions`、`/v1/models` 使用 |
| 端点 API Key | Endpoint API Key | 单个推理端点的调用密钥；创建/轮换时明文仅返回一次；用于 `/api/v1/inference/chat` 的 `X-API-Key`（或 Bearer）；端点也可配置为临时免密 |
| 推理 API Key | Inference API Key | 租户级 OpenAI 兼容入口密钥；存哈希、可限制 `allowedModels` 与过期时间，明文只在创建/轮换时返回一次；用于 `/v1/models`、`/v1/chat/completions` |
| OpenAI 兼容入口 | OpenAI Compatible API | `/v1/models` 与 `/v1/chat/completions`；使用租户级推理 API Key，请求 `model` 为已启用别名；路由模式可用 `X-MaaS-Session-Id`/`user` 保持粘性 |
| 平台会话 | Platform Session | 平台内体验调用的登录会话：JWT + `inference:read`，调用 `/api/v1/inference/console/chat`，无需端点 API Key；受每日体验额度限制并写体验审计 |
| 模型服务目录 | Model Services | `GET /api/v1/model-services` 聚合推理端点、图片队列与语音服务，输出能力、状态、约束、参数默认值等统一元数据 |
| 模型体验 | Playground | `/playground` 统一入口：服务目录、服务详情、Chat/媒体生成/语音客户端、API 调试台、体验额度与审计 |
| 冷端点 | Cold | 推理端点因空闲卸载显存后进入 `stopped` 的展示状态；保留配置，可唤醒恢复；请求未唤醒会返回未就绪错误 |
| 唤醒 / 释放显存 | Wake / Release | 唤醒 cold 端点触发异步加载（`creating → running`）；释放显存停止运行时并归还 GPU 显存，记录保留可再次唤醒 |

### GPU 资源治理与 QoS

| 术语 | 英文/缩写 | 说明 |
|---|---|---|
| GPU 租约 | GPU Lease | GPU Governor 管理的显存预算事实源；用于准入、排队与所有权；状态含 `QUEUED`、`RESERVED`、`RUNNING`、`RELEASING`、`RELEASED`、`ORPHANED`、`EXPIRED`、`CANCELLED` |
| 租约类型 | Lease Type | `TASK`（短任务，结束即释放）、`RESIDENCY`（模型驻留期间持有，空闲/切换/手动卸载释放）、`WORKER_BASE`（进程基础租约，覆盖 CUDA context 等） |
| 实际占用与未纳管 | Actual / Unmanaged | 设备实际已用显存与「未被活跃租约覆盖」部分的差值；未纳管只告警不自动 kill，可结合设备 allowance 归零 |
| QoS | Quality of Service | 混合负载软治理信号：交互任务登记 demand，批处理任务在安全点让出计算；不替代显存租约 |
| 交互 demand | Interactive Demand | 交互任务（如翻译、推理、图像生成等）登记的优先级/截止时间意图，带 TTL 与心跳；只影响让出顺序，不授予显存 |
| 让出（Yield） | Yield | 批任务（如 imagegen）在采样步等安全点暂停让出 GPU，稍后恢复；不是取消，且受让出上限/预算/冷却约束 |
| 降级 / 回退 | Fallback | 任务在超时或资源不足时切换到替代路径（例如翻译异步 job 30 秒 GPU 截止后切 CPU 引擎），可能与原模式质量不同 |
| 预留与 break-glass | Reservation / Break-glass | 管理员预授权静态显存额度；break-glass 为管理员限时（默认最多 15 分钟）窗口，仍校验实际空闲并写审计 |

### 训推流水线、压缩与发布

| 术语 | 英文/缩写 | 说明 |
|---|---|---|
| 训推流水线 | Pipeline | 编排基座模型、数据集、训练、制品、推理与评测的阶段化自动流程；`/pipeline` 提供统一预检与运行管理 |
| 预检 | Preflight | 提交前检查环境、许可、基座、数据集、训练、制品/评测、推理与访问条件；结论为 `PASS`、`WARN`（提示可继续）、`BLOCK`（禁止启动） |
| 流水线阶段 | Stage | 阶段键含 `BASE_MODEL`、`DATASET`、`TRAINING`、`ARTIFACT`、`INFERENCE`、`EVALUATION`；阶段状态含 `PENDING`、`RUNNING`、`SUCCEEDED`、`FAILED`、`SKIPPED`、`CANCELLED` |
| 流水线运行状态 | Run Status | `DRAFT → PREFLIGHTED → QUEUED → RUNNING → SUCCEEDED / FAILED / CANCELLED`；失败可重试，支持模板、触发器、审批与成本中心 |
| 模型压缩 | Model Compression | 对模型做量化/剪枝/格式转换以降低体积与推理成本；产物仍以制品形式进入评测、门禁与发布流程 |
| 压缩方案 | Compression Plan | 可在列表/向导/自由画布编排的压缩流程；支持模板、克隆、节点输入绑定、条件边、预检与执行器 |
| 压缩任务 | Compression Job | 单次压缩执行；状态含 `pending`、`queued`、`running`、`succeeded`、`failed`、`cancelled`；可由独立执行器运行 |
| 压缩方法 | Method | 常见方法含 GGUF 转换、GPTQ、AWQ、SparseGPT 剪枝等；不同方法硬件/资源与质量要求不同 |
| 校准集 | Calibration Dataset | 压缩（尤其 AWQ/GPTQ/剪枝）使用的校准数据，独立于训练集与评测金标集 |
| 压缩证据与门禁 | Evidence / Gate | 压缩产物绑定评测/安全/人工抽检证据与门禁结果；发布引用不可变摘要与 target，不能绕过门禁 |
| Canary 与回滚 | Canary / Rollback | 压缩产物的受控晋级/回滚流程；支持自动或手动回滚、质量门禁、审批与签字记录 |

### 应用能力

| 术语 | 英文/缩写 | 说明 |
|---|---|---|
| 元境对话 | Chat App | 多模态对话示范应用（App Plane 可选）；支持文本、语音、图片卡片、翻译、托管与外部模型配置；会话内消息分轮次 `turn` 与媒体子任务 `media_job`，状态以服务端为准 |
| 语音中心 | Speech Center | `/speech` 语音应用入口：ASR 文件转写与 TTS 文本合成；文件式异步任务，支持多语言与音色、历史记录与播放下载 |
| ASR / TTS | Automatic Speech Recognition / Text To Speech | 分别将音频转为文本、将文本合成为音频；语音能力按语言目录注册并标记可用/评测中/不可用 |
| 翻译路线 | Direct / Pivot / Identity | 翻译方向的路由：直连、经英语中转（`source → en → target`）、同语言无需翻译；中转结果标记质量风险 |
| 翻译模式 | fast / standard / high / auto | 质量与资源档位：`auto` 优先标准；`fast`/`standard`/`high` 对应不同模型与资源，失败时可按允许降级 |
| 术语表 | Glossary Profile | 翻译术语/专名约束配置（profile），如全部/通用/商务/文化遗产/汽车/舞蹈/韩国文化；可在请求中按 ID 选择 |
| 异步翻译任务 | Translation Job | 长文本或非快速模式提交的异步翻译任务；状态含 `QUEUED`、`WAITING_GPU`、`RUNNING`、`FALLBACK`、`SUCCEEDED`、`FAILED`、`CANCELLED`；默认 30 秒 GPU 超时降级 CPU |
| 图像生成任务 | ImageGen Task | 异步文生图任务；状态含 `queued`、`leased`、`loading`、`running`、`postprocessing`、`succeeded`、`failed`、`cancelled`；单 worker 串行执行 |
| 主体参考图 | Generation Reference / Subject | 图像生成中参与生成条件的单张参考图，当前仅支持 subject 语义，不支持多图/权重/mask/ControlNet/精确姿态 |
| 来源对照图 | Source Comparison | 仅用于对比展示的来源图片或抓取副本，不参与图像生成；预览中可与最终图对比 |
| 过程快照 | Snapshot | 图像生成采样过程中抓拍的中间图，默认不开启；标明「非最终结果」，可逐张查看并受数量上限限制 |
| Seed / CFG / 采样器 | Seed / CFG Scale / Scheduler | 图像生成参数：种子控制可复现性，CFG 控制提示词约束强度，采样器决定采样算法（Qwen 固定 FlowMatch） |
| NSFW 检测 | NSFW Policy | 图像生成的全局内容安全开关（平台设置 `imagegen.nsfw.enabled`）；开启时分类器拦截内容并返回阻断，分类器缺失时 fail-closed |
| 智伴助手 | Assistant | 全站悬浮在线助手：多轮会话、SSE 流式回复、Markdown、历史、复制/导出、页面上下文感知、知识库检索与模型配置 |
| 知识库与参考来源 | Knowledge Base / References | 智伴检索的平台知识条目（按语言/模块/关键词匹配，缺失语言回退 `zh-CN`）；命中时在消息下显示参考来源 |
| SSE | Server-Sent Events | 服务端单向流式事件：智伴对话使用 `meta/delta/done/error`；模型体验与推理对话使用 OpenAI 风格 SSE 分片 |

## 结果验证

- 在具体页面或文档中遇到术语时，可通过本表确认其定义、常见状态值与相关章节。
- 术语与正文冲突时，以对应功能章节、协议文档与当前仓库代码为准，并同步更新本表。

## 常见问题

- **「基座模型」与「模型制品」有什么区别？** 基座模型是平台注册/拉取的原始权重；模型制品是训练、压缩或导入产生的产物（如 LoRA adapter、量化模型），可用于推理、评测与发布。
- **「推理路由」与「模型别名」有什么区别？** 路由把流量按权重分到 stable/canary 两个端点并支持会话粘性；别名是 OpenAI 兼容入口的逻辑名称，指向一个端点或一条路由。
- **「端点 API Key」与「推理 API Key」有什么区别？** 前者属于单个推理端点，用于 `/api/v1/inference/chat`；后者属于租户，用于 OpenAI 兼容入口 `/v1/*`，按模型别名访问。
- **「GPU 租约」与「QoS demand」有什么区别？** 租约是显存硬约束与准入依据；demand 是交互优先级软信号，只管让出计算，不授予显存也不能防止 OOM。
- **「Model Card」与「公开发布」是什么关系？** Model Card 是制品说明与 `PROD` 晋级门禁的一部分；公开发布是在此基础上进行公开预检、审批、导出与状态流转的治理流程。

## 相关文档

- [OpenMaas 用户指南目录](./README.md)
- OpenMaas 用户手册
- [数据库与领域模型](../DB_SCHEMA_PLAN.md)
- 服务与运行时命名规范
- 文档双语规范
- [平台故障排查](../ref/troubleshooting.md)
- [部署常见问题（FAQ）](../ref/deployment-faq/README.md)
