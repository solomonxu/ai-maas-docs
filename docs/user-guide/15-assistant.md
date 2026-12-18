# 智伴助手

[简体中文](./15-assistant.md) | [English](./15-assistant.en.md)

> 适用角色：登录用户、平台/租户管理员
> 前置条件：`assistant-service` 已启动且网关路由 `/api/v1/assistant/**` 可达；已在「设置 → 智伴模型」或面板齿轮中配置可用的 OpenAI 兼容模型（Base URL、API Key、模型）；如需保存 API Key，部署环境必须配置加密密钥 `MAAS_SECRET_KEY` 或 `MAAS_ASSISTANT_SECRET`
> 验证版本：当前仓库实现（`assistant-service`、`components/assistant/*`、`SettingsView`、`AdminAssistantView`）

## 概述

智伴是登录后全站可用的在线助手：右下角悬浮球展开面板，支持多轮会话、SSE 流式回复、Markdown 渲染、历史会话、复制/导出 Markdown、页面上下文感知、平台知识库检索和模型配置。

它通过 OpenAI 兼容接口调用外部或自建大模型（`POST {baseUrl}/chat/completions`），对话、消息与上下文快照落在 `assistant` schema，并按租户隔离。知识库由平台内置种子及管理员维护的条目组成；回复可附带参考来源，并在消息下方显示 Tokens 与耗时。


![智伴助手面板](../images/user-guide/zh/assistant.png)

*图 1：智伴助手面板*

## 页面入口

- 全站（登录后的主布局）右下角「智伴」悬浮球；快捷键 `Ctrl+Shift+H` 展开/收起。
- 面板顶部按钮：复制整段会话、导出 Markdown、新会话、历史会话、模型配置（齿轮）、最小化/关闭。
- 「设置 → 智伴模型」：内嵌同一套模型配置表单。
- 管理面板「智伴模型」（`/admin/assistant`，平台/租户管理员可见）：配置指定租户或系统默认（租户 0）模型并执行连通性测试。
- 镜像规约编辑器内另提供「智伴生成 / 智伴修复 / 解释 / 智伴对话」入口（复用 `assistant-service` 的规约助手与知识库），详见模型镜像相关章节。

## 操作步骤

1. 打开智伴：点击右下角悬浮球或按 `Ctrl+Shift+H`。悬浮球和面板标题栏可拖动，松手后吸附到最近边角；位置与最小化状态保存在浏览器本地。
2. 首次使用先配置模型：点击面板齿轮，或进入「设置 → 智伴模型」。填写 OpenAI 兼容的 API Base URL（默认 `https://api.deepseek.com/v1`）、API Key（首次保存必填；已有 Key 时只显示掩码，留空表示保留原 Key）、模型名（默认 `deepseek-chat`）、温度（0–2，默认 0.7）和最大 Token 数（默认 2048），点击「保存」。
3. 新建/选择会话：
   - 面板顶部「新会话」清空当前视图；发送第一条消息时才真正创建会话，会话标题由首条消息截断生成（最多 40 字符）。
   - 点击「历史会话」展开会话列表，可切换或删除（软删除）。会话列表默认加载最近 50 条，接口支持关键词与时间范围查询。
4. 输入消息并发送：`Enter` 发送，`Shift+Enter` 换行；发送中可点击停止按钮中断当前流式接收。助手回复通过 SSE 逐块显示（事件顺序 `meta → delta… → done`，异常时为 `error`），支持代码块、行内代码、粗体、链接、列表、表格的极简 Markdown 渲染，HTML 会先转义以防 XSS。
5. 页面上下文：在 GPU、推理服务、训练列表/详情、数据集、计量与配额等页面，面板会显示与当前页面相关的引导问题按钮（点击即可发送），并采集页面标识与结构化事实摘要（路由、标题、模块、动作、关键指标等）。发送时会把 `page` 与 `context` 随消息带给后端，后端保存上下文快照并把页面语境写入 system 提示（上下文 JSON 超长时截断到约 2000 字符）。
6. 知识库参考：后端按界面语言与页面模块检索知识库（先按模块+用户输入匹配，未命中则回退该模块 Top-N；最多注入 3 条，单条正文截断 400 字、总片段 2400 字），命中时在回复中显示「参考来源」标题链接（可映射到训练/推理/GPU/数据集/配额页面）。
7. 查看消息信息：助手消息显示时间、Markdown 内容、参考来源、`Tokens: prompt + completion` 与耗时；失败消息以红色错误气泡显示失败原因，并保留在会话中。
8. 复制/导出：有消息后，面板顶部可复制整段会话为 Markdown，或导出为 `assistant-<标题>-<时间>.md` 文件；导出内容包含标题、用户/智伴分段、错误信息以及助手消息的 Tokens/耗时页脚。
9. 修改/切换模型配置后无需重启会话即可生效；若平台启用了权限级拦截，调用智伴需要角色具备 `assistant:call` 权限（否则返回 403）。

## 字段说明

| 配置/字段 | 说明 | 必填 | 默认值/范围 |
|---|---|---|---|
| API Base URL | OpenAI 兼容服务地址，请求会拼接 `/chat/completions` | 是 | `https://api.deepseek.com/v1` |
| API Key | 模型服务密钥；加密保存，仅返回掩码与 `hasApiKey` | 首次必填 | 空 |
| 模型 | 传给上游的模型名 | 是 | `deepseek-chat` |
| 温度 | 采样温度 | 否 | 0.7；0–2 |
| 最大 Token 数 | 单次生成上限 | 否 | 2048；正数 |
| 配置来源 `source` | 生效配置来源：`tenant`（租户覆盖）、`system`（系统默认）、`none`（内置默认） | — | — |
| `secretConfigured` | 是否配置了加密密钥；为 `false` 时禁止保存 API Key | — | — |
| 会话 | 租户内会话，包含标题、模型快照、消息数、最后消息时间 | — | — |
| 消息角色 | `user` / `assistant` / `system` | — | — |
| 参考来源 `references` | 知识库命中条目的 `slug` 与 `title` | — | — |
| 上下文快照 | 每次携带页面上下文时保存的 `page` 与 `context_json` | — | — |

能力边界：

- 会话/消息携带最近 `maas.assistant.max-context-messages`（默认 20）条历史；发送给模型前会对历史文本中的 `api_key`、`password`、`token`、`secret`、`authorization` 等键值做脱敏（值替换为 `***`）。但页面上下文与知识库正文不会替代你自行检查，仍不要粘贴密钥等机密信息。
- SSE 超时时间约 180 秒；上游连接/读取超时或模型返回 HTTP 错误时，落库一条 `success=false` 的助手消息并返回 `LLM_ERROR`；未配置模型或 API Key 时返回 `MODEL_NOT_CONFIGURED`。
- 模型配置分辨率：先取当前租户覆盖配置，再取系统默认（`tenant_id=0`），最后回退部署内置默认；内置默认没有 API Key 时仍需配置后才能对话。
- 列表/历史：当前面板默认打开会话加载 50 条消息，接口 `GET /api/v1/assistant/conversations/{id}/messages` 支持 `beforeId` 向前加载。

## 结果验证

- 发送消息后助手气泡流式追加文本，结束后刷新会话列表；消息下方出现 Tokens 与耗时（如上游返回 usage）。
- 知识库命中时消息底部出现「参考来源」；点击对应标题可跳转到相关平台页面。
- 新建/切换/删除会话后刷新页面，历史记录仍在（租户隔离）；导出的 Markdown 文件可正常打开。
- 「设置 → 智伴模型」保存后重新打开，Base URL/模型/温度/最大 Token 保持，API Key 仅显示掩码；管理员在 `/admin/assistant` 点击「连通性测试」可看到模型名与耗时或失败原因。

## 常见问题

- **发送后提示「未配置大模型（API Key/baseUrl）」**：在面板齿轮或「设置 → 智伴模型」填写 Base URL、API Key 与模型并保存；管理员可检查系统默认（租户 0）是否已配置。
- **保存 API Key 提示未配置加密密钥**：部署环境未设置 `MAAS_SECRET_KEY`（或回退的 `MAAS_ASSISTANT_SECRET`），`secretConfigured=false`；请联系管理员配置后重启 `assistant-service`。
- **提示 `LLM_ERROR` 或请求超时**：检查 API Base URL 是否指向 OpenAI 兼容接口、模型名是否正确、上游服务网络是否可达以及 API Key 是否有效；管理员可用 `/admin/assistant` 的连通性测试定位。
- **返回 403 或无法调用**：角色未授予 `assistant:call` 且平台开启了权限级拦截；联系管理员在角色权限中勾选智伴调用权限。
- **回复没有参考来源**：知识库按当前界面语言与模块/关键词检索，语言缺失回退 `zh-CN`；问题与知识条目不匹配、条目已归档或模块过滤不命中时可能没有来源，属于正常情况。
- **知识库条目如何维护**：平台管理员可通过管理接口 `/api/v1/assistant/kb` 新建、更新、归档与查询条目（字段含 `module`、`subModule`、`slug`、`tags`、`relatedIds`、`sortNo`、`locale`、`title`、`content`），当前前端未提供独立知识库管理页面；内置种子覆盖训练、推理、GPU、数据集、配额、平台与镜像规约等主题。
- **流式输出中断**：可点击停止按钮终止本次接收后重新发送；失败消息会保留错误原因。若长时间无响应，检查网关 SSE 透传、上游模型超时与 `assistant-service` 日志。

## 相关文档

- 智伴 P0 实现规划
- 代码索引：assistant-service
- [部署环境变量规范](../ref/deploy-env.md)
- 用户手册：智伴
- [设置与账户](./02-navigation-and-account.md)
- [模型体验](./16-model-playground.md)
- [平台故障排查](../ref/troubleshooting.md)
