# 语音中心

[简体中文](./12-speech.md) | [English](./12-speech.en.md)

> 适用角色：普通业务用户；语音服务部署与模型目录治理由管理员负责
> 前置条件：App Plane 已启用 `speech`（compose profile `speech` 或 Helm `appPlane.speech.enabled=true`）；`speech-service` 与 ASR/TTS worker 健康；模型目录/音色文件已挂载
> 验证版本：基于当前仓库代码与接口核对（2026-12）

## 概述

语音中心提供文件式异步语音能力：

- **语音转写（ASR）**：录音或上传音频文件，选择语言或开启自动识别，异步转写并展示检测语言、置信度与文本；支持复制、下载、重试，并可一键带入翻译或 TTS。
- **语音合成（TTS）**：输入短文本，选择语言、音色和语速，异步合成 WAV 音频；支持播放、下载与重新合成。
- **历史记录**：仅当前用户、仅语音中心来源（`source=center`）的 30 天历史，支持筛选、播放、下载、复制、删除与清空。

语音服务由 `speech-service` 受理任务、保存任务与结果、控制额度/并发与清理，实际推理在 `speech-asr-worker`（SenseVoiceSmall GPU / Whisper CPU）与 `speech-tts-worker`（Kokoro / Piper CPU）中执行。对话应用「元境对话」的听写、语音消息和朗读也复用同一套语音服务，但标记 `source=chat`，不进入语音中心历史。


![语音中心](../images/user-guide/zh/speech.png)

*图 1：语音中心*

## 适用角色与前置条件

- **普通用户**：在语音中心使用 ASR/TTS、管理自己的历史记录与偏好。
- **管理员**：部署/启用 App Plane 的 `speech`、准备模型目录、调整额度/并发/保留期环境变量、维护语言与音色注册表、执行 ASR 质量门禁。
- **前置条件**：
  1. 启用 `speech` profile 或 Helm `appPlane.speech.enabled=true`，并设置 `MAAS_APP_SPEECH_ENABLED=true` 让服务目录聚合语音能力。
  2. 部署/挂载模型：ASR 需要 SenseVoiceSmall 模型目录（GPU 场景），自动识别/试用语言需要 faster-whisper 目录（CPU）；TTS 需要 Kokoro 缓存、Piper 音色目录（可选 open_jtalk 字典）。
  3. 浏览器录音要求 HTTPS 或 localhost 安全上下文；上传文件不超过 50MB。
  4. 账号在语音服务中按租户+用户受日额度与单用户并发租约约束。

## 页面入口

- 左侧导航「应用中心 → 语音中心」，路径 `/speech`。
- 页面顶部三个页签：`语音转写 ASR`、`语音合成 TTS`、`历史记录`。
- 相关入口：模型体验中的语音服务页（`/playground/speech/:serviceId`）、元境对话中的听写/语音消息/朗读、翻译页的文本翻译（可由 ASR 结果跳转带入）。

## 操作步骤

### 1. 语音转写（ASR）

1. 进入「语音转写 ASR」页签。页面标题旁显示 ASR 能力状态（`ASR 可用` / `ASR 评测中` / `ASR 不可用`）。
2. 录制或上传音频：
   - 支持格式：`wav`、`mp3`、`m4a`、`flac`、`ogg`、`webm`；
   - 单文件限制：不超过 5 分钟、不超过 50MB；
   - 上传后可本地预览播放、移除音频。
3. 选择语言：
   - 默认开启「自动识别语言」（`auto`），此时语言下拉禁用但仍展示可试用语言；
   - 关闭自动识别后，可在分组下拉中选择指定语言（常用、最近使用、亚洲/东南亚/南亚/欧洲/中东/其他等目录分组）；最近使用的语言会记忆（最多 3 个）；
   - 标记「试用」或 `degraded` 的语言也可提交，但结果会标记「试用 · 建议校对」；部分未在目录/质量门禁内的语言可能被隐藏。
4. 上传后页面会调用语言预探测（`POST /api/v1/speech/asr/detect`）展示检测语言与置信度；探测只上传临时对象并立即删除，不创建任务、不占历史、不计额度，失败仅为软提示。
5. 点击「开始自动转写」或「开始转写」提交任务；处理中可点击「停止转写」取消。任务状态为 `queued`/`running`/`succeeded`/`failed`/`cancelled`。
6. 在「转写结果 ASR」卡片查看：
   - 检测语言与置信度、转写文本；
   - 复制、下载文本；
   - 「下一步建议」：翻译为目标语言（跳转翻译页，需用户点击）或带入 TTS（仅预填，不自动合成）；
   - 失败时保留音频可「重试」；遇到 `ASR_NO_SPEECH` 可使用「自动识别重试」或「换语言」；
   - 历史/任务详情中可展开「任务详情」查看任务元数据。

### 2. 语音合成（TTS）

1. 进入「语音合成 TTS」页签。标题旁显示 TTS 能力状态（`TTS 可用` / `TTS 评测中` / `TTS 不可用`）。
2. 输入待合成文本：必填，长度 1–200 字（按字符计）；页面右上角提供「清空」。
3. 选择语言：
   - 默认开启「自动识别」文本语言（复用翻译服务 `/detect`，仅高置信度且 TTS 支持的语言才切换；低置信度保持手动选择，不支持的语言阻断合成并提示）；
   - 也可手动选择语言，页面按语言分组展示并记忆最近使用与每语言音色。
4. 选择音色：从当前语言可用音色中选择；若该语言或音色处于评测/候选状态会提示「评测阶段，建议试听或校对」，非商用音色会提示「仅限评测或取得授权后使用」。
5. 调整语速：滑块范围 `0.7–1.3`，步长 `0.1`，默认 `1.0`；可点「重置」恢复 `1.0`。
6. 点击「合成语音」提交；合成中可「停止合成」取消。成功后可在「合成结果」卡片播放、下载 WAV、重新合成；结果卡下方可展开「任务详情」。

### 3. 查看与管理历史记录

1. 进入「历史记录」页签，页面提示「保留 30 天 · 仅本人可见」。
2. 支持按类型（全部 / 转写 / 合成）和状态（排队中 / 处理中 / 已完成 / 失败 / 已取消 / 已过期）筛选与分页；列表显示任务状态、时间、语音参数、原文/转写文本、音频时长与操作。
3. 操作：
   - ASR：复制、下载转写文本；
   - TTS：播放、下载音频、复制原文（原文加密保存；若服务端未配置加密密钥 `MAAS_SECRET_KEY`，历史可能不展示原文，界面提示「原文不可用（未配置加密密钥）」）；
   - 单条删除、清空全部：确认后立即从历史中移除（逻辑删除）并删除 MinIO 输入/输出对象，不可恢复。
4. 仅 `source=center` 的记录出现在历史中；来自对话应用的 `source=chat` 任务不会出现在此处，且默认 24 小时过期清理。

### 4. 语言目录与能力状态

1. 共享语言目录 `shared/languages.json` 是跨 TTS/ASR/翻译的语言身份唯一事实源，定义 `code`、`aliases`、`nativeName`/`englishName`、`group`（`common/asian/southeast_asian/south_asian/european/middle_east/other`）、`order` 与 `capabilities`（`tts/asr/translation`）。
2. 当前 P0 目录并集 49 种：TTS 46 种、ASR 41 种（不含 `auto`）、翻译 48 种（翻译缺口 `yue`；ASR 相对 TTS 缺口 `cy/et/eu/kk/ku/lv`）。服务状态、引擎、音色、模型与许可证仍由各自注册表管理：
   - ASR 目录：`asr-languages.json`（`serviceId`、`language`、`engine`、`status`、`maxAudioSeconds`、`group`、`order`、`aliases` 等）；
   - TTS 目录：`tts-voices.json`（语言服务、音色 `voiceId`、引擎、状态、许可证 `commercialUse`、默认音色等）。
3. 服务状态：
   - `ready`：正式可用（当前 ASR 的 `zh-CN`/`en` 与首批主要 TTS 语言）；
   - `degraded`：评测/试用中（例如 ASR 的 `ja/ko/yue/auto` 以及多批扩展试用语言），界面标记「试用/评测中」，结果需校对；
   - `unavailable`：当前不可用。
4. 引擎路由：ASR 的显式 `zh-CN`/`en`/`ja`/`ko`/`yue` 走 SenseVoiceSmall（GPU）；`auto` 与其他试用显式语言走 faster-whisper（CPU）。`auto` 首次结果为空时会关闭 VAD 再试一次，显式语言结果为空会再用 Whisper `auto` 兜底一次；最终仍为空返回 `ASR_NO_SPEECH`。TTS 中文使用 Kokoro，其余主要使用 Piper（含按需启用且遵循许可证的非商用音色）。

### 5. 管理员：启用、额度与质量门禁

1. **启用/停用**：Compose 使用 `docker compose --profile speech up -d`；停止时 `docker compose --profile speech stop speech-service speech-asr-worker speech-tts-worker`，默认保留数据。Helm 使用 `--set appPlane.speech.enabled=true`。未启用时不注册网关语音路由、不展示语音服务目录入口。
2. **关键配置**：
   - 文件大小与保留：`SPEECH_MAX_INPUT_BYTES`（默认 52428800）、`SPEECH_RESULT_TTL_HOURS`（默认 720，即 30 天）、`SPEECH_CHAT_RESULT_TTL_HOURS`（默认 24）；
   - 音频秒数额度：`SPEECH_DAILY_AUDIO_SECONDS`（默认 3600，按租户+用户+自然日统计；值 ≤0 不限制）；
   - 并发租约：`SPEECH_ASR_LEASE_SECONDS`（默认 300）、`SPEECH_TTS_LEASE_SECONDS`（默认 600）；
   - 清理：`SpeechJobCleanupScheduler` 每 10 分钟扫描过期终态任务并删除对象、将状态置为 `expired`；
   - ASR worker 空闲卸载、超时与并发：`SPEECH_ASR_IDLE_UNLOAD_SECONDS`、`SPEECH_ASR_JOB_TIMEOUT_SECONDS`、`SPEECH_ASR_MAX_CONCURRENT_JOBS`、Whisper 挂载路径等。
3. **GPU 与 QoS**：GPU 模式 ASR worker 启用租约时持有进程级 `WORKER_BASE` 基础租约（默认约 512MiB 配置）与 SenseVoice `RESIDENCY` 模型驻留租约（默认约 2048MiB 配置），按心跳续租并在空闲/退出时释放；模型加载与 SenseVoice 转写期间登记 `INTERACTIVE` 交互 demand（`SPEECH_ASR_GPU_QOS_ENABLED`、`SPEECH_ASR_GPU_QOS_URI`、`SPEECH_ASR_GPU_QOS_TTL_S`、`SPEECH_ASR_GPU_QOS_PRIORITY`、`SPEECH_ASR_GPU_QOS_DEADLINE_MS`），用于在 GPU 共享时优先保障交互语音。Whisper CPU 路径不登记 GPU 租约，避免与 GPU 任务争抢。TTS worker 为 CPU 资源。
4. **ASR 质量门禁**：合成音频（Batch 1/2/3）只用于初筛，不能直接提升 `ready`；未完成真人/噪声/术语样本回归前不新增 ASR 语言、不把 `degraded` 改 `ready`。每种语言至少 10–20 条样本，覆盖真人、噪声与专业术语，记录 CER/WER、检测准确率、失败率与 p50/p95。回归与门禁命令：

```bash
python3 deploy/scripts/asr-quality-regression.py \
  --fixture quality/asr-cases.json --out /tmp/asr-quality.json

# trial 准入
python3 deploy/scripts/check-asr-quality-gate.py \
  --report /tmp/asr-quality.json \
  --min-samples 10 --min-language-accuracy 0.8 \
  --max-cer 0.25 --max-wer 0.35 --max-failure-rate 0.1

# ready 升级（更严格，且需人工抽检 20%）
python3 deploy/scripts/check-asr-quality-gate.py \
  --report /tmp/asr-quality.json \
  --min-samples 20 --min-language-accuracy 0.95 \
  --max-cer 0.15 --max-wer 0.25 --max-failure-rate 0.05
```

## 字段与参数说明

### 提交参数

| 场景 | 字段 | 说明 | 必填 | 默认/约束 |
|---|---|---|---|---|
| ASR | `file` | 音频文件 | 是 | `wav/mp3/m4a/flac/ogg/webm`，≤5 分钟、≤50MB |
| ASR | `language` | 语言代码或别名 | 否 | 默认 `auto`；支持别名归一化（如 `zh-CN`、`ja-JP`、`yue`、`auto`），不支持返回 400 |
| ASR | `idempotencyKey` | 幂等键 | 否 | 同用户同键返回已有任务 |
| ASR | `source` | 任务来源 | 否 | 默认 `center`；仅支持 `center`/`chat` |
| TTS | `text` | 待合成文本 | 是 | 1–200 字 |
| TTS | `voiceId` | 音色 ID | 否 | 空时使用默认中文音色；不支持的音色返回 400 |
| TTS | `speed` | 语速 | 否 | 默认 `1.0`，范围 `0.7–1.3` |
| TTS | `idempotencyKey` / `source` | 幂等键与来源 | 否 | 同上 |

### 任务响应与状态

| 字段 | 说明 |
|---|---|
| `jobId` / `mode` | 任务 ID；模式 `asr` 或 `tts` |
| `status` | `queued`、`running`、`succeeded`、`failed`、`cancelled`、`expired` |
| `progress` / `queuePosition` | 进度（排队 0、运行 50、终态 100）与队列位置 |
| `voiceId` | TTS 使用的音色 ID |
| `input.bytes` / `input.durationMs` | 输入大小与时长（ASR 或 TTS 输入信息） |
| `result.transcript` | ASR 转写文本 |
| `result.detectedLanguage` / `detectedLanguageProbability` | ASR 检测语言与置信度（概率） |
| `result.text` | TTS 原文（历史/详情按权限解密返回） |
| `result.audioSeconds` | 实际音频秒数（TTS 输出或 ASR 输入） |
| `artifact` | TTS 产物：`artifactId`、`format`（`wav`）、`contentType`（`audio/wav`）、`sampleRate`、`durationMs`、`bytes`、`synthetic`、`expiresAt` |
| `error.code` / `error.message` | 失败错误码与说明，例如 `ASR_NO_SPEECH`、`LEASE_EXPIRED` |
| `createdAt` / `finishedAt` / `expiresAt` | 创建、结束与过期时间 |

### 额度、并发与清理规则

| 规则 | 说明 |
|---|---|
| 日音频秒数额度 | Redis key `maas:console:usage:{tenant}:{user}:{date}` 的 `audio_second` 字段；默认每用户每日 3600 秒；跨用户不共享 |
| TTS 预占/结算 | 提交时按 `ceil(chars/3)+5` 预占，成功后按实际音频秒数多退少补；失败/取消全额退款 |
| ASR 结算 | 提交不预占，成功后按 worker 返回实际时长计入；失败/取消不计费 |
| 单用户并发 | Redis `maas:speech:lease:{tenant}:{user}` 值为 jobId；ASR 默认 300 秒、TTS 默认 600 秒 TTL；同一用户同时仅允许一个语音任务，冲突返回 `SPEECH_BUSY` |
| 超限错误 | 额度不足返回 `MODEL_SERVICE_QUOTA_EXCEEDED`（HTTP 429） |
| 任务回收 | 运行中租约过期由 reaper 回收为 `failed/LEASE_EXPIRED`，取消 worker、删除对象、退款并释放租约 |
| TTL 与过期 | 语音中心任务结果默认 720 小时（30 天）；对话 `source=chat` 任务默认 24 小时；每 10 分钟清理过期终态任务并将状态置 `expired`，过期音频不可下载 |

## 结果验证

1. ASR：上传音频后左侧显示音频预览与时长/大小；点击开始转写后右侧结果卡显示转写文本、检测语言与置信度；复制/下载可用，失败时可重试或看到明确错误码。
2. TTS：合成成功后生成可播放 WAV；下载得到的文件名包含语言、音色与日期；历史页可播放/下载并显示时长与大小。
3. 语言与能力：顶部 ASR/TTS 状态徽标与实际可用性一致；语言下拉按分组展示且包含「试用」标记；`auto` 自动识别可返回检测语言。
4. 历史：仅显示当前用户的 `source=center` 记录；筛选/分页正常；单条删除或清空后记录与音频均不可再访问。
5. 治理：超过日额度返回 429 配额错误；同一用户连续提交两个任务第二个返回 `SPEECH_BUSY`；超过保留期任务在历史中变为不可见/不可下载。
6. 部署：`docker compose --profile speech up -d` 后 `speech-service` 健康，ASR/TTS worker `/readyz` 通过；关闭 speech 后 Core 其他功能不受影响。

## 常见问题

- **语音中心显示「ASR/TTS 不可用」**：检查 `speech` profile 是否启动、`MAAS_APP_SPEECH_ENABLED` 是否为 true、worker `/readyz` 是否通过，以及模型目录（SenseVoice、faster-whisper、Kokoro、Piper）是否已挂载。
- **ASR 返回 `ASR_NO_SPEECH`**：音频静音或过短未能识别文本；可点击「自动识别重试」或「换语言」，或更换带清晰人声的音频。
- **自动识别很慢或失败**：`auto` 使用 CPU faster-whisper，短音频通常 1–3 秒但负载高时较慢；确认 Whisper 模型目录已挂载。需要明确语言且追求速度时，可关闭自动识别并选择正式语言（中文/英语走 SenseVoice）。
- **某语言显示「试用」或结果需要校对**：该语言为 `degraded` 评测阶段，尚未通过 ready 质量门禁；正式内容建议校对或改用中文/英语。`bn/te` 等未通过验证的语言已从可选入口隐藏。
- **提示「今日语音额度不足」**：达到用户当日音频秒数额度（默认 3600 秒，`SPEECH_DAILY_AUDIO_SECONDS` 可调）；等待次日或由管理员调整配置。TTS 失败/取消会退款，但预占在结算前会影响可用余量。
- **提示 `SPEECH_BUSY`**：同一账号同时只允许一个语音任务；等待当前任务完成、取消，或等租约过期回收后重试。
- **合成提示文本过长/语速不合法**：TTS 文本上限 200 字，语速必须在 `0.7–1.3`。
- **历史里看不到刚才的语音**：语音中心历史只显示 `source=center` 且仅本人；来自「元境对话」的语音任务为 `source=chat`，保留 24 小时且不在语音中心历史中。另外超过保留期或已过期状态不会显示在历史列表。
- **历史 TTS 原文显示「原文不可用」**：服务端未配置 `MAAS_SECRET_KEY`，历史无法解密原文；配置后新任务可正常展示。
- **下载音频 404/过期**：任务或产物超过 TTL 已被清理/置为 `expired`；重新合成或重新转写。
- **浏览器无法录音**：使用 HTTPS 或 `http://localhost` 访问并允许麦克风权限；也可改用上传文件。

## 相关文档

- 共享语言目录与校验
- ASR 质量门禁
- Speech 内部契约
- TTS 引擎可插拔契约
- SpeechClient Phase 1 设计
- 可选应用面 App Plane
- 语音中心、历史与对话语音增强记录
- ASR 多语言支持记录
- ASR 收尾冻结与质量门禁记录
- [元境对话](./11-chat.md)
- [模型体验](./16-model-playground.md)
- [平台故障排查](../ref/troubleshooting.md)
