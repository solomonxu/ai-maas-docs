# 图像生成

[简体中文](./14-image-generation.md) | [English](./14-image-generation.en.md)

> 适用角色：业务用户、算法工程师、租户操作员
> 前置条件：平台已启用 `imagegen` 服务并至少有一个在线 `imagegen-worker`；已注册并拉取可用的图像基座模型（`taskType=text-to-image`，存在可调度变体）；如需 LoRA，需有匹配基座的可用 adapter 制品
> 验证版本：当前仓库实现（`ImageGenView.vue`、`ImageGenPreview.vue`、`serving-service`、`imagegen-worker`）

## 概述

图像生成页用于提交文生图异步任务，管理队列与 worker 驻留模型，查看任务进度、过程快照、最终图、来源对照图和生成参考图，并支持收藏、重试、复用参数、固定 seed 再次生成、隐藏和删除。

任务采用「先入库排队、再派发到单个 worker 串行生成」的方式：一个 worker 同一时刻只执行一个生成任务；任务状态与队列以服务端数据库为唯一事实源，刷新或重新进入页面不会丢失任务。与「模型体验」的关系：`/playground` 的「图片生成」服务入口会复用本页面并带入服务元数据默认参数。


![图像生成](../images/user-guide/zh/image-generation.png)

*图 1：图像生成*

## 页面入口

- 左侧导航「图像生成」，或直接访问 `/imagegen`。
- 模型体验中的图片生成服务：`/playground/media-gen/imagegen`（作用相同，可返回模型体验）。
- 任务深链：`/imagegen?taskId=<taskId>` 可直接打开对应任务预览（GPU 租约任务上下文也提供深链）。
- 主要接口：`POST /api/v1/imagegen/generations`、`POST /api/v1/imagegen/generations/with-reference`、`GET /api/v1/imagegen/tasks`、`GET /api/v1/imagegen/tasks/{id}`、`GET /api/v1/imagegen/queue/status`、`GET /api/v1/imagegen/workers`、`POST /api/v1/imagegen/workers/{nodeId}/unload`。

## 操作步骤

1. 选择基模、变体与 LoRA：
   - 「选择基模」只列出有可调度图像变体的 `text-to-image` 基座模型；常用/推荐模型优先，`test/tiny-random/demo/example/mock` 等测试模型排在后面。没有可用模型时页面提供「前往基座模型」入口。
   - 「选择变体」默认选中推荐变体，展示精度、大小、单文件/目录、是否推荐；Qwen-Image 以完整 pipeline 分发时显示虚拟变体。选中卡片显示模型体积、预计峰值显存和当前 worker 是否已加载/已释放。
   - 「选择 LoRA 制品」只列出与当前基模关联且状态为 `available` 的 adapter 制品；不使用 LoRA 时该字段留空。切换基模会清空已选变体和 LoRA。
2. 按需添加参考图（可选，分两个 Tab）：
   - 「主体参考（参与生成）」：仅支持 1 张，JPEG/PNG/WebP，最大 20 MiB，可上传、拖拽或粘贴；参与模型条件生成，不代表来源对照。该能力由 `MAAS_IMAGEGEN_GENERATION_REFERENCE_ENABLED`、`MAAS_IMAGEGEN_GENERATION_REFERENCE_MODELS`（默认白名单 `Qwen/Qwen-Image-2.1`、`Qwen/Qwen-Image-2.1-Turbo`）和 worker 条件能力共同门控；不满足时页面提示原因，可一键切换至支持的模型。当前只支持单图 subject，不支持多图、权重、mask、ControlNet 或精确姿态，且显存占用显著高于纯文本生图。
   - 「来源对照（仅对比）」：可填写来源链接（最长 2048 字符）或上传对照图（JPEG/PNG/WebP，最大 20 MiB）；上传图仅用于对比，不参与生成。未上传时可稍后在预览中补传或粘贴；来源自动抓取状态可能是导入中/未导入，未导入可手动上传。
3. 填写提示词与负向提示词（均可选负向；正向提示词必填，服务端各自最长 4000 字符）。提示词支持展开编辑；提示词与负向提示词会缓存在浏览器 localStorage，刷新后保留。
4. 设置生成参数：
   - 画面比例与尺寸：常用比例 `1:1`、`3:4`、`4:3`、`9:16`、`16:9`，点击比例会填入该比例首个尺寸；也可直接输入宽度/高度，范围 512–2048、步进 8，必须为 8 的倍数。宽度或高度超过当前在线 worker 上报的 `maxResolution` 时会被禁用/拒绝；无在线 worker 时按平台上限 2048 放行，由后端排队和能力预检判定。
   - 步数：范围 1–100；快捷值按模型家族给出（SDXL 类 8/20/30/40/50，Qwen-Image-Turbo 4/6/8/12，Qwen-Image 20/25/30/40，Z-Image 6/10/15/20）。
   - CFG：范围 1–20，步进 0.5；快捷值 1/2/3/4/5/7。
   - 种子：留空表示自动；可输入整数或点击「随机」生成。
   - 采样器：非 Qwen 模型可选 `DPM++ 2M Karras`（`dpmpp-2m-karras`）、`Euler`（`euler`）、`Euler a`（`euler-a`）、`DDIM`（`ddim`）；Qwen-Image 使用只读的 `FlowMatch（固定）`。
   - 过程快照：默认关闭；开启后从约 30% 步数开始按间隔抓拍，间隔可填 1–50 步（留空自动，约 20% 步数且最多 5 步间隔），最多张数 1–30（默认 12），页面会显示预计张数；超过上限会均匀降采样并保留末尾。快照会额外占用显存，运行中可逐步查看，被全局 NSFW 拦截的快照不展示。
5. 点击「提交任务」。提交时前端生成 `Idempotency-Key`，相同键重试不会重复创建任务；提交成功后任务进入队列并回到第 1 页。队列已满（`queued` 数达到 `maxQueueLen`，默认 50）时禁止提交并返回 `IMAGEGEN_QUEUE_FULL`；无在线 worker 时任务仍可进入队列，页面提示等待 worker 上线。
6. 在顶部队列区查看队列占用、空闲/总 worker 数、驻留状态、队首等待秒数。存在加载了模型且空闲的 worker 时可点击「释放模型显存」；忙碌 worker 不允许释放，会返回 `IMAGEGEN_WORKER_BUSY`。模型释放后下次生成会重新加载。
7. 在任务区切换生命周期范围：`活跃`、`最近 7 天`（默认，含活跃任务与最近 7 天终态任务）、`全部历史`、`已隐藏`、`收藏`；可按状态筛选、切换卡片/列表视图、调整每页 10/20 条。列表/卡片展示状态、进度/等待时间、模型/参数、来源标记、失败原因、操作按钮；手动刷新有加载反馈，后台按 8 秒（有活跃任务时 2 秒）静默刷新。
8. 点击任务打开预览：顶部可在「最终结果」「过程快照」「来源图」（有对照图时）和「对比」（来源对照图与最终图并排，带分割滑块）之间切换；支持缩放、平移、上一张/下一张（跨当前筛选的全部分页）、拖动/最大化/最小化。最终结果可下载 PNG（`imagegen-<taskId>.png`）；可复制完整提示词/负向提示词、复制任务 ID、收藏/取消收藏、复用参数、固定 seed 再次生成（仅已有 seed 的任务显示，需确认并消耗生成额度）、取消任务。
9. 失败任务可点击「重试」（复制完整参数新建任务并消耗一次额度，需确认；仅未隐藏的失败任务可用）；已成功/失败/取消的终态任务可「隐藏」，隐藏后只在「已隐藏」范围显示并可「恢复」；仅失败或已取消任务可删除（单条或列表批量），删除会同步清理任务、快照与输出对象且不可恢复，审计记录保留。
10. 任务运行中可点击「取消」。`queued` 任务会直接取消；`leased/loading/running/postprocessing` 任务会记录取消意图并下发取消，worker 确认前状态显示「取消中」，取消后迟到的成功结果不会覆盖取消语义。模型加载线程不可强杀，取消可能需要等待当前加载返回。

## 字段说明

生成参数：

| 字段 | 说明 | 必填 | 默认值/范围 |
|---|---|---|---|
| 基模 | 平台已注册且有权重的图像基座模型 | 是 | 无 |
| 变体 | 可调度图像变体（或 Qwen 完整 pipeline 虚拟变体） | 是 | 推荐变体 |
| LoRA 制品 | 匹配当前基模的可用 adapter 制品 | 否 | 不使用 |
| 正向提示词 | 描述想生成的图像 | 是 | 最长 4000 字符 |
| 负向提示词 | 不希望出现的内容 | 否 | 最长 4000 字符 |
| 宽度 / 高度 | 输出尺寸，须为 8 的倍数且不超过 worker 能力 | 是 | 1024×1024；512–2048 |
| 步数 | 扩散推理步数 | 是 | 30；1–100 |
| CFG | CFG scale | 是 | 7；1–20 |
| 种子 | 固定随机种子；为空由平台生成 | 否 | 自动 |
| 采样器 | `dpmpp-2m-karras` / `euler` / `euler-a` / `ddim`；Qwen 固定 FlowMatch | 否 | `dpmpp-2m-karras` |
| 生成过程快照 | 是否抓拍中间步骤 | 否 | 关闭 |
| 快照间隔步数 | 抓拍步数间隔 | 否 | 自动；1–50 |
| 快照最多张数 | 快照数量上限 | 否 | 12；1–30 |
| 来源链接 | 来源网页或图片地址，仅用于来源对照 | 否 | 空，最长 2048 |
| 主体参考图 | 单张 subject 条件图，参与生成 | 否 | 空；≤20 MiB |
| 来源对照图 | 仅用于对比的参考图 | 否 | 空；≤20 MiB |

任务状态与结果字段：

| 字段/状态 | 说明 |
|---|---|
| `queued` | 已入库等待调度；无在线 worker 时保留等待 |
| `leased` | 已分配 worker，等待 worker ACK |
| `loading` | worker 已接受，正在加载基模/LoRA |
| `running` | 正在采样生成；显示进度、当前步/总步数、ETA |
| `postprocessing` | 正在分类/水印/上传等后处理 |
| `succeeded` | 成功，最终 PNG 已上传对象存储；必须有 `outputUri` |
| `failed` / `cancelled` | 失败或取消；可查看错误码/错误信息，失败可重试 |
| `progress` / `phase` / `currentStep` / `totalSteps` / `etaSeconds` | 进度百分比、阶段、当前步、总步数与预计剩余秒数 |
| `prompt` / `promptSummary` | 详情返回完整提示词；列表返回摘要 |
| `negativePrompt` / `seed` / `scheduler` / `cfg` | 任务参数快照 |
| `hasComparisonImage` / `comparisonStatus` | 是否有来源对照图及抓取/导入状态 |
| `hasGenerationReference` / `generationReferenceStatus` | 是否有生成参考图及状态 |
| `hiddenAt` / `favorite` / `retryOfTaskId` | 隐藏时间、收藏标记、失败重试来源任务 |
| `errorCode` / `errorMessage` | 失败原因；常见 `GPU_OOM`、`MEMORY_INSUFFICIENT`、`IMAGE_NSFW_BLOCKED`、`WORKER_RESTARTED_EXHAUSTED`、`IMAGEGEN_OUTPUT_MISSING` |

进度阶段：开始加载 5%、加载完成 20%、采样阶段 20%–85%（按 `step/totalSteps` 线性映射并上报 ETA）、生成完成 85%、分类完成 90%、水印完成 95%、输出推送完成 100%。未启用 NSFW 或水印时也会自动补齐对应阶段进度。

## 结果验证

- 提交后任务先出现在队列/任务列表，状态从 `queued` 逐步变为 `leased → loading → running → postprocessing → succeeded`。
- 成功后打开预览可看到最终图并下载 PNG；若开启快照，可在「过程快照」Tab 按步查看并标注「非最终结果」。
- 有来源对照图时可打开「来源图 / 对比」；有主体参考图的任务在详情右侧显示生成参考图。
- 失败任务显示失败原因与错误码；取消任务最终进入 `cancelled`；隐藏任务只在「已隐藏」出现；删除仅对失败/已取消任务生效。

## 常见问题

- **没有可选基模或变体**：确认基座模型已注册、拉取成功且存在 `text-to-image` 的可调度变体；未拉取或变体缺失时先到「基座模型」处理并重新扫描。
- **提示「基模变体不可调度或缺少入口地址」**：多为变体状态/入口信息不完整或资产数据缺失；联系管理员按 `docs/ref/troubleshooting.md` 检查变体 `storagePrefix`、`entryPath`、`entryDigest` 与扫描结果。
- **提交提示分辨率不支持 / 当前在线 worker 不支持该任务参数**：降低宽度/高度到 worker 上报的 `maxResolution` 以内，或等待支持对应分辨率/LoRA/采样器/条件图的 worker 上线；后端不满足时返回 `IMAGEGEN_NO_CAPABLE_WORKER`。
- **队列已满 / 任务一直排队**：队列上限默认 50（`MAAS_IMAGEGEN_QUEUE_MAX_LEN`）；`queued` 默认不会因等待超时失败（`MAAS_IMAGEGEN_QUEUE_MAX_WAIT_SECONDS=0`），worker 忙碌或离线时任务会保留，用户可手动取消。若 worker 完全离线，联系管理员检查 worker 注册与运行时。
- **失败原因是 `GPU_OOM` / `MEMORY_INSUFFICIENT`**：分别表示 GPU 显存不足或节点主机/cgroup 内存不足。先在图像生成页或 `/gpu` 释放空闲 worker 的常驻模型显存，停止同卡其他重负载任务，或换更小模型（如 SDXL）/降低分辨率与步数后重试；`MEMORY_INSUFFICIENT` 还可能是主机内存保护开启时预检失败。可参考 `docs/ref/troubleshooting.md` 中生图内存与显存章节。
- **任务失败 `IMAGE_NSFW_BLOCKED`**：平台在设置页开启了全局 NSFW 检测（`imagegen.nsfw.enabled`），分类器判定内容超阈值；如分类器未配置/不可用会 fail-closed 直接失败。联系管理员确认平台策略与阈值。
- **生成参考图上传后无法提交**：确认功能开关已开启、当前模型在白名单内、worker 上报支持条件图；当前只支持 1 张 subject 参考图，不支持多图/权重/mask/ControlNet/姿态控制。参考图会明显增加显存与耗时，请确保节点显存充足。
- **LoRA 报错 `PEFT backend is required`**：worker 镜像缺少 `peft`，需升级到包含 PEFT 的镜像；LoRA 加载失败不会静默退回基模，会直接失败。
- **任务运行很慢或被别人影响**：worker 单任务串行执行；共享 GPU 上交互任务（如翻译/推理）会登记交互 demand，imagegen 在采样步边界让出计算，单次让出上限 120 秒、900 秒窗口累计预算 180 秒（可通过 `IMAGEGEN_QOS_*` 调整），因此长任务耗时会受并发负载影响。GPU 显存不足时任务还可能等待 GPU 租约或失败。
- **模型常驻与显存释放**：模型加载后默认在空闲 180 秒后自动卸载（`IMAGEGEN_IDLE_TTL_S=180`，`0` 表示常驻）；驻留期间持有 `RESIDENCY` GPU 租约（TTL 600 秒、心跳 60 秒）并上报实际显存，模型释放时租约经对账从 `RELEASING` 到 `RELEASED` 或 `ORPHANED`。手动释放只对空闲 worker 生效。
- **worker 重启后任务状态**：任务可被自动恢复回到队列，重试次数受上限控制（默认恢复上限 3 次，耗尽后 `WORKER_RESTARTED_EXHAUSTED`）；任务尝试次数默认最多 2 次。必要时使用「重试」创建新任务。
- **状态显示「取消中」很久**：通常是 worker 正在加载模型，加载完成后会在检查点中止；若长时间未结束，可联系管理员查看 worker 日志或任务租约回收。

## 相关文档

- 图像生成任务状态机（ADR-0018）
- ImageGenWorker 运行时协议（ADR-0019）
- 图像生成进度契约
- [部署环境变量规范](../ref/deploy-env.md)
- 图像生成记录：参考图、Qwen 单图参考 E2E
- [模型体验](./16-model-playground.md)
- [平台故障排查](../ref/troubleshooting.md)
