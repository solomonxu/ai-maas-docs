# 模型体验

[简体中文](./16-model-playground.md) | [English](./16-model-playground.en.md)

> 适用角色：业务用户、算法工程师、租户操作员
> 前置条件：已登录平台并具备模型服务调用权限（平台会话要求 `inference:read`）；服务目录中存在推理端点、图片生成队列或已启用的语音服务；调试端点 API Key 模式需持有端点 API Key
> 验证版本：当前仓库实现（`ModelServicesView`、`ModelServiceChatView`、`ModelServiceDetailView`、`ModelServiceDebugView`、`serving-service`）

## 概述

「模型体验」是模型服务的统一使用入口（`/playground`），面向“使用服务”而不是“管理实例”。页面聚合当前租户的推理端点、图片生成队列与语音服务，提供统一目录、收藏与最近使用、客户端壳（对话/图片生成/语音）、服务详情、API 调试台以及平台会话体验额度与审计。

目录元数据来自 `GET /api/v1/model-services`：由 `serving-service` 聚合推理端点（映射为 `chat`）、图片队列（`media_gen`）和可选语音服务（`speech`），不暴露容器、节点、内部 endpoint 或凭据。


![模型体验入口](../images/user-guide/zh/model-playground.png)

*图 1：模型体验入口*

## 页面入口

- 左侧导航「模型体验」，或直接访问 `/playground`。
- 服务详情：`/playground/service/:serviceId`。
- 对话客户端：`/playground/chat/:endpointId`（全页 ChatClient）。
- 图片生成客户端：`/playground/media-gen/imagegen`（复用图像生成页）。
- 语音客户端：`/playground/speech/:serviceId`（ASR/TTS）。
- API 调试台：`/playground/debug/:serviceId`。
- 管理入口：对话服务可跳转推理端点详情 `/inference/:id`；图片生成可跳转任务列表 `/imagegen`；体验审计在管理面板「体验审计」`/admin/model-audit`。

## 操作步骤

1. 浏览服务目录：卡片展示服务名、状态、能力、成熟度、基座模型/引擎/上下文（对话）或 worker/最大边长/队列（图片生成），以及标签；需要端点鉴权的服务显示「需 API Key」。支持关键词搜索（服务名、描述、基座模型、引擎、标签）、能力筛选（对话/图片生成/语音）、状态筛选（可用/已停止/异常）和「只看收藏」。
2. 排序与筛选：默认按「收藏 > 最近使用 > 可用状态 > 名称」排序；默认只显示可用服务（`ready`/`degraded`），并提示已隐藏的不可用数量。收藏、最近使用最多 12 条分别保存在 `maas.playground.favorites.v1` 与 `maas.playground.recent.v1`（浏览器本地）。
3. 进入客户端：点击卡片主按钮。对话服务进入全页对话客户端；图片生成进入图像生成页面并应用服务元数据默认参数；语音服务进入对应 ASR/TTS 客户端。当前不可用（例如无在线图片 worker）时不能进入。
4. 对话客户端（平台会话）：
   - 自动使用平台登录会话（JWT + `inference:read`），无需填写端点 API Key；页面顶部显示「平台会话」。
   - 如端点配置了 LoRA，可选择基座或已加载 LoRA 名称；输入消息后以 SSE 流式显示回复，支持停止生成、重新生成、复制、清空、导出 Markdown。
   - 自动拆分 ` thinking`/`<think>` 深度思考内容并展示耗时；按端点上下文预算自动裁剪历史消息；底部显示 Tokens、耗时与上下文/输出上限。
   - 端点处于 cold/未就绪时提示先「唤醒」（确认后调用唤醒接口）；对话消息保存在 sessionStorage（每个端点最多 100 条），刷新可恢复。
5. 服务详情：查看概览（状态、能力、成熟度、接口、修订、基座模型、引擎/上下文或 worker/最大边长）、参数默认值与可复制的 curl 示例。对话示例默认调用 `/api/v1/inference/console/chat`（平台会话 JWT）；图片生成示例调用 `/api/v1/imagegen/generations`；语音示例调用 `/api/v1/speech/tts/jobs` 或 `/api/v1/speech/asr/jobs`。页面提示外部系统应使用端点 API Key 调用 `/api/v1/inference/chat`。
6. 使用 API 调试台：
   - **Chat**：选择认证方式「平台会话（JWT）」或「端点 API Key」（填写 `X-API-Key`），填写 System Prompt / User Prompt 与 `temperature`、`top_p`、`max_tokens`、`seed`，选择是否「SSE 流式」，发送/取消。结果区展示回复文本、usage、耗时与可展开的原始 SSE 事件；错误显示平台错误码与消息。
   - **ImageGen**：选择基座模型与可调度变体（Qwen 提供完整 pipeline 虚拟变体）、填写 Prompt/Negative Prompt 与 `width`、`height`、`steps`、`cfg`、`seed`、`scheduler`，提交后每 2 秒轮询任务，可取消，成功后预览图片并展开任务 JSON；提交携带幂等键。调试默认使用快速小参数（Chat `max_tokens=512`；图片默认 512×512，SDXL 8 步、Qwen 4 步）。
   - **详细模式**：点击「详细模式」查看网络时间线，记录每次请求的时间、方法、类型、公共网关 URL、状态码、耗时、请求/响应头（敏感头已掩码）、请求/响应体、`traceId`、SSE 事件与生图轮询记录；最多保留 100 条，可清空。
   - **完整示例脚本**：页面生成可直接运行的 curl/Python 脚本，包含 `MAAS_URL`、登录获取 Token（平台会话模式）或 `ENDPOINT_API_KEY`（端点 API Key 模式）、请求体、图片生成幂等键与轮询逻辑。支持切换「宿主机」（默认按当前访问地址推导，可编辑）与「容器内」（`http://maas-gateway:8080`），支持复制、下载脚本和复制「写入 `/tmp`」命令；脚本可读取 `MAAS_URL`、`MAAS_USER`、`MAAS_PASS`、`MAAS_TOKEN`、`ENDPOINT_API_KEY`、`IDEMPOTENCY_KEY` 环境变量覆盖。
   - **会话恢复**：调试状态按服务保存在 sessionStorage（键 `maas.debug.<serviceId>`），刷新或返回后恢复参数、输入、输出/SSE、网络日志、生图 `jobId` 等；`jobId` 与 `detail=1` 会同步到 URL。API Key、密码、Token 不写入会话存储。
7. 监控体验额度与审计：平台会话 Chat 与图片生成创建受每用户每日体验额度限制，超限返回 `42901`；平台会话记录 `chat.start/complete/fail/cancel`，图片生成记录 `imagegen.create/complete/fail/cancel`，含 Tokens、GPU 耗时等安全摘要，管理员可在「体验审计」按条件筛选查看。外部 API Key 调用不受平台体验额度限制。

## 字段说明

服务目录主要字段：

| 字段 | 说明 |
|---|---|
| `serviceId` / `revisionId` | 稳定服务 ID 与修订 ID（如 `inference:<端点ID>`、`imagegen`、`speech:asr-zh`） |
| `capability` | 主能力：`chat`、`media_gen`、`speech`（契约另预留 `media_analysis`、`embedding`） |
| `status` | 服务状态：`draft`、`starting`、`ready`、`degraded`、`draining`、`stopped`、`failed`、`disabled` |
| `maturity` | 成熟度：`ga`、`beta`、`preview` |
| `interface` / `executionModes` | 上游风格（`openai-chat`/`native` 等）与执行方式（`sync`/`sse`/`async_job`） |
| `controls` / `constraints` | 参数控件与默认值/范围；上下文与最大输出等约束 |
| `metadata` | 来源（`inference`/`imagegen`/`speech`）、端点/引擎/基座模型、上下文长度、`requiresApiKey`、worker 数与最大边长、队列快照等 |
| `history` / `artifacts` / `governance` | 历史类型、产物与配额/审计策略 |
| 状态筛选 | 「可用」=`ready`/`degraded`；「已停止」=`stopped`/`draining`/`draft`；「异常」=`failed`/`disabled` |

调试请求主要字段：

| 字段 | 说明 |
|---|---|
| `endpointId` / `routeId` / `sessionId` | 对话目标：端点 ID 或路由 ID；路由模式需会话 ID 用于 sticky 路由 |
| `messages` / `prompt` | OpenAI 风格消息数组或纯文本提示 |
| `model` | `base` 或已加载 LoRA 名称；为空表示基座 |
| `temperature` / `top_p` / `max_tokens` / `seed` | 采样参数与输出长度 |
| `stream` | 是否 SSE 流式 |
| `width` / `height` / `steps` / `cfg` / `scheduler` | 图片生成参数 |
| `Idempotency-Key` | 图片生成幂等键，相同键返回已有任务 |
| 体验额度 | 默认每日请求 500、图片 100、Token 2,000,000、图片任务 GPU 秒 36,000；平台管理员与独立流水线账号有单独额度（默认更高），`0` 表示关闭对应维度；均可由部署环境变量调整 |

### 平台会话 JWT 与外部 API Key 的区别

| 通道/凭证 | 入口与请求头 | 适用场景 | 鉴权与限制 |
|---|---|---|---|
| 平台会话 JWT | `POST /api/v1/inference/console/chat`；`Authorization: Bearer <登录 JWT>` + `X-Tenant-Id` | 模型体验的 ChatClient、Detail curl 示例、调试台「平台会话」 | 校验平台登录 JWT 与 `inference:read`，**不需要端点 API Key**；受每日体验额度限制并写入体验审计；cold 端点需先唤醒；仅用于平台内体验入口 |
| 端点 API Key | `POST /api/v1/inference/chat`；`X-API-Key: <端点 Key>` 或 `Authorization: Bearer <端点 Key>` | 外部系统直接调用单个推理端点；调试台「端点 API Key」 | 校验对应端点的 API Key（临时免密/无鉴权配置除外）；不依赖平台 JWT；不占用平台体验额度；支持传 `endpointId` 或 `routeId`+`sessionId`；cold 端点仍需先唤醒 |
| 租户级推理 API Key + OpenAI 兼容入口 | `GET /v1/models`、`POST /v1/chat/completions`；`Authorization: Bearer <租户 Key>` 或 `X-API-Key` | 外部 OpenAI 客户端/服务集成 | Key 在 `/api/v1/inference-api-keys` 创建/轮换/撤销，可限制允许的模型别名与过期时间，明文仅创建/轮换时返回一次；请求的 `model` 必须是已启用的模型别名（`/api/v1/inference-model-aliases` 映射到端点或路由）；路由模式可用 `X-MaaS-Session-Id`（或 `user`）保持会话粘性；不依赖平台 JWT |

> 提示：推理端点创建/轮换时会返回一次性端点 API Key（`apiKeyOnce`），之后只保留前缀/哈希；租户级推理 API Key 用于 `/v1` OpenAI 兼容入口，二者不要混用。模型别名的目标可以是端点（`endpoint`）或路由（`route`）；路由支持 stable/canary 权重（0–100）、会话 sticky 与手动回滚，状态可为 `draft`、`canary`、`production`、`rolled_back`。

## 结果验证

- 服务目录能列出当前租户的对话端点、图片生成与语音服务；搜索、能力/状态筛选、收藏和最近使用生效。
- 平台会话对话能流式收到回复；消息区显示 Tokens/耗时；cold 端点会弹出唤醒确认；刷新后调试/对话会话可恢复（不恢复 API Key）。
- 服务详情可复制 curl；调试台「详细模式」出现网络时间线，能查看 URL、状态码、耗时、头体与 `traceId`；生成的 curl/Python 脚本可在宿主机或容器内运行。
- 调试台切换「端点 API Key」不填写 Key 时会提示必填，填写后可正常调用；平台会话无需端点 Key。
- 当超过每日额度时返回 `42901`；管理面板体验审计能看到对应调用记录。

## 常见问题

- **服务列表为空或提示服务不存在**：确认已部署推理端点或启用相应 App（语音服务默认不启动，需按 profile 启用）；目录只展示当前租户可见服务，图片生成服务需要 `media_gen` 聚合数据。
- **图片生成服务不可进入**：`media_gen` 只有在状态为 `ready` 且有在线 worker 时才允许进入；检查 imagegen 队列与 worker 状态。
- **对话提示端点未就绪/已休眠（cold）**：确认唤醒后重试；平台会话会先提示确认再调用唤醒接口，唤醒需要时间并受 GPU 资源/租约影响。
- **平台会话返回 403**：权限级拦截开启时，角色需要 `inference:read`；联系管理员配置角色权限。
- **调用返回 `42901` 今日额度已用完**：平台会话与平台图片提交受每日体验额度限制；等待次日重置、联系管理员调整限额，或由外部系统改用端点 API Key / 租户级推理 API Key。
- **外部系统调用 `/api/v1/inference/chat` 报端点 API Key 无效**：确认使用该端点的 Key 且未被轮换/撤销，请求头为 `X-API-Key` 或 Bearer；端点若配置为临时免密则可不带 Key。
- **OpenAI 兼容入口 `/v1/chat/completions` 报模型无权访问或不存在**：确认租户级 API Key 的 `allowedModels` 包含该别名、别名已启用且目标端点/路由存在；`/v1/models` 只返回当前 Key 可见的已启用别名。
- **调试脚本里的地址或登录信息不可用**：宿主机调试请把网关地址改为控制面宿主机 IP（默认会自动推导，可手工编辑），容器内使用 `http://maas-gateway:8080`；脚本不会内置真实密码或 Token，请通过环境变量提供，且不要把真实凭据提交到仓库或截图。
- **调试台刷新后没有恢复某些内容**：调试会话只保存在当前标签页的 sessionStorage，且不保存 API Key、密码、Token；关闭标签页或更换浏览器会丢失。

## 相关文档

- 模型服务客户端契约
- [推理与 OpenAI 接入](./07-inference-and-openai.md)
- [图像生成](./14-image-generation.md)
- [语音中心](./12-speech.md)
- [智伴助手](./15-assistant.md)
- 模型服务契约示例：ImageGen
- [平台故障排查](../ref/troubleshooting.md)
