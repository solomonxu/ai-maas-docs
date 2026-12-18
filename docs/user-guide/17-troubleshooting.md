# 常见问题

[简体中文](./17-troubleshooting.md) | [English](./17-troubleshooting.en.md)

> 适用角色：所有平台使用者；其中部署/启动类问题需转交管理员或运维
> 前置条件：能正常登录平台；如无法登录或页面整体不可访问，请先查看部署 FAQ
> 验证版本：当前仓库实现（用户手册、前端页面行为与 `../ref/troubleshooting.md`、`../ref/deployment-faq/`）

## 概述

本章按「用户侧现象」整理最常见问题的快速判断与处理入口，帮助你判断应先在页面内自查、联系租户管理员，还是转交平台运维。完整根因、命令与运维级修复步骤不在此重复，请通过各条目链接查阅：

- 平台共性问题与排障命令：[平台故障排查](../ref/troubleshooting.md)
- 部署、安装、启动、网络、依赖问题：[部署常见问题（FAQ）](../ref/deployment-faq/README.md)

## 页面入口

- 全局：右上角通知/消息、侧边栏「设置」（账户安全、主题、语言、智伴模型）、管理面板（平台/租户管理员）。
- 任务类页面：训练详情「状态事件/详细日志/检查点」、推理服务详情「错误信息/日志」、图像生成任务预览「失败原因」、压缩方案/任务详情、流水线详情「预检/阶段/日志」。
- 资源与治理：`/gpu`（资源、租约与队列、事件）、管理面板「体验审计」`/admin/model-audit`、「审计日志」。
- 用户手册（按功能章节）：用户手册。

## 操作步骤

遇到问题时按以下顺序自查，能显著减少无效排查：

1. **确认范围**：只有你/当前租户异常，还是所有用户/所有页面异常？单页异常先看该页错误提示与浏览器控制台；全站不可访问或大量 503/网络异常，优先转交管理员查看网关与后端服务（见 [部署 FAQ](../ref/deployment-faq/README.md) 与 [故障排查](../ref/troubleshooting.md)）。
2. **记录现场**：页面/路由、操作时间、操作对象 ID（任务/端点/制品/会话等）、错误码与错误信息、`traceId`（错误提示或调试台网络时间线中可见）、浏览器开发者工具中的请求状态；**不要**截取密码、Token、API Key、数据库连接串或内网敏感信息。
3. **检查前置资源状态**：基座模型是否「可用」、数据集是否「可用」、制品是否 `available` 且有评测/Model Card 门禁、推理端点是否 `running` 或 cold、图像生成是否有在线 worker 与队列空位、GPU 是否被其他任务占用、流水线预检是否 `BLOCK`。
4. **尝试页面内恢复**：点击刷新/重试；检查筛选条件是否把结果隐藏；cold 端点先「唤醒」；失败训练按状态机「重试/续跑/复活」；失败图像生成任务可「重试」；取消长时间卡住的任务前先确认能否取消。
5. **定位归属**：权限/角色/租户配置问题联系租户管理员或平台管理员；模型拉取、GPU、Worker 下线、磁盘/内存不足、部署环境变量问题联系平台运维；外部模型/API Key 问题先核对配置与连通性。
6. **转交与跟进**：按「提问前请提供」清单整理信息，附上相关文档链接与错误码；修复后按对应章节的「结果验证」确认恢复。

## 字段说明

按用户侧现象分类的快速索引：

| 现象类别 | 典型表现 | 优先处理入口 | 进一步查阅 |
|---|---|---|---|
| 登录/账号与会话 | 频繁要求重新登录、401、改密后旧会话失效、403 无权限、首次登录不能访问其他页面 | 重新登录；确认账号是否被停用/改密/角色变更；管理员检查角色权限与权限开关 | 故障排查「登录被踢/频繁要求登录」；[部署 FAQ 08 安全与访问](../ref/deployment-faq/08-security-access.md)；[快速开始](./01-getting-started.md) |
| 页面/接口整体异常 | 列表「数据加载失败」、网关 500、网络异常、页面空白 | 稍后重试；若刚重建过服务或全站异常，转交管理员检查网关与后端实例 | 故障排查 1.1/1.2；[部署 FAQ 07 运行与恢复](../ref/deployment-faq/07-runtime-recovery.md) |
| 基座模型 | 一直「已注册」、拉取失败/暂停/卡住、磁盘不足、来源不可达、Token 失效 | 「基座模型」详情/拉取任务日志、拉取前体积与目标节点磁盘提示、来源与 Token 设置 | [基座模型](./03-base-models.md)；故障排查镜像/拉取相关章节；[部署 FAQ 09 平台功能](../ref/deployment-faq/09-platform-features.md) |
| 数据集 | 导入失败、校验失败、格式不支持、训练提示「引用的数据集不可用」 | 「数据集」版本详情/预览/校验，确认 `available` 与 Alpaca/ShareGPT 字段（如 Alpaca 的 `instruction`/`input`/`output`） | [数据集](./04-datasets.md)；故障排查数据集导入章节；[部署 FAQ 09](../ref/deployment-faq/09-platform-features.md) |
| 训练 | 一直排队、CPU 训练过慢、失败/OOM、Loss 异常、节点离线、暂停/续跑失败 | 训练详情「状态事件/详细日志/检查点/产物」，检查基座与数据集可用、CPU 任务是否误用大数据集、GPU 租约是否等待 | [训练](./05-training.md)；故障排查训练/节点离线章节；[部署 FAQ 03 磁盘与资源](../ref/deployment-faq/03-disk-resources.md) |
| 制品与 Model Card | 无法晋级 `STAGING`/`PROD`、发布门禁失败、公开预检/审批卡住、文件缺失 | 制品详情「发布门禁/Model Card/评测摘要/文件列表」，按 blockers 补齐评测门禁或卡片必填字段 | [模型制品](./06-model-artifacts.md)；故障排查；[部署 FAQ 09](../ref/deployment-faq/09-platform-features.md) |
| 推理服务/模型体验 | 端点 `failed`、`cold` 请求被拒、GPU 显存不足、对话无响应、平台会话 403/42901、端点 API Key 401 | 「推理服务」详情错误信息/日志/唤醒/释放显存；`/gpu` 释放模型显存；模型体验额度与权限 | [推理与 OpenAI 接入](./07-inference-and-openai.md)、[模型体验](./16-model-playground.md)；故障排查「唤醒」「GPU 显存」「vLLM」章节；[部署 FAQ 09.4](../ref/deployment-faq/09-platform-features.md) |
| 模型评测 | 分数为 0、门禁未通过、金标集不可用、评测任务失败 | 「模型评测」任务结果、金标集格式与打分方法（`exact`/`contains`）与阈值 | [模型评测](./08-evaluation.md)；用户手册 |
| 模型压缩 | 压缩队列等待/失败、OOM/内存不足、校准集校验失败、质量门禁失败、制品清理/引用被阻止 | 压缩方案/任务详情、预检、质量中心与门禁；GPU 租约与显存；清理预览与引用检查 | [模型压缩](./09-model-compression.md)；故障排查；压缩校准集 |
| 训推流水线 | 预检 `BLOCK`、运行卡在 `QUEUED`/阶段失败、审批卡住、预算异常、模板/触发器不生效 | `/pipeline` 统一预检明细、运行详情阶段/日志、审批与成本中心 | [训推流水线](./10-pipelines.md)；[流水线预检](../ref/pipeline-preflight.md)；[流水线运维手册](../ref/pipeline-operations-runbook.md) |
| 元境对话 | 语音/图片能力不可用、会话一直「正在回复」、图片不出现、翻译/朗读失败、外部模型报错 | 会话头能力提示/重试、更新图片状态、语音中心与模型配置、检查能力探测与托管状态 | [元境对话](./11-chat.md)；故障排查「对话会话一直正在回复」「语音 worker」；用户手册 |
| 语音中心 | ASR/TTS 服务不可用、自动识别较慢或结果为空、音色不可用、历史缺失 | 语音中心能力状态与重试；检查语音服务是否已启用、音频格式/时长与语言 | [语音中心](./12-speech.md)；故障排查语音章节；[部署 FAQ 04 配置与启动](../ref/deployment-faq/04-config-startup.md) |
| 翻译 | 方向不可用、翻译慢/一直排队、出现质量可能下降、反馈失败、服务未就绪 | 翻译页路线/详情/回退链；切换直连/模式或取消后重试；联系管理员检查翻译 worker 与 GPU | [翻译](./13-translation.md)；翻译服务运行手册；故障排查 translation 章节 |
| 图像生成 | 无基模/变体、分辨率不支持、队列已满、`GPU_OOM`/`MEMORY_INSUFFICIENT`、`IMAGE_NSFW_BLOCKED`、LoRA 报错、CPU 回退 | 任务预览失败原因、页顶队列与「释放模型显存」、`/gpu` 租约与任务上下文、切换更小模型/分辨率 | [图像生成](./14-image-generation.md)；故障排查生图/内存/租约章节；[部署 FAQ 09.7](../ref/deployment-faq/09-platform-features.md) |
| 智伴助手 | 未配置模型、无法保存 API Key、403、`LLM_ERROR`、无参考来源、流式中断 | 面板齿轮/「设置 → 智伴模型」、模型连通性测试、角色权限、知识库条目 | [智伴助手](./15-assistant.md)；故障排查；[部署 FAQ 08](../ref/deployment-faq/08-security-access.md) |
| GPU 资源与租约 | 任务等待 GPU、租约 `QUEUED`、显示未纳管显存、`ORPHANED`/释放未确认、模型驻留未释放 | `/gpu?section=leases` 租约与队列、任务上下文、释放显存/取消排队/确认清理；imagegen 页释放模型显存 | GPU 资源；故障排查 GPU/租约章节；GPU Governor 生命周期 |
| 文件预览/下载 | 文件打不开、格式不支持、大文件加载慢、下载失败 | 文件预览对话框、格式支持矩阵与对象存储/权限检查 | 文件预览格式矩阵；故障排查；[部署 FAQ 05 依赖组件](../ref/deployment-faq/05-dependencies.md) |
| 部署/启动/网络（管理员/运维） | 缺少必填变量、端口冲突、容器无法启动、依赖不健康、时区/离线/多架构问题 | 按现象查阅部署 FAQ 与 Quickstart；不要在日志/提问中泄露密钥 | [部署 FAQ](../ref/deployment-faq/README.md)（含 [01 环境](../ref/deployment-faq/01-environment.md)、[02 网络与镜像源](../ref/deployment-faq/02-network-registry.md)、[04 配置与启动](../ref/deployment-faq/04-config-startup.md)、[05 依赖组件](../ref/deployment-faq/05-dependencies.md)、[06 构建与镜像](../ref/deployment-faq/06-build-images.md)、[07 运行与恢复](../ref/deployment-faq/07-runtime-recovery.md)）；[故障排查](../ref/troubleshooting.md) |

常见错误码/提示的归属：

| 错误码/提示 | 常见原因 | 处理入口 |
|---|---|---|
| `401` / `40100` 未认证 | 登录过期、Token 无效、端点 API Key 无效（视通道而定） | 平台会话重新登录；端点调用核对 `X-API-Key`；参考故障排查「登录被踢」 |
| `403` / `40300` 无权访问 | 角色权限不足（如 `assistant:call`、`inference:read`）、端点 API Key 无权访问模型 | 联系管理员在角色权限/API Key 配置中授权；[模型体验](./16-model-playground.md) |
| `42901` 模型体验额度已用完 | 平台会话/平台图片生成达到当日请求、图片、Token 或 GPU 秒额度 | 等待次日重置、管理员调整额度，或外部系统改用端点/租户推理 API Key |
| `42900` / `IMAGEGEN_QUEUE_FULL` | 图像生成队列达到上限 | 等待已有任务完成或取消排队任务；[图像生成](./14-image-generation.md) |
| `42206` / `IMAGEGEN_NO_CAPABLE_WORKER` | 在线 worker 不支持所选尺寸/LoRA/采样器/参考图 | 调整参数或等待兼容 worker 上线；联系运维检查 worker 能力 |
| `40909` / `IMAGEGEN_WORKER_BUSY` | 尝试释放正在生成任务的 worker 显存 | 等任务结束后重试释放；不要中断正常生成任务 |
| `40906` / `ARTIFACT_RELEASE_GATE_FAILED` | 制品晋级 `PROD` 缺少通过门禁的评测或完整 Model Card | 在制品详情补齐评测与 Model Card |
| `GPU_OOM` / `MEMORY_INSUFFICIENT` | GPU 显存不足或节点主机/cgroup 内存不足 | 释放常驻模型、停止重负载、降低模型/分辨率/步数；联系运维检查节点资源 |
| `MODEL_NOT_CONFIGURED` / `LLM_ERROR` | 智伴未配置模型或上游调用失败 | 在模型配置中补齐信息并测试连通性；检查上游服务 |
| `MODEL_NOT_READY` / `QUEUE_TIMEOUT`（翻译） | 翻译服务初始化中或并发排队超时 | 稍后重试/取消后重试；联系运维检查 `translation-service`/`translation-llm-worker` |

## 结果验证

- 按处理入口操作后问题现象消失：页面可加载、任务进入预期状态（如 `running`/`succeeded`）、错误提示不再出现。
- 若涉及任务处理：训练任务状态/日志持续推进或到达终态；推理端点恢复 `running` 或成功唤醒；图像生成任务回到可执行状态或成功出图；流水线阶段继续推进。
- 若涉及权限/配置：重新打开页面或重新登录后功能可用；管理员的连通性测试/审计日志显示预期结果。
- 仍未恢复时，已整理好现象、ID、错误码、`traceId` 与复现步骤，可按第 5 步提交给对应管理员/运维。

## 常见问题

- **应该先联系谁？** 单功能配置/权限问题先联系租户管理员；跨租户/平台配置（模型服务、GPU 策略、系统设置）联系平台管理员；容器、节点、数据库、对象存储、网络与部署变量问题联系平台运维。
- **如何判断是平台问题还是使用问题？** 看是否只有某个任务/参数失败：例如只有超过 worker 最大边长的图片任务失败、只有缺少门禁的制品无法晋级、只有未配置模型的助手无法回答，通常属于使用前置条件；若同页面多个无关操作同时失败或接口普遍 5xx，优先转交运维。
- **报错里有敏感信息怎么办？** 提交前删除 Token、密码、API Key、内网 IP、数据库连接串与对象存储密钥；调试台生成的脚本只包含示例变量，不要填入真实凭据后上传。
- **运维章节很多，从哪里开始？** 部署/启动问题从 [部署 FAQ README](../ref/deployment-faq/README.md) 的分类导航与错误信息索引开始；运行期共性问题从 [故障排查](../ref/troubleshooting.md) 按现象标题检索；具体功能操作回到对应用户指南章节。
- **修复后需要回滚或确认？** 涉及流水线/压缩/发布/模型切换的操作，按对应章节和 Runbook 的回滚/验证步骤处理；不要直接删除审计记录、会话或运行中的任务。

## 相关文档

- [平台故障排查（完整运维手册）](../ref/troubleshooting.md)
- [部署常见问题（FAQ）](../ref/deployment-faq/README.md)
- OpenMaas 用户手册
- [部署环境变量规范](../ref/deploy-env.md)
- [流水线运维 Runbook](../ref/pipeline-operations-runbook.md)
- 翻译服务运行手册与回滚
- 文件预览格式矩阵
- [部署时区指南](../ref/deployment-timezone.md)
