# 节点与运行时

[简体中文](./03-nodes-and-runtime.md) | [English](./03-nodes-and-runtime.en.md)

> 适用对象：负责节点接入、组件编排与运行时运维的平台管理员/运维人员
> 前置条件：管理面与 `node-service` 已部署；目标计算节点可访问管理面与镜像仓库（registry，默认宿主 `15000`），并已安装 Docker；已配置 `MAAS_HOST_IP`、`MAAS_BOOTSTRAP_TOKEN`、`MAAS_AGENT_IMAGE` 等部署变量
> 风险级别：高（节点禁用/移除、组件启停/删除、代理升级与容器特权）
> 验证版本：基于当前仓库代码与文档核对（2026-12-15）

## 概述

节点与运行时能力由 `node-agent`、`node-service`（`/api/v1/nodes/**`、`/api/v1/components/**`）以及各业务服务的运行时节点只读接口组成：

- **计算节点**：运行 `maas-node-agent` 的主机，经 WebSocket `ws://<控制面>/ws/node-agent` 注册，上报主机名、IP、CPU/内存/磁盘、操作系统、GPU、架构、固定组件与环境快照。状态为 `online` / `offline` / `disabled` / `decommissioning` / `decommissioned`。
- **运行组件**：由控制面下发并由 node-agent 在节点上拉起的容器实例，区分服务组件（Service）与作业容器（Job）；生命周期状态包括 `pending`、`deploying`、`running`、`stopping`、`stopped`、`failed`、`unknown`、`removed`（状态机内部还有升级/卸载中间态）。组件角色与镜像目录来自 `deploy/images/components.yaml`。
- **运行时节点**：各业务服务在内存注册表中维护的 WS 运行时连接（如 `model-puller`、`model-trainer`、`model-inference-worker`、`model-ollama-worker`、`model-compressor`、`dataset-importer`、`model-scanner` 等），用于展示在线状态、心跳与能力后端（`backends`）。

边界：节点代理挂载 `/var/run/docker.sock`，等价宿主 root 权限，只能部署在受信计算节点；运行时节点的编排与任务调度由各业务服务负责，本页只做聚合只读展示。节点接入与组件镜像构建的完整命令见 节点代理与组件编排部署指南 与 ARM64 计算节点接入。


![计算节点与运行时](../images/admin-guide/zh/nodes-runtime.png)

*图 1：计算节点与运行时*

## 入口

- 前端导航：**基础设施 → 计算节点** `/nodes`，页签包含「节点列表」「组件列表」「运行时节点」「一键接入」；列表支持分页（默认 10）、关键字/状态筛选、显示已移除、自动刷新与手动刷新。
- 节点详情：`/nodes/:nodeId`，页签「概览」「组件」「日志」「事件」；支持上下节点导航。
- 跨节点组件页：**交付与运行 → 运行组件** `/components`，分组「服务组件」「作业容器」，支持列表/按角色视图与批量操作；组件详情 `/components/:componentId`。
- 后端 API：
  - 节点：`GET /api/v1/nodes`、`GET /api/v1/nodes/page`、`GET /api/v1/nodes/{nodeId}`、`GET /api/v1/nodes/{nodeId}/events`、`GET /api/v1/nodes/{nodeId}/engines`、`GET /api/v1/nodes/{nodeId}/fit`、`GET /api/v1/nodes/join-command`、`POST /api/v1/nodes/{nodeId}/update-agent`、`GET /api/v1/nodes/{nodeId}/check-update`、`PUT /api/v1/nodes/{nodeId}`、`PUT /api/v1/nodes/{nodeId}/status`、`POST /api/v1/nodes/{nodeId}/decommission`、`POST /api/v1/nodes/{nodeId}/purge`。
  - 组件：`GET /api/v1/components/page`、`GET /api/v1/components/roles`、`GET /api/v1/components/image-catalog`、`GET /api/v1/components/presets`、`GET /api/v1/components/{id}`、`GET /api/v1/components/{id}/metrics`、`GET /api/v1/components/{id}/logs`、`GET /api/v1/components/{id}/diagnose`、`POST /api/v1/components/{id}/retry`、`PUT /api/v1/components/{id}/config`、`POST /api/v1/components/{id}/upgrade`、`POST /api/v1/components/{id}/rollback`、`POST /api/v1/components/batch`、`POST /api/v1/components/cleanup`、`POST /api/v1/components/prune`。
  - 运行时节点聚合：`/api/v1/runtime/nodes`、`/api/v1/serving-runtime/nodes`、`/api/v1/training-runtime/nodes`、`/api/v1/compress-runtime/nodes`、`/api/v1/dataset-runtime/nodes`。

## 操作步骤

### 1. 控制面与节点接入准备

1. 在管理面 `.env` 设置共享变量 `MAAS_HOST_IP`（必需）、`MAAS_PUBLIC_PORT`（默认 `18080`）、可选 `MAAS_PUBLIC_BASE_URL`；如需内置 registry，启用 `--profile registry`（默认宿主端口 `15000`，协议 `MAAS_REGISTRY_SCHEME=http`，TLS 时为 `https`）。
2. 确认 `MAAS_BOOTSTRAP_TOKEN` 已从默认值改为生产随机值，`MAAS_AGENT_IMAGE` 指向包含 amd64/arm64 的目标 node-agent 镜像，`MAAS_JOIN_TTL_SECONDS` 控制接入码有效期（默认 `600` 秒）。
3. 目标节点安装并启动 Docker，能访问控制面 `MAAS_HOST_IP:18080` 与 registry `MAAS_HOST_IP:15000`；HTTP registry 需在 Docker 配置 `insecure-registries`（安装脚本会检测并可自动写入），生产建议使用 HTTPS 并信任控制面下发的 CA。

### 2. 一键接入新节点

1. 进入「计算节点 → 一键接入」，页面调用 `GET /api/v1/nodes/join-command` 生成 Linux/Windows 命令，并显示有效期。页面支持在 Linux 与 Windows 命令间切换、复制命令。
2. 在目标计算节点执行对应命令。命令会请求控制面托管的 `GET /api/v1/nodes/install-script/install-node-agent.sh?join=<接入码>`（或 Windows `bootstrap-windows.ps1`），控制面校验 8 位短码并注入控制面地址、registry、脚本基址、bootstrap token 与 `MAAS_AGENT_IMAGE`/版本，同时携带管理面 `TZ`/`MAAS_TZ`。
3. 接入码在 TTL 内可重复使用；过期或非法短码返回 400。CLI 参数 > 环境变量 > 服务端注入默认 > 交互提示。
4. 离线或节点不能拉取镜像时，按部署文档使用 `MAAS_SRC_DIR` 本地构建，或 `MAAS_IMAGE_TAR` 导入镜像；Windows/Docker Desktop 见部署指南相关小节。
5. ARM64 节点可使用同一「一键接入」命令；也可按 ARM64 接入 Runbook 使用 `install-node-arm64.sh --control <host>:18080 --join <接入码> --yes`。Jetson 节点由脚本检测 Tegra 并上报统一内存 GPU 信息。

### 3. 检查节点健康与环境

1. 「节点列表」查看名称/节点 ID、状态、IP、操作系统、CPU 型号、厂商、组件数、GPU 数、最后心跳；支持按在线/离线/禁用/已移除筛选。节点名称旁出现「有更新」时点击悬停提示可查看当前/目标镜像、摘要与更新原因。
2. 进入节点详情「概览」核对：
   - 标识：节点名称、节点 ID、状态、Agent 版本/镜像/版本更新时间、注册时间、最后心跳；
   - Agent 更新面板：当前与目标镜像/版本/摘要，原因可能为 `version`、`digest`、`registry_unreachable`、`no_arch_image`、`none`；
   - 系统与资源：操作系统、CPU、内核、架构、Python、Docker、磁盘/内存占用进度条、GPU 厂商/ROCm/CUDA；
   - 网络与接入：主机名、IP、控制面地址、接入状态、组件数、GPU 数；
   - 「可用引擎」：按硬件能力给出 `recommended` / `compatible` / `experimental` 引擎与原因；「模型适配」可选择可用基座模型评估所需内存/预算与替代引擎（需人工确认，不自动转换格式）；
   - 「GPU 列表」：每卡显存、利用率、温度、功率、统一内存标记。
3. 节点详情「组件」页签可查看该节点组件并执行「回收失效」（`POST /api/v1/nodes/{nodeId}/components/prune`）；「日志」页签按组件查看最近 200 行并支持关键字/级别检索；「事件」页签查看 `register`、`rename`、`enable`、`disable`、`offline`、`decommission`、`purge`、`agent_update` 等生命周期事件。
4. 若环境字段缺失（Docker/IP/发行版等），按页面提示重启节点上的 node-agent 或重新执行接入脚本以重新注册。

### 4. 部署运行组件

1. 在节点列表/节点详情点击「部署组件」，或在「运行组件」页点击「部署组件」（可跨节点选择目标）。
2. 填写/选择：组件类型（来自镜像目录）、实例名（自动生成 `<role>-<4位十六进制>`，不可手改）、镜像（本地仓路径只读）与版本、CPU/内存/GPU 卡数、容器端口（`image-builder` 不暴露端口）；高级配置可填写挂载卷、重启策略（`unless-stopped` / `always` / `on-failure` / `no`）、日志级别、环境变量。
3. 提交前页面校验资源预留不超过节点 CPU/内存/GPU；后端还会校验同名组件冲突、镜像 manifest 是否包含节点架构（`ensureArchSupported`），缺架构会拒绝并提示构建多架构镜像。
4. 提交为异步部署（`wait=false`）：记录状态 `pending` 并下发 `deploy` 指令，后台由 node-agent 拉取镜像创建容器并回写状态；`buildkit` 与 `image-builder` 会自动成对接线，仅 `buildkit` 允许特权容器。
5. 控制面会按角色自动注入环境变量（如 `MAAS_NODE_ID`、`MAAS_TENANT_ID`、`MAAS_BOOTSTRAP_TOKEN`、`MAAS_INTERNAL_TOKEN`、`MAAS_ADMIN_URL`、`MAAS_HUB_URL`、`MAAS_MINIO_ENDPOINT`、`MAAS_HF_ENDPOINT`、`MAAS_MODELSCOPE_ENDPOINT`；image-builder 注入 `MAAS_IMAGE_URL`、`MAAS_REGISTRY_URL`、`MAAS_BUILDER_NODE_ID`），用户显式配置优先。

### 5. 组件生命周期与故障处理

1. 「运行组件」支持服务组件/作业容器切换；列表显示实例名、角色、节点、镜像、资源预留、状态、实时 CPU/内存概览（运行中组件后台异步拉取）；支持按节点/角色/状态筛选、列表/按角色聚合视图。
2. 服务组件单条动作：启动、停止、重启；更多操作包含重试（按已落库规格重建容器）、编辑配置（环境变量/CPU/内存/GPU/日志级别，重建容器生效）、重新部署、升级镜像、回滚上一版本、删除（预置组件受保护）。
3. 批量操作：勾选后执行批量启动/停止/重启/卸载，结果弹窗逐项展示成功/失败；顶部「清理失败组件」先预览失败组件在线/离线分布，再对在线节点下发卸载、对离线节点清理记录；「回收孤儿容器」通知在线节点回收已退出的失效容器，不直接删除组件记录。
4. 组件详情页提供概览、实时指标（CPU/内存，失败保留旧值并提示延迟）、资源与端口、镜像与容器、环境变量、挂载卷、事件时间线、日志；顶部「诊断」拉取数据库元数据与节点侧容器实况（容器状态/退出码/OOM/挂载/日志尾部），「控制台」提供容器终端（受 `MAAS_CONTAINER_EXEC_ENABLED` 等环境变量约束）。
5. 节点「日志」页签与组件详情日志支持 `tail`、关键字与级别过滤。组件操作失败时优先查看 `errorMessage`、事件时间线、诊断结果与节点/网关日志，再按需「重试」「重启」「编辑配置」或「升级/回滚」。

### 6. 节点运维、升级与移除

1. **启用/禁用**：禁用节点会关闭其 node-agent 会话并拒绝后续注册与心跳；启用后回到 `offline` 等待下一次心跳上线。被禁用/移除中的节点拒绝注册。
2. **重命名**：节点列表操作或详情按钮可修改显示名称，写入节点事件。
3. **Agent 更新**：
   - 节点列表显示「有更新」或详情展示当前/目标；可点击「刷新更新检测」清除 manifest 缓存并实时比对（当前脚本/代码对比缓存 TTL 约 15 秒）。
   - 点击「更新代理」前，后端会检查目标 `MAAS_AGENT_IMAGE` manifest 是否包含节点架构，缺失则拒绝并提示 `build-components.sh --role node-agent --platform linux/amd64,linux/arm64`；更新期间节点短暂断连并在 90 秒内轮询版本/摘要变化。
   - 早于自更新能力的旧 agent 需先在节点重跑一次一键接入升级；`MAAS_NODE_AUTO_UPDATE_AGENT=true` 时心跳检测到更新可自动下发（默认关闭，冷却 `MAAS_NODE_UPDATE_COOLDOWN_SECONDS=300`）。
4. **移除（decommission）**：先把状态置为 `decommissioning`；在线节点下发组件 `uninstall` 排空，组件置 `removed`，最终进入 `decommissioned` 墓碑并阻断同 ID 复活。列表默认隐藏已移除，勾选「显示已移除」查看。
5. **彻底删除（purge）**：仅 `decommissioned` 节点可执行，删除节点及其组件记录且不可恢复。
6. 节点离线超过 `NODE_OFFLINE_SECONDS`（默认 60 秒）判定离线；离线超过 `MAAS_NODE_GC_DAYS`（默认 7 天）且无运行组件时仅记录，`MAAS_NODE_AUTO_DECOMMISSION=true` 时才自动移除。

### 7. 运行时节点与注册

1. 「运行时节点」页签聚合各业务服务只读接口，展示 `nodeId`、`runtimeType`、在线状态、支持方法（`backends`）与最后心跳。该视图不修改节点或组件。
2. 运行时通过 WebSocket 连接对应 hub 路径并发送 `AUTH`/`NODE_REGISTER`（携带 `nodeId`、`runtimeType`、`tenantId`、能力快照与 `runtimeCapabilities.backends`）；例如推断 worker 支持 `vllm`/`transformers`/`llama-cpp`/`dry-run`，Ollama 支持 `ollama`/`dry-run`。节点上线/重连后待派发任务由 hub 重新下发。
3. 运行时节点列表用于确认任务能否被调度；若任务长期 pending，需检查对应组件是否 `running`、节点是否在线、运行时节点是否出现且 `backends` 符合预期。运行时契约见 运行时契约。

### 8. 常见故障处理

- 节点反复离线且 agent 日志出现 `HTTP 429`：检查网关限流与 `/ws/**` 排除项，应急可执行 `deploy/scripts/clear-ratelimit.sh`。
- 组件容器内访问 `localhost` 被拒：确认组件详情环境变量已注入 `MAAS_HUB_URL`、`MAAS_MINIO_ENDPOINT`、`MAAS_IMAGE_URL` 等可达地址。
- 节点拉取镜像失败：检查 registry 地址、`insecure-registries`/CA 信任、`MAAS_REGISTRY_SCHEME`，以及节点网络/桥接；可运行 `deploy/scripts/diagnose-registry.sh <registry> <control>`、`deploy/scripts/diagnose-node-network.sh`、`sudo bash deploy/scripts/fix-docker-network.sh`。
- ARM64/Jetson 拉取到 amd64 镜像出现 `exec format error`：为组件构建并推送包含 `linux/arm64` 的多架构镜像，见 [多架构镜像构建](../ref/multi-arch-build.md)。
- 更多共性问题见 [故障排查](../ref/troubleshooting.md)。

## 字段与权限

| 字段/状态 | 说明 | 默认/取值 | 风险 |
|---|---|---|---|
| 节点状态 | 接入与可用性 | `online/offline/disabled/decommissioning/decommissioned` | 禁用/移除阻断注册；purge 不可恢复 |
| 节点 `hostname` / `nodeId` | 展示名与业务标识 | node-agent 注册或 `MAAS_NODE_ID` 覆盖 | `nodeId` 由 machine-id+GPU UUID 派生，改名不影响 ID |
| 节点 `env.arch` | CPU 架构，用于镜像/更新校验 | 上报值（归一化 `amd64`/`arm64`） | 架构不匹配会拒绝部署/更新 |
| 节点 `agentVersion` / `agentDigest` | agent 版本与镜像摘要 | 上报值 | 与 `MAAS_AGENT_IMAGE` 不一致显示可更新 |
| 组件状态 | 组件容器生命周期 | `pending/deploying/running/stopping/stopped/failed/unknown/removed` | 节点离线时组件可能显示 `unknown`/`stopped` |
| 组件 `role` / `name` / `image` / `tag` | 角色、实例名、镜像引用 | 来自目录/预设，实例名自动生成 | 同名冲突拒绝；未知角色仍纳管但有提示 |
| 组件 `resources` | CPU/内存(MiB)/GPU 预留 | 依角色预设与页面输入 | 超节点资源被拒绝；预留非实时占用 |
| 组件 `restartPolicy` | 容器重启策略 | `unless-stopped` 等 | 作业容器通常 `no`，归档保留 `MAAS_NODE_JOB_RETENTION_HOURS=168` |
| `privileged` | 特权容器标记 | 仅 `buildkit` 允许 | 高危，等同放大宿主权限 |
| `MAAS_AGENT_IMAGE` | 期望 node-agent 镜像唯一事实源 | 部署配置 | 缺失架构会被 `update-agent` 拒绝；必须包含 amd64/arm64 |
| `MAAS_BOOTSTRAP_TOKEN` / `MAAS_JOIN_TTL_SECONDS` | 节点引导令牌与接入码 TTL | 开发默认需覆盖 / `600` 秒 | 令牌泄露可被用于接入；接入码短时有效 |
| `MAAS_NODE_AUTO_UPDATE_AGENT` / `MAAS_NODE_AUTO_DECOMMISSION` | 自动更新 agent / 自动移除离线节点 | `false` / `false` | 自动操作可能带来重启或节点移除影响 |
| `GATEWAY_RATELIMIT_EXCLUDE_PATHS` | 网关限流排除前缀 | `/ws/,/actuator,/internal` | 若改动需确保 `/ws/` 不被限流 |

权限说明：节点与组件接口统一要求 `@RequirePermission(module = "node", action = "...")`：读为 `read`，接入命令/部署/引擎部署为 `create`，启停/更新/配置/升级/清理等为 `update`，彻底删除为 `delete`。权限拦截总开关默认关闭；开启后需保证角色具备对应 `node` 权限（权限目录包含 `node` 模块）。容器终端与文件传输还受 `MAAS_CONTAINER_EXEC_ENABLED`、`MAAS_CONTAINER_FILE_ENABLED` 等部署变量约束。

## 验证结果

- 节点执行一键接入后出现在「计算节点」列表，状态变为 `online`，架构/CPU/内存/磁盘/GPU 等环境字段与详情「概览」一致；最后心跳在 `NODE_OFFLINE_SECONDS`（默认 60 秒）周期内持续更新。
- 组件部署提交后状态从 `pending` → `deploying` → `running`；详情页显示容器 ID、镜像摘要、端口、资源与实时指标；节点列表组件数同步变化。
- `GET /api/v1/nodes` 与 `GET /api/v1/components/page` 返回的节点/组件状态与页面一致；节点 `events` 可查到 `register`、部署与启停记录。
- 「运行时节点」页签出现对应 `runtimeType` 且在线、`backends` 包含期望引擎；任务创建后能进入调度。
- 节点更新检测显示目标版本/摘要；`POST /api/v1/nodes/{nodeId}/update-agent` 后节点短暂离线再恢复，事件出现 `agent_update`；目标镜像缺架构时返回明确拒绝信息。
- 组件日志/诊断可读取容器状态、退出码、OOM 标记与日志尾部；「清理失败组件」预览数量与实际清理一致；移除节点后默认列表隐藏，勾选「显示已移除」可见。
- 辅助校验命令：
  ```bash
  bash deploy/scripts/check-agent-version.sh
  bash deploy/scripts/check-agent-platforms.sh
  docker buildx imagetools inspect <registry>:15000/maas/node-agent:<tag>
  ```

## 风险与回滚

- **节点禁用/移除**会影响其上所有组件和任务；移除在线节点会下发组件卸载，且删除/彻底删除不可恢复。操作前确认业务已迁移或可重建，并保留节点 ID/事件记录。
- **node-agent 特权**（绑定 docker.sock、受控 privileged buildkit）风险高，只部署在受信节点；不要随意扩大 privileged 到非 buildkit 角色。
- **Agent 更新**会短暂断连；跨旧版本时先重跑一键接入，更新失败时排查镜像架构、registry 信任与节点网络，必要时在节点上重跑接入命令覆盖修复。
- **组件删除/卸载**可能删除运行中任务依赖；预置组件运行中不可直接删除，先停止再清理；删除记录为逻辑删除且可能被 EnsureJob 重建策略影响，需确认。
- **组件升级/回滚**会替换容器镜像；若新版本异常，通过「回滚上一版本」回到 `prevImage/prevTag`，无上一版本时需重新部署或升级到已知版本。
- **节点 registry 信任与 Docker 网络**问题常见于休眠/挂起或重装后；按页内提示运行诊断/修复脚本，生产环境建议 HTTPS + 凭据并禁用休眠。
- **运行时节点异常**会阻塞任务派发；优先恢复组件与节点连接，必要时重启组件（会重建容器）或重新部署。

## 相关文档

- 节点代理与组件编排部署指南
- ARM64 计算节点接入 Runbook
- [多架构镜像构建](../ref/multi-arch-build.md)
- buildkitd Runbook
- [部署环境变量规范](../ref/deploy-env.md)
- 运行时契约
- [故障排查](../ref/troubleshooting.md)
- [镜像与构建器](./06-images-and-registries.md)
- [GPU 治理](./04-gpu-governance.md)
