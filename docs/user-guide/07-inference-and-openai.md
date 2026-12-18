# 推理与 OpenAI 接入

[简体中文](./07-inference-and-openai.md) | [English](./07-inference-and-openai.en.md)

> 适用角色：算法工程师、应用接入开发人员、租户操作员
> 前置条件：可用基座模型（及可选的可用模型制品）；在线推理 Worker 与 GPU 资源（或 `dry-run` 设备用于联调）；OpenAI `/v1` 接入还需租户级推理 API Key 与模型别名
> 验证版本：OpenMaas 当前主线版本（以控制台实际显示为准）

## 概述

推理端点（Inference Endpoint）由「基座模型 + 可选 LoRA/合并/量化等模型制品」组成，经推理 Worker 加载后提供 OpenAI 兼容服务。控制台覆盖端点创建、启动/停止/唤醒/释放、显存与上下文参数、LoRA 加载/切换/卸载、对话调试、请求统计与日志、版本历史；同时提供：

- 面向平台的推理对话页（平台 JWT + 端点 API Key）；
- 独立的 OpenAI 兼容 `/v1` 入口（租户级推理 API Key + 模型别名，支持流式 SSE、`/v1/models`）；
- 模型别名可指向推理端点或 Canary 灰度路由；
- Canary 灰度发布（stable/canary 端点、权重、自动回滚策略、业务规则与 LLM Judge 质量）。

> 端点级 API Key 仅用于旧版 `/api/v1/inference/chat` 与平台对话页；外部系统推荐使用「OpenAI 兼容接入」中的租户级 API Key + 模型别名调用 `/v1/chat/completions`。


![推理服务列表](../images/user-guide/zh/inference.png)

*图 1：推理服务列表*

![OpenAI 接入管理](../images/user-guide/zh/openai-access.png)

*图 2：OpenAI 接入管理*

## 页面入口

- 推理服务列表：`/inference`；
- 端点详情：`/inference/{id}`（`/inference/{id}/chat` 会重定向到详情页并打开对话）；
- 端点对话：列表行「对话」或 `/inference?chat={id}`；
- OpenAI 兼容接入（模型别名/API Key/接入说明）：`/inference/openai`；
- Canary 灰度发布：`/inference/canary`，路由详情 `/inference/canary/{id}`。

## 操作步骤

### 1. 创建推理端点

在 `/inference` 点击「创建推理服务」打开表单：

1. **名称**：必填，3–64 位字母、数字、下划线或连字符（`^[a-zA-Z0-9_-]+$`）。同名创建具有幂等语义：参数一致且未失败时复用已有端点，参数不同或同名端点已失败时拒绝。
2. **基座模型**：必填，从基座模型列表选择。
3. **模型制品**：可选；为空表示仅使用基座模型。下拉展示 `available` 状态的制品并按所选基座模型过滤；选择制品后若当前引擎不兼容会自动切换到兼容引擎。
4. **后端**：新建可用引擎以 `GET /api/v1/inference-capabilities` 为准：
   - `vllm`：支持 `base`/`adapter`/`merged`/`quantized`/`pruned`，格式 `safetensors`，支持分段流式；
   - `llama-cpp`：仅支持 GGUF 制品；
   - `ollama`：支持基模、`merged`、量化或 GGUF 制品，不支持 LoRA/剪枝制品；
   - `transformers`、`tgi` 已不在新端点可创建列表（仅保留历史展示）。
5. **精度与设备**：精度 `fp32`/`bf16`/`fp16`；设备 `auto`/`cpu`/`cuda`/`rocm`/`dry-run`（`dry-run` 返回模拟回复，不加载真实模型）。
6. **LoRA 与部署参数**：最大 LoRA 数（1–8，默认 1）、最大 LoRA Rank（1–256，默认 16）；部署类型当前仅 `process`，副本数与 GPU 数量在 M0 固定为 1（界面置灰提示后续版本支持）。
7. **高级配置**（按需展开）：
   - 最大 Token 数（默认 8192）、温度（默认 0.7）、Top P（默认 0.9）；
   - 显存利用率：默认「自动（推荐）」不传 `gpu_memory_util`，手动可调 5%–95%（仅 vLLM 生效）；
   - Ollama 显存预算（MiB，0 为自动估算，仅 Ollama）；
   - 空闲卸载（秒）：留空继承全局 GPU 策略，`0` 禁用，`>0` 为端点级覆盖；
   - 最大上下文长度（`max_model_len`，`0` 表示模型默认，仅 vLLM 生效；调低可减少 KV cache 显存）。
8. 点击「创建」。创建成功后会弹出一次性 API Key 弹窗，勾选「我已保存」后关闭；完整 Key 仅显示一次。可在详情页查看公开端点地址（`publicEndpointUrl`）、内部地址与 Key 前缀。

### 2. 端点列表与状态

列表展示名称、基座模型、LoRA、后端、状态、端点地址、GPU、创建时间与操作；支持关键字搜索、引擎/状态过滤和自动刷新。状态包括：

| 状态 | 含义 |
|---|---|
| `creating`/`deploying`/`upgrading` | 创建/部署/升级中，页面自动轮询推进 |
| `running` | 运行中，可对话、停止、释放显存 |
| `degraded` | 降级但可用，可对话、停止、释放显存 |
| `failed` | 部署或运行失败，列表可「启动」或删除 |
| `stopped` | 已停止；若因空闲卸载进入休眠，列表/详情显示为 `cold`，可「唤醒」 |

操作按状态提供：`详情`、`对话`（运行中/降级）、`启动`（失败）、`唤醒`（已停止/cold）、`释放显存`（运行中/降级）、`编辑`、`停止`（运行中/降级，二次确认）、`删除`（仅 `failed`/`stopped`，二次确认）。

### 3. 端点详情与运维

详情页包含「概览」「版本历史」「日志」三个标签页：

- **请求统计**（概览）：窗口可选最近 1 小时/6 小时/24 小时/保留期内；展示请求数/错误、错误率、p50/p95 延迟与 TTFT、Tokens（prompt/completion）、吞吐、并发、Cold 唤醒次数和趋势图；可刷新与「导出 JSON」（内存窗口统计，重启后重置）。
- **连接信息**：OpenAI Base URL（`publicEndpointUrl`，指向 `/v1` 基础地址）可一键复制，并可跳转管理 OpenAI 接入；显示端点级 API Key 前缀、轮换/撤销与鉴权模式：
  - 临时免密：选择 15/30/60/120 分钟，到期自动恢复 API Key 鉴权；
  - 恢复鉴权可立即恢复。
- **推理参数**：`max_model_len` 需在端点停止/失败时修改，修改后需启动/重新加载生效；默认输出上限 `max_tokens` 可即时保存，受上下文长度限制。
- **资源规格**：推理引擎、部署类型、制品、副本数、GPU 数量、最大 Token 数、温度、Top P。
- **LoRA**（仅 vLLM 端点显示）：当前 LoRA；仅在 `stopped`/`failed` 时可从同基模的可用 `adapter` 制品中选择并「加载/切换」或「卸载」；操作会重启加载并短暂中断服务，需确认。
- **操作**：编辑、唤醒（`stopped`）、停止（`running`/`degraded`）、删除（`failed`/`stopped`）。
- **版本历史**：展示制品、动作（创建/加载 LoRA/切换等）、引擎、时间与操作人；仅 `stopped`/`failed` 可对带制品的版本执行「回滚」，切换后需重新启动。
- **日志**：从数据库回放端点日志并支持实时增量追加、刷新与清空展示。
- **编辑限制**：基座模型与 LoRA 制品不可修改（需新建服务）；后端/精度/设备/LoRA 数/Rank/显存/上下文/空闲卸载等影响加载的字段修改前需先停止端点；若修改需重载且端点原本已停止，保存后会询问「是否立即启动」实现一键滚动重启。

### 4. 唤醒与 cold 端点

- 当推理 Worker 因空闲卸载显存时，端点状态置 `stopped` 且错误信息为「空闲卸载（cold），可唤醒」，列表/详情显示 `cold`；平台通过 GPU 任务的 cold 标识识别该状态。
- 点击「唤醒」调用 `POST /api/v1/inference-endpoints/{id}/wake`，接口返回 `202`，端点进入 `creating` 后异步加载；页面轮询刷新状态。并发冷启动数量受 GPU 策略上限约束。
- 向 cold 端点直接发起对话会返回「端点已休眠（cold），请先唤醒」；对话页会弹出唤醒确认，唤醒成功后自动重试原请求。
- 「释放显存」与「停止」都会归还 GPU 并保留端点配置，之后可再次唤醒/启动；释放显存会记录对应的 GPU 释放事件。

### 5. 对话调试

在列表运行中的端点点击「对话」（进入 `/inference?chat={id}`）：

- 顶部可切换端点（仅运行中端点与当前端点），显示端点地址、引擎、当前 LoRA、上下文/输出配置与鉴权方式；
- 需要端点 API Key（临时免密或平台会话场景除外），Key 仅保存在当前浏览器会话；可显示/隐藏；
- 若端点已加载 LoRA，可选择使用基座模型或 LoRA 名称作为 `model`；
- 输入消息后以 SSE 真流式输出，底部显示 `Tokens: prompt + completion`、耗时与上下文/输出上限；支持停止生成、重新生成最后一条回复、复制单条回复、导出会话为 Markdown、清空对话；
- 自动裁剪超出上下文预算的早期历史消息；`<think>`/`<thinking>` 内容折叠为可展开的深度思考区并显示耗时；会话内容保存在 `sessionStorage`（最多保留最近 100 条）；
- 平台内「平台会话」使用 `/api/v1/inference/console/chat`（JWT + 权限，免端点 API Key）。

### 6. 使用 OpenAI 兼容 `/v1` 入口

在 `/inference/openai` 管理租户级接入：

1. **模型别名**（Tab「模型别名」）：
   - 点击「创建模型别名」，填写别名（客户端请求的 `model` 字段值，须以字母或数字开头，仅允许字母/数字/`._:/-`，最长 128，创建后不可修改）；
   - 选择目标类型 `endpoint`（推理端点）或 `route`（推理路由）并选择目标对象；可填写说明；
   - 保存后可编辑目标/说明/启用状态，或启用/停用、删除；删除后客户端使用该别名会收到 `model_not_found`。
2. **推理 API Key**（Tab「推理 API Key」）：
   - 点击「创建推理 API Key」，填写名称；默认「全部模型」，取消后可多选当前启用的模型别名作为允许列表；可设置过期时间，留空表示永不过期；
   - 创建/轮换后一次性展示明文 Key，关闭后不可再次查看；列表展示前缀、允许模型、状态（有效/已过期/已撤销）、过期与创建时间；支持轮换（旧 Key 立即失效）与撤销（立即认证失败）。
3. **接入说明**（Tab「接入说明」）：
   - OpenAI Base URL 为网关地址 + `/v1`（如 `http://<host>:18080/v1`）；
   - 支持 `Authorization: Bearer <key>`，也支持 `X-API-Key` 头；提供 `curl` 与 OpenAI Python SDK 示例（`model` 使用已启用的模型别名）；
   - 网关将 `/v1/**` 直连推理服务并绕过平台 JWT 鉴权，由租户级 Key 认证并校验模型白名单；
   - 支持接口：`POST /v1/chat/completions`（`stream=false` JSON，`stream=true` SSE）、`GET /v1/models`、`GET /v1/models/{model}`；
   - 别名指向路由时，可用 `X-MaaS-Session-Id` 或请求体 `user` 进行会话粘性路由（`sticky`）。

### 7. Canary 灰度路由（可选）

1. 进入 `/inference/canary` 点击「创建灰度路由」：填写路由名称，选择互不相同的 `stable` 与 `canary` 端点，选择初始 canary 权重（`0`/`1`/`5`/`20`/`50`/`100`%），并填写门禁/回滚策略 JSON（默认包含 `autoRollback`、`errorRate`、`p95Ratio`、`minSamples`、`cooldownSeconds`、judge 抽样/失败率阈值、业务规则 `nonEmpty`/`maxChars`/`forbidRefusal` 等）。
2. 路由列表展示 stable/canary 端点、灰度权重、状态（`draft`/`canary`/`production`/`rolled_back`）与更新时间；详情页支持快捷调整权重、保存自定义权重、编辑策略、查看业务规则与 LLM Judge 质量（窗口可选）、查看事件时间线（创建、调整权重、策略更新、自动/手动回滚）。
3. 可执行手动「回滚」将 canary 权重置 0 并回到 stable；canary 端点未运行时，权重 `>0` 会自动回退到 stable。模型别名选择目标类型 `route` 即可将客户端流量切入该路由。

## 字段说明

| 字段 | 说明 | 必填 | 默认值 |
|---|---|---|---|
| 名称 | 端点名称，3–64 位字母/数字/下划线/连字符 | 是 | 无 |
| 基座模型 | 端点使用的基座模型；创建后不可修改 | 是 | 无 |
| 模型制品 | 可选，仅展示可用制品并按基座过滤；创建后不可修改 | 否 | 仅基座 |
| 后端 | `vllm`/`llama-cpp`/`ollama`（可创建集合以能力接口为准） | 是 | 受能力列表约束 |
| 精度/设备 | `fp32`/`bf16`/`fp16`；`auto`/`cpu`/`cuda`/`rocm`/`dry-run` | 否 | `fp32`、`auto` |
| `maxLoras`/`maxLoraRank` | 最大 LoRA 数（1–8）/最大 Rank（1–256） | 否 | `1`/`16` |
| `max_tokens` | 默认输出上限 | 否 | `8192` |
| `temperature`/`top_p` | 采样参数 | 否 | `0.7`/`0.9` |
| `gpu_memory_util` | vLLM 显存利用率；默认自动不写该字段，手动范围 5%–95% | 否 | 自动 |
| `max_model_len` | 最大上下文长度；`0` 用模型默认；修改需停止端点后启动生效 | 否 | `16384` |
| `idle_ttl_seconds` | 空闲卸载覆盖：留空继承全局、`0` 禁用、`>0` 覆盖 | 否 | 继承 |
| 模型别名 | 客户端 `model` 字段；创建后不可修改 | 是 | 无 |
| 允许模型 | 租户级 API Key 可访问的模型别名列表；空为全部 | 否 | 全部 |
| 过期时间 | 租户级 API Key 过期时间；留空永不过期 | 否 | 永不过期 |

## 结果验证

1. 创建后列表状态依次经历 `creating`/`deploying` → `running`，详情页显示公开端点地址与健康状态；请求统计开始出现请求和延迟数据。
2. 在对话页发送消息可看到流式回复、Tokens 用量与耗时；停止/重新生成/导出功能可用。
3. 在 `/inference/openai` 创建模型别名与 API Key 后，通过 `curl <base>/v1/chat/completions`（`Authorization: Bearer <key>`，`model` 为别名）可得到回复；`/v1/models` 返回当前 Key 可见的别名；`stream=true` 返回 SSE 数据块并以 `[DONE]` 结束。
4. 中文/英文/非法 Key 分别返回 `401 invalid_api_key`、受限模型返回 `403 model_not_allowed`、未知别名返回 `404 model_not_found`。
5. 停止或释放显存后状态变 `stopped`，再次唤醒进入 `creating` 并最终恢复 `running`。

## 常见问题

- **创建报制品不兼容或基模不匹配**：检查后端与制品类型/格式（vLLM 仅支持 LoRA、merged、量化或剪枝 safetensors；llama-cpp 仅 GGUF；Ollama 不支持 LoRA/剪枝），并确认制品基座模型与所选基座一致。
- **端点一直 `failed` 或无地址**：查看详情状态卡错误信息与日志，确认推理 Worker 在线、运行时镜像可用、显存足够；`dry-run` 设备可用于无 GPU 联调。
- **对话提示需要 API Key 或返回 401**：端点级 API Key 仅在创建/轮换时显示一次，可轮换后重新保存；临时免密有效期内无需 Key；外部 `/v1` 调用应使用租户级推理 API Key。
- **修改配置提示先停止端点**：修改后端/精度/设备/LoRA/显存/上下文等加载参数前需先停止或释放端点；基础模型与制品需新建端点，不支持原地修改。
- **唤醒超时或并发唤醒达上限**：稍后重试；GPU 全局策略限制最大并发冷启动数，可在 GPU 治理页面查看空闲卸载策略与资源占用。
- **对话端点未显示或切换列表为空**：对话页仅轮询 `running` 端点；请确认端点已启动。cold 端点需先唤醒。
- **`/v1` 调用返回 `model_not_found`/`model_not_allowed`**：确认别名已在当前租户创建且启用、Key 的允许模型包含该别名，且别名目标端点/路由可访问。

## 相关文档

- [模型制品](./06-model-artifacts.md) · [模型评测](./08-evaluation.md) · [模型体验](./16-model-playground.md)
- 模型服务客户端契约
- 推理服务 M0 验收冻结
- 推理服务 Step 1 生命周期
- 推理服务 Step 2 路由与回滚
- 推理服务 Step 3 API Key
- 推理服务 Step 4 对话与流式
- [部署环境变量规范](../ref/deploy-env.md)
- [平台故障排查](../ref/troubleshooting.md)
