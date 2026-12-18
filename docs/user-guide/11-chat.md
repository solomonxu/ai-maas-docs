# 元境对话

[简体中文](./11-chat.md) | [English](./11-chat.en.md)

> 适用角色：普通业务用户；外部 LLM 与角色设置需租户管理员/平台管理员
> 前置条件：App Plane 已启用 `chat`（compose profile `chat` 或 Helm `appPlane.chat.enabled=true`）；用户已登录；语音需启用 `speech` 且 ASR/TTS worker 就绪；文生图需启用图像生成能力
> 验证版本：基于当前仓库代码与接口核对（2026-12）

## 概述

元境对话是平台内置的多模态示范应用，提供人机对话（内置角色卡）、同租户真人会话、文本流式回复、语音消息与听写、TTS 朗读、AI 配图、AI 代写草稿、跨语言翻译以及 AI 托管（自动代答/演示托管）。它由 `chat-service` 提供 REST 与 SSE 接口，并按需调用 `speech-service`、图像生成（`serving-service`）、`translation-service` 和平台/外部 OpenAI 兼容 LLM。

应用默认不随 Core 启动，能力可能按部署配置降级：

- 语音不可用时自动退回纯文本；图片能力不可用时禁用「配图」入口并显示原因；
- 文本回复与语音/图片是解耦链路：文字先生成并保留，TTS 失败不会吞掉文字，图片是独立异步任务，不阻塞主对话；
- 一个会话同一时刻最多一个活跃 turn，客户端可在本地排队 1 条；SSE 断开不会取消任务，重连按事件序号补齐。

相关协议与设计参见 对话应用协议、SSE 协议、状态机 与 元境 M0 范围。


![元境对话应用](../images/user-guide/zh/chat-app.png)

*图 1：元境对话应用*

## 适用角色与前置条件

- **普通用户**：发起会话、文本/语音/图片消息、翻译、朗读、AI 代写、AI 托管、维护个人语音偏好与头像。
- **租户管理员**：进入「模型设置」配置 external LLM、确认数据出境、调整角色模型与角色人设。
- **平台管理员**：额外管理 external 域名 allowlist（`/api/v1/chat/external-allowlist`）。
- **前置条件**：
  1. 租户已启用 App Plane 的 `chat`，网关路由可用；页面能打开 `/apps/chat`。
  2. 语音能力需 `MAAS_APP_SPEECH_ENABLED=true` 且 `speech-service`、ASR/TTS worker 健康；图片能力需 `MAAS_APP_IMAGEGEN_ENABLED=true` 且图像生成队列有可用 worker。
  3. 浏览器录音要求 HTTPS 或 `http://localhost` 等安全上下文，并授予麦克风权限。
  4. external LLM 需管理员先完成数据出境确认、配置 base URL/model/API Key，且域名在平台 allowlist 中。

## 页面入口

| 页面 | 路径 | 说明 |
|---|---|---|
| 元境对话 | `/apps/chat` | 左侧角色/会话列表，右侧对话与输入区 |
| 模型设置 | `/apps/chat/settings` | 仅 `PLATFORM_ADMIN`/`TENANT_ADMIN` 可见入口，管理 external LLM、角色模型/人设、allowlist 与审计 |

页面顶部能力条显示「转写 / 语音 / 配图」三态与「演示模式/标准模式」；侧边栏支持调整会话列表宽度、搜索同租户用户发起真人会话、清理空会话与查看最近删除。

## 操作步骤

### 1. 选择角色与会话管理

1. 在左侧「对话角色」下拉选择内置角色，点击 `+` 用当前角色新建机器人会话。
2. 左侧会话列表显示最近消息、消息数、机器人/真人在线状态；点击会话切换并加载历史消息（支持向上翻页加载更早消息）。
3. 点击「找人聊天」：输入用户名或昵称搜索同租户用户，选择后创建真人会话（`kind=HUMAN`）；真人会话支持互发文本、图片与语音，显示在线/离线、已读/未读与语音已播放状态。
4. 机器人会话支持删除（软删除）：删除后 120 秒内可点击「撤销」；也可在「最近删除」中恢复。支持「清理空会话」删除没有用户发言的机器人会话（同样提供撤销）。真人会话不提供删除接口。
5. 会话/消息/附件默认保留由 `MAAS_CHAT_RETENTION_DAYS` 控制（默认 30 天），后台按配置周期清理。

### 2. 发送文本对话

1. 在输入区选择文本模式，输入内容（单条上限 4000 字符），支持 Markdown 与工具栏（粗体、斜体、代码、链接、预览）；`Enter` 发送，`Shift + Enter` 换行。
2. 在语言下拉选择消息语言：`自动识别`、中文、English、日本語（`auto`/`zh-CN`/`en-US`/`ja-JP`）。
3. 点击「发送」后，页面订阅会话 SSE 显示流式生成状态（思考中/正在生成/重试中），消息完成后可复制、查看原文/渲染、翻译、朗读。
4. 若当前会话已有活跃 turn，界面会提示并允许本地排队 1 条（跨标签页通过 BroadcastChannel 协调）；多标签竞争或服务端冲突返回 `CHAT_TURN_BUSY`，稍后可重试。
5. 回复失败时保留用户消息并可点击「重试」，重试复用原用户消息，不新增重复提问。
6. 对话头部可开关「翻译」与「播报」：开启翻译时消息会异步生成目标语言译文，支持展开/收起、复制译文、朗读译文与手动重试翻译；也可在单条消息操作中手动点击「翻译」。

### 3. 使用语音输入、语音消息与朗读

1. **语音听写**（文本模式）：点击「听写」打开录音/上传面板，录制或上传音频后转写，结果插入输入框但不会自动发送；ASR 不可用时按钮禁用并提示。
2. **语音消息**（语音模式）：切换「语音」模式，按住/使用录音控件录制（最长 60 秒），或使用上传兜底；可勾选「语音回复」。发送后展示原始音频、转写状态与文字回复；文字先到，语音后到，TTS 失败时提示「文字已保留，语音生成失败」。
3. 消息下方可播放原始语音/合成语音，查看语音已播放状态；带语音播放条可暂停、继续、停止当前或全部停止，并展示队列长度。
4. 点击对话头部「语音设置」调整账号级语音偏好：
   - 音色（按当前账号偏好与消息语言选择）、语速（默认 `1.0`）；
   - 自动播放对方语音/我的语音、自动朗读对方文字/我的文字、允许下载语音；
   - 我的母语、第二语言、我的人设；
   - 我的头像：上传 JPEG/PNG 或填写 `http(s)` 头像 URL。
5. 自动播放受浏览器手势限制，被阻止时提示点击语音播放；某语言无可用朗读音色时提示「该语言暂无朗读音色」。

### 4. 生成 AI 配图与发送图片

1. 文本模式下点击「配图」打开生成面板：输入提示词或填写补充要求，点击「AI 重拟」让模型建议/改写提示词，确认后点击「生成图片」提交。
2. 图片以独立异步卡片展示状态：`queued`/`running`/`succeeded`/`failed`/`cancelled` 与进度；支持「刷新状态」「取消」「重新生成」。图片失败不影响文字对话；默认演示参数由环境变量控制（默认 512×512、4 步）。
3. 生成的图片带「AI 生成」标识；可放大查看。
4. 真人会话中，点击输入区「图片」选择本地图片发送：仅支持 JPEG/PNG，单张不超过 10MB。

### 5. 使用 AI 代写草稿

1. 在机器人会话点击「AI 代写」，输入想表达的内容并选择风格（简洁/正式/口语），点击「生成草稿」。
2. 草稿以「AI 草稿 · 待确认」气泡展示并带过期时间（默认 24 小时），仅本人可见；可「编辑」「保存」「发送」「丢弃」。
3. 当前回复进行中时不能发送草稿；草稿已发送/已丢弃/已过期会返回冲突错误，需重新生成。

### 6. 开启 AI 托管

1. **真人会话**：点击对话头部「AI 托管」，选择时长（30/60/120 分钟）、最大代答轮次、说话风格（简洁直接/专业克制/轻松口语）、单条最大字数与托管人设/习惯，确认开启。
2. **机器人会话**：对应入口为「AI 自动对话演示」，先发送一条消息开始，之后机器人回复后 AI 自动接续；界面提示常规最多 30 分钟或 10 轮，硬上限 60 分钟/20 轮。
3. 托管期间由 AI 自动发送回复：消息发送者仍为委托人，消息带「AI 托管」标识，对方可见该标识；代答语音使用委托人账号的 TTS 音色/语速。当前 UI 托管为 `AUTO` 自动发送，仅作用于当前会话且仅处理文本。
4. 你发送消息或点击「接管」会立即结束托管；到期、轮次耗尽或连续失败也会结束。托管状态包括 `ACTIVE`、`EXPIRED`、`REVOKED`、`EXHAUSTED`、`FAILED`。
5. 点击对话头部「AI 托管记录」查看历史：开启/结束时间、使用轮次、状态与结束原因。

### 7. 配置模型设置（管理员）

1. 具备管理权限的用户点击侧边栏设置图标进入 `/apps/chat/settings`。
2. **数据出境**：启用 external LLM 前需二次确认，确认后记录 `egressAckedAt`；关闭 external 立即生效。平台默认端点不经过 external。
3. **External 配置**：
   - 点击「新增配置」填写名称、Base URL（必须以 `http://`/`https://` 开头，不要包含 `/chat/completions`，客户端自动追加）、模型、API Key（加密保存、列表仅显示是否已保存），并设置默认配置；
   - 可使用预设快速填充；保存前预览最终请求地址；支持测试连通性、设为默认、编辑、删除；
   - Base URL 的主机名必须在平台 allowlist 中，否则保存失败。
4. **角色模型**：为角色选择 `PLATFORM`（平台默认，强制平台）、`TENANT_DEFAULT`（租户默认 external/平台）或 `EXTERNAL`（指定配置）；切到 external 时会二次确认数据出境。可编辑角色人设（姓名、国籍、年龄、母语、第二语言、常用语白名单、第二语言最大字数、主语言占比、旅行、兴趣、性格、单条最大字数、是否允许表格、语言策略等）。
5. **平台 Allowlist**（仅平台管理员）：添加/移除允许的 external 域名 host。
6. **审计**：页面底部展示最近 30 条模型设置相关审计记录（时间、操作人、动作、详情，不含明文 Key）。
7. external 不可用时会明确报错，不会静默切回平台；可手动切回 `PLATFORM` 或修正配置。

## 字段与参数说明

### 会话与消息字段

| 字段 | 说明 |
|---|---|
| `conversation.kind` | `BOT` 机器人会话或 `HUMAN` 真人会话 |
| `conversation.botCode` / `botName` | 机器人角色编码/名称 |
| `conversation.peerOnline` / `unreadCount` | 真人会话在线状态与未读数 |
| `conversation.autoTranslate` / `autoSpeak` | 会话级自动翻译/自动播报开关 |
| `message.status` | `streaming`、`completed`、`failed` |
| `message.language` | 源语言代码（如 `zh-CN`、`en`） |
| `message.translations[]` | 译文列表：`targetLanguage`、`content`、`status`（`PENDING`/`READY`/`FAILED`）、`engine`、`errorMessage` |
| `message.attachments[]` | 附件：`AUDIO_ORIGINAL`（原始语音）、`TTS_AUDIO`（合成语音）、`IMAGE`（图片），含 `segmentIndex`、`contentType`、`bytes`、`hasThumbnail` |
| `message.deliveryStatus` | 草稿消息状态：`sent`、`draft`、`discarded` |
| `message.generatedBy` | `HUMAN` 或 `AI`；AI 托管/代答/配图相关消息会带标记 |
| `message.imageStatus` / `imageProgress` | 图片任务状态 `queued`/`running`/`succeeded`/`failed`/`cancelled` 与进度 |
| `message.draftExpiresAt` | AI 草稿过期时间（默认生成后 24 小时） |

### 能力探测与错误

| 能力状态 | 含义 |
|---|---|
| `available` | 下游就绪，入口可用 |
| `degraded` | 可用但受限/繁忙（例如图像生成 worker 忙），入口仍可尝试 |
| `unavailable` | 不可用，入口禁用并展示原因 |

能力探测由 `GET /api/v1/chat/capabilities` 返回（10 秒缓存），`reason` 示例包括 `DISABLED`、`SPEECH_SERVICE_DOWN`、`ASR_WORKER_NOT_READY`、`TTS_WORKER_NOT_READY`、`SERVING_SERVICE_DOWN`、`NO_WORKER`、`QUEUE_FULL`、`WORKERS_BUSY`。常见接口错误码：`CHAT_TURN_BUSY`、`CHAT_QUOTA_EXCEEDED`、`CHAT_SSE_CONNECTION_LIMIT`、`CHAT_CAPABILITY_UNAVAILABLE`、`CHAT_PROVIDER_ERROR`、`CHAT_STAGE_TIMEOUT`、`CHAT_ARTIFACT_EXPIRED`、`CHAT_RESUME_EXPIRED`。

### 语音偏好字段（账号级）

| 字段 | 说明 |
|---|---|
| `ttsVoiceId` / `ttsSpeed` / `ttsLanguage` | 朗读音色、语速、语言偏好 |
| `autoPlayVoiceSelf` / `autoPlayVoicePeer` | 自动播放我/对方语音 |
| `autoReadTextSelf` / `autoReadTextPeer` | 自动朗读我/对方文字 |
| `allowDownload` | 允许下载语音 |
| `translateTarget` / `autoTranslate` | 翻译目标语言与自动翻译开关 |
| `nativeLanguage` / `secondaryLanguage` / `userPersona` | 母语、第二语言、我的人设 |
| `delegationStyle` / `delegationPersona` / `delegationMaxChars` | 托管说话风格、人设、单条最大字数 |

### AI 托管字段

| 字段 | 说明 |
|---|---|
| `mode` | `AUTO` 自动代答（当前 UI 流程）；`SUGGEST` 为协议保留模式 |
| `status` | `ACTIVE`、`EXPIRED`、`REVOKED`、`EXHAUSTED`、`FAILED` |
| `durationMinutes` | 授权时长；机器人演示托管最长 60 分钟 |
| `maxTurns` | 最大代答轮次，协议范围 1–20；默认真人 5 轮、机器人 10 轮，机器人演示最多 20 轮 |
| `usedTurns` / `expiresAt` | 已用轮次与到期时间 |
| `startSeq` / `endSeq` / `endReason` | 托管在会话消息流中的起止序号与结束原因，用于时间线展示 |

### SSE、配额与限制

- **SSE 端点**：`GET /api/v1/chat/conversations/{conversationId}/events`，使用请求头 `Last-Event-ID`（或 `?lastEventId=` 降级）从已确认序号重放 durable 事件；`message.delta`/`media.progress` 为 best-effort，不保证重放；断线由前端指数退避重连，并先拉会话快照兜底。
- **配额/额度**：元境文本对话不展示独立的日额度条。语音消息/听写/朗读经由 `speech-service`，复用语音音频秒数日额度（按租户+用户+自然日，默认 `SPEECH_DAILY_AUDIO_SECONDS=3600`）并受单用户同时一个语音任务限制；图片任务经平台图像生成服务，受能力探测（worker 数/队列是否满）与平台体验额度/队列约束。超限时返回配额错误或禁用对应入口。
- **其他限制**：消息文本最多 4000 字符；浏览器录音最长 60 秒；真人图片仅 JPEG/PNG 且 ≤10MB；草稿 24 小时过期；会话/消息/附件默认保留 30 天；非目标能力不支持实时语音通话、流式 ASR/TTS、VAD 打断、群聊/好友/离线推送和多端同步。

## 结果验证

1. 打开 `/apps/chat`，左侧能看到角色、会话列表与顶部「转写/语音/配图」能力条。
2. 发送文本后消息流式展示并落库；刷新页面历史恢复。断网时显示「网络已断开/重连中」，恢复后提示「连接已恢复」并补齐消息。
3. 发送语音消息能看到原始音频、转写文本与文字回复；勾选语音回复时随后播放合成语音；语音失败时文字仍保留。
4. 配图任务显示异步进度并最终出现图片；取消后状态为 `cancelled`；能力不可用时按钮禁用并有原因提示。
5. 管理员在 `/apps/chat/settings` 保存 external 配置后点击「测试」成功、设为默认或切换角色模型成功，审计列表出现对应记录；关闭 external 后角色回到平台/租户默认路径。
6. 开启托管后对话中出现托管分隔线与「AI 托管」标识；接管或到期后历史记录状态与结束原因正确。

## 常见问题

- **页面菜单或接口 404/503**：App Plane 的 `chat` 未启用或未启动；按部署文档启用 `chat` profile / `appPlane.chat.enabled=true`，并确认网关路由。
- **语音按钮禁用或提示服务不可用**：检查 `MAAS_APP_SPEECH_ENABLED`、`speech-service` 健康及 ASR/TTS worker `/readyz`；能力探测有 10 秒缓存，稍后重试或点击头部「语音服务暂不可用 · 重试」。
- **配图按钮禁用**：图像生成未启用、serving 不可达、无 worker 或队列已满；通过能力条 tooltip 查看具体 `reason`（如 `NO_WORKER`、`QUEUE_FULL`）。
- **无法录音**：浏览器只允许 HTTPS 或 localhost 使用麦克风；检查麦克风权限、设备占用，或改用上传音频兜底。
- **发送消息提示繁忙/没有立即回复**：同一会话同时只允许一个活跃 turn；本地最多排队一条，跨标签页会协调。稍后重试，或等待当前回复完成。
- **语音消息失败但文字还在**：这是预期降级；TTS 失败不会回滚已完成的文字回复，可稍后重新触发朗读。
- **草稿无法发送/已过期**：草稿有 24 小时有效期，且当前回复进行中或已被发送/丢弃时不可发送；重新生成草稿。
- **AI 托管没有自动发送**：确认当前会话类型与托管状态；机器人演示托管需先发送一条消息启动，`ACTIVE` 期间触发代答，到期/轮次耗尽/接管会结束。
- **external 保存失败**：检查 Base URL 是否以 `http(s)://` 开头且未包含 `/chat/completions`，域名 host 是否已在平台 allowlist（平台管理员维护），以及是否已确认数据出境。
- **中文/其他语言朗读提示没有音色**：该语言在 TTS 目录中无可用音色或处于不可用状态；可切换消息语言或等待语音能力恢复。
- **历史会话消失**：检查是否超过保留期（默认 30 天）、是否误删（机器人会话可在 120 秒内撤销或从「最近删除」恢复）或是否切换了账号/租户（会话按租户与用户隔离）。

## 相关文档

- 对话应用协议（chat-service）
- 对话 SSE 事件协议
- 对话状态机
- 元境对话示范应用 M0 范围与验收
- 元境技术报告
- 可选应用面 App Plane
- [语音中心](./12-speech.md)
- [翻译](./13-translation.md)
- [图像生成](./14-image-generation.md)
- [平台故障排查](../ref/troubleshooting.md)
