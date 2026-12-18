# GPU 治理

[简体中文](./04-gpu-governance.md) | [English](./04-gpu-governance.en.md)

> 适用对象：平台管理员、租户管理员与 GPU 运维人员
> 前置条件：已部署 `scheduler-service` 与 GPU 采集链路；节点/gpu-agent 已上报 GPU 快照；访问 `gpu` 模块相关接口与页面；告警外发时已配置对应 webhook/wecom/email 渠道
> 风险级别：高（策略变更、释放显存、取消排队、孤儿确认、终止进程、break-glass 与告警规则变更）
> 验证版本：基于当前仓库代码与治理文档核对（2026-12-15）

## 概述

GPU 治理由前端 `/gpu` 页面（资源 / 租约 / 事件三个 Tab）、管理面板「GPU 策略」页（`/admin/policies`）与 `scheduler-service` 提供。核心资源语义分为三层：

- **`gpu_lease`（租约）**：显存预算准入与所有权记录，支持 `TASK`（任务结束即释放）、`RESIDENCY`（模型驻留期间持有）与 `WORKER_BASE`（基础进程预留）；状态包括 `QUEUED`、`RESERVED`、`RUNNING`、`RELEASING`、`ORPHANED`、`RELEASED`、`CANCELLED`、`EXPIRED`。
- **`gpu_allocation`（分配/观测）**：实际任务/进程占用证据，用于展示任务上下文、实际显存与释放事件；不再作为第二套任务状态。
- **`gpu_device`（物理卡）**：由 gpu-agent 上报卡级实际 `used/free`、利用率、温度、功率、容器/PID 快照与设备级未纳管基线。

页面还可以看到「实际占用」「显存预算」「未纳管显存」三个口径：预算来自活跃租约，实际来自卡级上报与 worker/任务上下文，未纳管为实际已用减去活跃租约预算、设备基线与已知驻留后的差额（只告警，不自动杀进程）。

**QoS 与故障域边界**：租约是显存硬约束；交互 demand（`/internal/gpu/qos/demands`）是软信号，可驱动批任务在安全点让出或影响准入，不授予显存，当前 GPU 页面未提供独立 demand 面板。ROCm 无 MIG，不做 GPU 硬切片；单卡同时只运行一个训练/评估任务，在线推理/图像/翻译通过租约共享显存与准入。调度器当前不做多副本 HA，故障时新任务默认 fail-closed（break-glass 仅限静态预留预算且仍校验实际 free）。


![GPU 治理总览](../images/admin-guide/zh/gpu-governance.png)

*图 1：GPU 治理总览*

## 入口

- 前端导航：**基础设施 → GPU 治理** `/gpu?section=resources|leases|events`；旧路由 `/gpu/allocations` 重定向到 `/gpu?section=leases`，`/gpu/events` 重定向到 `/gpu?section=events`。
- 「资源」Tab：集群 GPU 卡片、治理观测、运行时驻留、设备详情悬浮面板（实时/趋势/进程）、空闲卸载策略弹窗、GPU 告警弹窗、break-glass 弹窗。
- 「租约」Tab：活跃租约/队列、未纳管占用、最近结束；租约详情抽屉（概览/时间线/进程证据）。
- 「事件」Tab：按操作聚合事件、原始事件审计、事件详情面板、导出原始事件 CSV。
- 管理面板：`/admin/policies`（GPU 策略，代理调度器 `/api/v1/gpu-policies`）。
- 主要接口：
  - 集群/设备：`GET /api/v1/gpus`、`GET /api/v1/gpus/latest`、`GET /api/v1/gpus/{nodeId}/{deviceIndex}`、`GET /api/v1/gpus/{nodeId}/{deviceIndex}/metrics`、`GET /api/v1/gpus/metrics-summary`
  - 使用/未纳管：`GET /api/v1/gpu-usage`、`GET /api/v1/gpu-usage/unmanaged`、`PUT /api/v1/gpu-devices/{nodeId}/{deviceIndex}/unmanaged-allowance`
  - 租约：`GET /api/v1/gpu-leases`、`GET /api/v1/gpu-leases/page`、`GET /api/v1/gpu-leases/{id}`、`GET /api/v1/gpu-leases/{id}/timeline`、`POST /api/v1/gpu-leases/{id}/cancel`、`POST /api/v1/gpu-leases/{id}/ack`、`POST /api/v1/gpu-leases/ack-orphans`
  - 分配/事件：`GET /api/v1/gpu-allocations`、`POST /api/v1/gpu-allocations/{id}/release`、`GET /api/v1/gpu-events`、`GET /api/v1/gpu-events/groups`、`GET /api/v1/gpu-observability`
  - 策略：`GET /api/v1/gpu-policies`、`GET/PUT /api/v1/gpu-policies/{scope}`
  - 告警：`GET/POST /api/v1/gpu-alert-rules`、`PUT/DELETE /api/v1/gpu-alert-rules/{id}`、`GET /api/v1/gpu-alert-events`
  - break-glass：`GET/POST/DELETE /api/v1/gpu-break-glass`
  - 进程终止：`POST /api/v1/gpu/kill-process`

## 操作步骤

### 1. 查看资源视图与单卡详情

1. 进入「GPU 治理 → 资源」。顶部展示在线节点/总数与在线 GPU 数、实际显存占用、活跃租约（含排队/释放中/需确认摘要）、需处理数量；顶部按钮提供全局空闲卸载策略、GPU 告警（带 firing 数量徽标）与 Break-glass。
2. 点击「治理观测」展开近 24 小时观测：租约健康（排队/已分配/运行/释放确认中/需确认及总数）、模型文件缓存命中率（worker 累计 hit/miss，不是 GPU 显存或 KV 缓存；无样本显示 `—`）、运行时卸载（空闲/Guard 与 worker 数）、异常（释放差异与未纳管）。
3. 工具栏支持按节点名/ID 搜索、在线/离线筛选、厂商筛选、按利用率/显存%/温度/默认排序、趋势范围 5m/15m/30m/60m。
4. 节点卡按在线/离线分组：在线节点展示每张 GPU 卡的状态标签（如使用中/空闲/未加载/离线/已休眠 `cold`）、利用率与显存短趋势、显存 `used/total`、已分配预算与活跃租约数、孤儿预算/未纳管提示、任务摘要（最多 3 条，支持复制任务 ID）；离线节点折叠展示。
5. 点击卡片「详情」打开单卡悬浮面板：
   - **实时**：厂商/架构、利用率、温度、功率、显存、状态、未纳管基线与「管理基线」、占用容器/任务表（容器、运行时、任务、PID、显存）；每 10 秒静默刷新，数据超过 60 秒提示可能过期。
   - **趋势**：5m/1h/24h 时间范围，展示利用率/显存% 与温度/功率曲线（温度参考线 85℃）。
   - **进程**：按容器列出 PID 与显存，可「终止」该容器占用进程（发送 `TERM`，二次确认）。
6. 终止进程要求 `gpu:kill` 权限，后端仅允许终止属于该 `(nodeId, deviceIndex)` 当前运行分配/设备上报的 PID，拒绝 `pid<=1`；全局开关 `maas.gpu.kill.enabled`（默认 `true`）可关闭，操作写 `gpu_event(type=kill)` 审计。

### 2. 释放运行时驻留显存

1. 当 imagegen-worker 已加载模型时，资源页显示「运行时驻留」区块：每个 worker 展示节点、模型、忙碌/空闲、驻留/峰值显存、最近使用、空闲回收 TTL、空闲倒计时、对应驻留租约状态与预算；busy 时禁用释放并提示「任务运行中，暂不可释放」。
2. 点击单个 worker「释放驻留显存」或「释放所有空闲驻留」，确认后调用 imagegen unload 接口并等待最多约 30 秒确认卸载；结果展示释放前后集群实际显存与驻留显存对比，未确认时明确提示。
3. 该动作是卸载模型/释放显存，不等同于租约状态确认；租约闭环由运行时上报 `resident_unloaded` 或释放对账完成。相关策略与实现见 ADR-0021。

### 3. 管理租约、队列与未纳管

1. 进入「GPU 治理 → 租约」。顶部卡片：活跃租约（含基础预留）、排队中、需处理（释放确认中/需确认）、未纳管；点击卡片可快速筛选。下方视图分为「租约与队列」「未纳管占用」「最近结束」。
2. 租约列表筛选状态：活跃/队列（`ACTIVE`）、`QUEUED`、`RESERVED`、`RUNNING`、`RELEASING`、`ORPHANED`、`RELEASED`；支持服务端搜索任务、Worker、节点、容器、PID 与任务上下文标题；列设置可显示/隐藏设备占用、资源代价、运行/心跳列。
3. 表格字段包括状态（附原因副文案，如释放未确认/等待对账/任务结束·模型驻留）、任务（标题/副标题/阶段与进度，超过 2 分钟未更新标 stale）、节点/GPU（主机名 + 完整节点 ID 可复制）、显存预算、实际占用/使用率（来源为任务上报/分配上报/未上报/不适用）、设备占用、资源代价（预算/实际 GiB·h，仅观察非计费）、已运行/心跳（心跳超过 2 分钟高亮）、结束时间（历史页）。
4. `WORKER_BASE` 基础租约按节点+卡聚合为「基础进程预留」，展示 worker 数/预算合计/设备实际，任务实际标注「不适用」；展开可看各 worker 预算、状态与心跳。
5. 可用操作：
   - `QUEUED` 租约可「取消排队」，只取消未开始的准入，不影响已运行任务。
   - `ORPHANED` 租约可「标记已释放」（单条或批量），必须填写原因并二次确认；**只更新租约状态为 `RELEASED` 并写 `lease_ack` 审计，不终止进程**。
   - 点击任务或「详情」打开右侧抽屉：概览（任务、Worker、运行时、类型、节点/GPU、预算/实际/设备占用、释放观测与基线、优先级、PID、容器、最近对账等）、任务上下文（提示词可折叠、进度、耗时与资源消耗、打开任务详情）、进程证据、时间线（`requested → queued → promoted → reserved → load_started → loaded → release_requested → released` 等，含证据）。
6. 「未纳管占用」列出无租约容器（`NO_LEASE`）、未知 PID（`UNKNOWN_PID`）、仅总量差（`NO_CONTAINER`）与已知驻留（`KNOWN_RESIDENT` / `RESIDENT_UNLEASED`，如未接入租约的 imagegen 过渡态），可点击「查看设备」打开单卡面板或设置基线。
7. 释放确认流程：worker 请求释放后租约进入 `RELEASING`，调度器按释放基线对账实际显存下降达到阈值（默认 256 MiB）后置 `RELEASED`；超时（imagegen 60s、translation/默认 120s）仍未确认置 `ORPHANED`。重连/心跳失联超过阈值也会标记孤儿。运行时上报 `resident_unloaded` 带 `leaseId` 时可直接闭环为 `RELEASED`。若同任务/同 worker 出现更新活跃租约，`GPU_ORPHAN_SUPERSEDE_ENABLED`（默认 `true`）可自动闭环旧孤儿；`GPU_ORPHAN_AUTO_ACK_ENABLED`（默认 `false`）可按超龄阈值自动标记已释放。

### 4. 查看调度事件

1. 进入「GPU 治理 → 事件」。默认按一次操作聚合（同一 lease/correlation/task/worker 30 秒窗口合并，一次卸载可收敛为一行「模型已卸载」）；可切换「原始」查看全部原始事件。
2. 工具栏支持对象/Worker/节点/模型搜索（300ms 防抖）、事件类型筛选（分配、释放、空闲卸载、空闲超时卸载、唤醒、手动释放、Guard 卸载、缓存淘汰、释放差异、模型开始驻留、模型已卸载、租约生命周期、离线）、时间范围（24h/7d/30d/90d/全部）、当前/归档事件、重置与「导出原始事件 CSV」（最多 5000 条）。
3. 列表展示事件/阶段、对象（按 taskId 前缀识别图像生成/训练/压缩/推理/翻译驻留/基础进程预留等）、节点/GPU、显存证据（驻留/峰值/观察/实际下降/基线/预算）、原因/来源与时间。
4. 点击「详情」打开事件详情面板，查看关联对象、显存证据、原始 `detail` JSON、复制事件 ID、查看对应租约，并支持跨页上一条/下一条。

### 5. 配置 GPU 策略

1. 在资源页顶部点击「GPU 空闲卸载策略（全局）」：可配置空闲卸载阈值 `idleTtlSeconds`（秒，`0`=禁用）、「请求到达自动唤醒」`wakeOnRequest`（默认关闭）、「并发冷启动上限」`maxConcurrentWakeups`（默认 2，最小 1）；保存后对新下发/重新唤醒端点生效，页面提示随服务重启生效。
2. 在「管理面板 → GPU 策略」可管理更细作用域：
   - `scope`：`global` / `runtime` / `endpoint`；非 global 时可填 `scopeKey`（如 `model-server` 或运行时/端点键）；
   - 平台管理员可填租户 ID，租户管理员自动限本租户；
   - 字段还包括「允许释放训练显存」`unfreeTraining`（默认关闭）。
3. 生效优先级：`endpoint` 精确（未命中时回退 `runtime`）→ `runtime` → `global` → 内置默认（`idleTtl=0`、`wakeOnRequest=false`、`maxConcurrentWakeups=2`、`unfreeTraining=false`）。
4. 训练任务手动释放受 `unfreeTraining` 保护：未开启时 `POST /api/v1/gpu-allocations/{id}/release` 会被拒绝；`manual_release` 释放失败重试后记录 `manual-unconfirmed` 并写事件。

### 6. 管理 GPU 告警

1. 点击资源页「GPU 告警」打开可最小化悬浮面板，包含「规则」「事件」两个页签。
2. 新增/编辑规则字段：名称、指标、比较符（`>`、`>=`、`<`、`<=`）、阈值、持续秒数（默认 60）、级别（`info` / `warning` / `critical`）、渠道（`webhook` / `wecom` / `email`）、目标（URL 或逗号分隔邮箱）、范围（`all` / `node` / `device`）、节点 ID、卡序号、启用开关。
3. 当前页面可选指标：`temp_c`、`util_percent`、`memory_utilization`、`power_w`、`vram_used_bytes`、`idle_unload_count`、`cache_eviction_count`、`guard_unload_count`、`observed_mismatch_count`、`known_resident_count`；其中空闲卸载/缓存淘汰属于正常运维指标，页面标注不建议用于告警。后端白名单还支持 `lease_timeout_count`、`orphaned_count`（当前 UI 下拉未列出，可经 API 配置）。
4. 触发语义为「持续满足」：在 `durationSeconds` 窗口内的原始样本全部满足比较条件才触发；窗口内不再满足则关闭为 `resolved`。规则停用或删除会自动将仍在 firing 的事件置为 `resolved`。
5. 事件页签可按全部/`firing`/`resolved` 筛选，查看状态、级别、节点/GPU、指标、值、信息与时间。邮件标题/正文支持环境标识、结构化上下文、显式深链与恢复通知，相关变量：`MAAS_WEB_BASE_URL`（必须填前端地址而非 18080）、`MAAS_GPU_RUNBOOK_URL`、`MAAS_ENV_LABEL`。
6. 已知驻留默认规则 `910005`（`known_resident_count > 0` 持续 300 秒 warning）需在新环境通过告警页或 `PUT /api/v1/gpu-alert-rules/910005` 配置 `channel/target`。审计摘要默认关闭，可用 `GPU_AUDIT_REPORT_ENABLED`、`GPU_AUDIT_REPORT_CRON`、`GPU_AUDIT_REPORT_CHANNEL`、`GPU_AUDIT_REPORT_TARGET` 开启，事件明细通过事件页导出 CSV。当前未实现告警静默窗口/维护期与按 severity 路由。

### 7. 使用 Break-glass

1. 点击资源页顶部「Break-glass」，填写原因、静态预算（MiB，范围 1 至 `GPU_BREAK_GLASS_MAX_BUDGET_MB` 默认 8192，页面步进 512，默认 4096）与有效时长（5/10/15 分钟，后端最多 15 分钟），点击「开启窗口」。
2. 窗口生效时展示操作者、原因、已用/静态预算与剩余时间；可「提前关闭」。窗口内新租约只允许使用静态预留预算，仍校验卡实际 free；开启/关闭写 `gpu_event` 审计（`break_glass_open`/`break_glass_close`）。同一租户开启新窗口会自动关闭旧窗口。

### 8. 设置设备级未纳管基线与 QoS 观测

1. 在单卡详情「实时」页点击「管理基线」，填写基线（MiB，`0` 清除）与原因；设置后刷新 usage，写 `device_allowance` 审计事件。基线仅用于管理员确认的 iGPU/系统保留，不会隐藏容器级未纳管进程。
2. 交互 QoS：translation/imagegen 等交互路径登记 demand 并心跳，imagegen/训练等在安全点让出；demand 不扣显存、不做准入、不能替代租约。当前仅在内部接口与任务上下文中体现，GPU 页面无独立 QoS 页签。
3. GPU workload 运维守卫：新增 GPU 服务必须登记并接入 `GpuLeaseClient`，可执行：
   ```bash
   bash deploy/scripts/check-gpu-workloads.sh
   ```

## 字段与权限

| 字段/状态 | 说明 | 默认/取值 | 风险 |
|---|---|---|---|
| 租约状态 `state` | 预算准入生命周期 | `QUEUED/RESERVED/RUNNING/RELEASING/ORPHANED/RELEASED/CANCELLED/EXPIRED` | 取消仅 `QUEUED`；确认仅 `ORPHANED` 且不杀进程 |
| `leaseType` / `leaseKind` | 租约语义 | `TASK` / `RESIDENCY` / `WORKER_BASE` | 基础预留代表准入预算，不是任务实际占用 |
| `requiredMb` / `actualMb` / `deviceUsedMb` | 预算/实际/设备占用 | 依租约与上报 | 未上报显示「未上报」，不按 0 处理 |
| `reason` | 释放原因（`manual`、`manual-unconfirmed`、`idle_ttl`、`not_reported` 等） | 由运行时/调度器写入 | 影响冷状态识别与事件审计 |
| 未纳管原因 | `NO_LEASE` / `UNKNOWN_PID` / `NO_CONTAINER` / `KNOWN_RESIDENT` | 由 usage 计算 | 只告警，不自动终止进程 |
| `idleTtlSeconds` | 空闲卸载阈值（秒） | `0`（禁用） | 调短会增加冷启动；过小可能影响体验 |
| `wakeOnRequest` / `maxConcurrentWakeups` | 请求自动唤醒与并发冷启动上限 | `false` / `2` | 并发过大可能瞬时打满显存 |
| `unfreeTraining` | 是否允许释放训练显存 | `false` | 开启后训练可被手动释放（仍需确认部署/流程） |
| `gpu_break_glass` 预算/时长 | 限时静态预留预算 | 最大 8192 MiB / 900 秒 | 仅故障场景，仍校验实际 free；审计留痕 |
| 告警规则指标/阈值/持续/渠道 | 阈值与通知配置 | 持续 60 秒、级别 warning、渠道 webhook | 正常运维指标不宜告警；误配可能产生噪声 |
| `GPU_UNMANAGED_THRESHOLD_MB` / `_CHECK_INTERVAL_MS` / `_THROTTLE_MS` | 未纳管告警阈值/巡检/节流 | `1024` / `60000` / `300000` | 阈值过低会频繁告警 |
| `GPU_LEASE_HEARTBEAT_STALE_MS` / `GPU_ORPHAN_*` | 心跳失联与孤儿替代/自动确认 | `180000`；替代开、自动确认关 | 自动确认只改租约状态，不代表进程已退出 |
| `MAAS_WEB_BASE_URL` / `MAAS_ENV_LABEL` | 告警邮件前端链接与环境标识 | 空 | 必须填前端地址；链接不含 token |
| `maas.gpu.kill.enabled` | GPU 进程终止开关 | `true` | 终止不可逆，需 `gpu:kill` 权限 |

权限说明：GPU 查询/状态/事件/告警/break-glass 读取标注 `gpu:read`；策略读写用 `quota:read`/`quota:update`（管理端代理要求管理员角色）；手动释放 `POST /gpu-allocations/{id}/release` 标注 `gpu:release`；取消排队、孤儿确认、未纳管基线、告警规则、break-glass 写入标注 `gpu:update`；进程终止标注 `gpu:kill`。注意权限目录（`GET /api/v1/admin/permissions`）当前 `gpu` 模块仅列出 `read`、`release`；若开启权限级拦截，需先核对角色权限 JSON 是否包含管理动作所需的 `update`/`kill`，否则会出现 403。

## 验证结果

- 资源页顶部统计与集群卡片一致；GPU 卡状态随上报变化，离线节点折叠；单卡详情实时刷新、趋势图 5m/1h/24h 可用，进程页可看到容器/PID 证据。
- 租约页状态筛选/搜索/分页正常；`QUEUED` 取消后状态变为 `CANCELLED` 且不影响其他运行任务；`ORPHANED` 确认后变为 `RELEASED`，时间线/事件出现 `orphan_acked`；批量确认只处理 `ORPHANED`。
- 释放驻留显存后，worker 变为未加载（或提示卸载未确认），前后显存对比展示；对应租约在时间线出现 `resident_unloaded`/`released`。
- 调整全局空闲卸载策略后页面徽标显示「已启用(Ns)」；端点空闲达到阈值后进入 `cold` 并出现 `idle_ttl` 释放原因；`wakeOnRequest` 开启时请求可唤醒。
- 告警规则保存后可在「事件」页签看到 `firing`/`resolved` 记录；规则停用后 firing 自动 resolved；未纳管/孤儿/设备基线操作写相应 `gpu_event`；break-glass 开启/关闭写审计事件。
- 运行 `bash deploy/scripts/check-gpu-workloads.sh` 无未登记 GPU workload；`GET /api/v1/gpu-usage` 中未纳管可归因到容器/PID 或基线；事件导出 CSV 保留审计字段。

## 风险与回滚

- **取消排队**只影响未开始租约；不要用「标记已释放」代替终止进程，它不会释放实际显存或停止任务，误标记会丢失预算追踪。确认前先看进程证据与设备占用。
- **终止进程**不可逆且可能中断任务；仅在确认 PID 属于该卡运行分配且业务允许时使用，保留事件审计。
- **释放驻留显存**会使下一次请求冷启动（可能 60–90 秒）；busy worker 不应释放；如释放未确认需刷新/查看租约与事件，不要重复强杀。
- **策略阈值/自动唤醒**会改变端点行为与冷启动频率；误配可改回原值或设 `idleTtlSeconds=0` 禁用，并按部署需要重启相关服务。
- **break-glass**仅限故障场景；预算过大/时长过长会放大超配风险，使用后及时提前关闭并核对审计。
- **孤儿自动确认/自动替代**默认替代开、自动确认关；自动确认只改状态不杀进程，不建议在无法确认进程退出时开启；必要时关闭并人工处理。
- **未纳管基线**仅用于 iGPU/系统保留，设置过大可能掩盖真实未纳管；可设为 0 清除并核查容器进程。
- **调度器无 HA**：故障期间新任务可能失败（fail-closed），已有租约与静态预授权保障有限；恢复后检查孤儿与未纳管，避免重复占用。
- **告警配置**建议先配置 webhook/wecom/email 目标并用测试规则验证；错误的通知目标或正常指标告警会产生噪声，及时停用/删除规则。

## 相关文档

- 资源治理与故障域隔离（ADR-0017）
- Worker 模型常驻与空闲回收（ADR-0021）
- GPU Governor 租约生命周期
- GPU 交互 QoS 共享内核
- GPU 任务上下文协议
- GPU 治理自动化记录
- GPU 孤儿租约自动闭环
- GPU 租约与队列 UX P0
- GPU 告警邮件 P0+P1
- [部署环境变量规范](../ref/deploy-env.md)
- [故障排查](../ref/troubleshooting.md)
- [节点与运行时](./03-nodes-and-runtime.md)
