# 镜像与构建器

[简体中文](./06-images-and-registries.md) | [English](./06-images-and-registries.en.md)

> 适用对象：平台管理员、租户管理员，以及负责镜像构建与安全治理的运维人员
> 前置条件：已登录且拥有容器镜像页面访问权限；已部署管理面与 `image-service`；节点侧已部署 `image-builder` 与 `buildkit`（多架构构建必需）；需要安全扫描时已部署带 trivy/syft 的扫描镜像或扫描器组件。
> 风险级别：中高（涉及镜像拉取覆盖、构建任务、镜像删除与安全处置）
> 验证版本：基于当前仓库代码与协议文档核对（2026-12-15）

## 概述

容器镜像模块由前端 `/images` 页面与后端 `image-service`（`/api/v1/images/**`）共同承载，覆盖五类对象：

- **基础镜像**：上游镜像的本地化条目，保存在数据库并推送到本地 registry（默认 Zot），记录拉取状态、结构档案、安全扫描与处置策略。
- **镜像规约（ImageSpec）**：结构化或 Dockerfile 直通的构建规约，支持 JSON/YAML 编辑、校验、版本历史、模板与导入导出。
- **构建任务（BuildTask）**：由在线 `image-builder` 领取执行，使用 `buildkit`/`docker` 构建并推送产物，状态与事件持久化。
- **镜像产物（ImageArtifact）**：构建生成的本地镜像记录，包含摘要、大小、SBOM、漏洞扫描、签名与处置策略。
- **镜像索引**：按角色、标签、仓库、摘要与处置策略归档的检索视图，索引元数据同时归档到对象存储。

模块边界：镜像模块只负责镜像目录、规约、构建、拉取、扫描与处置；镜像构建完成后如何被训练/推理/压缩引用，分别由对应运行时与配方清单管理。构建事件、命名与摘要语义以 `docs/protocol/image/` 为契约。


![镜像与仓库](../images/admin-guide/zh/image-management.png)

*图 1：镜像与仓库*

## 入口

- 前端导航：**容器镜像** → `/images`；支持 URL 参数 `tab=baseImages|specs|builds|artifacts|index`、`page`、`size`、`lk` 等保持筛选状态。
- 详情路由：
  - 基础镜像：`/images/base-images/:id`
  - 镜像规约：`/images/specs/:id`
  - 构建任务：`/images/builds/:id`
  - 镜像产物：`/images/artifacts/:id`
- 构建器在线状态：构建任务页签工具栏的「构建器状态」弹窗（后端 `GET /api/v1/images/builders`）。
- 组件运维入口：构建器与扫描器组件可在 `/components` 查看状态、日志、诊断、配置与升级；构建任务列表中的构建器名称可跳转对应组件详情。
- 主要 REST 端点：`/api/v1/images/specs`、`/api/v1/images/base-images`、`/api/v1/images/builds`、`/api/v1/images/artifacts`、`/api/v1/images/builders`、`/api/v1/images/index`；内部端点 `/internal/images/**` 供 builder/scanner 轮询与上报；指标 `/internal/images/metrics`。

## 操作步骤

### 1. 注册与拉取基础镜像

1. 进入「容器镜像 → 基础镜像」，点击「注册基础镜像」，填写源端路径（如 `docker.io/library/alpine:3.20`）和说明；提交后系统会拉取并推送到本地仓库，随后可自动执行结构检视。
2. 在列表按名称搜索，或按「分类」（`os/runtime/training/inference/quant/tool`）与「特征」（`role:*`、`pytorch`、`vllm`、`cuda`、`rocm`）筛选。
3. 对基础镜像点击「拉取」；若本地已可用会弹出「重拉」确认（强制覆盖本地镜像并更新摘要）；若任务处于暂停/取消/失败状态，列表显示「继续」并复用可恢复任务，不再被“上游摘要未变化”拦截。
4. 拉取中可执行「暂停」「取消」；批量勾选后可使用「批量拉取」「重拉」「暂停」。队列进度可在「拉取队列」悬浮窗查看，支持按状态筛选、批量暂停/重试/取消、清理已结束任务与彻底删除终态任务及日志/临时文件。
5. 基础镜像详情页展示拉取进度、拉取日志、仓库路径（本地可用性与平台列表）、结构档案（特征、使用说明、分层结构、已安装构件）、安全漏洞表与处置策略；可执行「拉取/取消拉取」「结构分析」「安全扫描」「智伴分析」「删除」。对 `artifact=true` 的数据制品（如 `trivy-db`）不提供结构分析与安全扫描。

### 2. 编写与构建镜像规约

1. 进入「镜像规约」页签，点击「创建规约」；编辑器支持 JSON/YAML、格式校验、模板库、参考镜像选择与「智伴」生成/修复/解释（应用前必须经 `image-service` 校验）。
2. 填写后先执行校验/格式化，再保存；保存时 `image-service` 执行格式与语义双层校验（名称唯一、`baseImage`/`baseImageDigest`、平台、构建模式、字段与安全约束等）。
3. 规约列表可执行导出（YAML）、导入（YAML/JSON，逐项返回 created/skipped/invalid）、批量迁移与校验；规约详情页可查看概览、历史版本、与当前对比、回滚到历史版本（生成新版本）、关联构建列表。
4. 在规约列表或详情页点击「构建」提交任务；构建任务支持按状态、时间范围、关键字筛选，显示进行中/成功/失败计数，支持批量取消（仅非终态任务）与「构建器状态」查看。
5. 构建详情页展示状态/阶段、重试次数、来源与操作者、构建器与节点、错误码/错误信息、产物引用与拉取命令、规约快照、生成的 Dockerfile、依赖信息、配置对比、状态跃迁、构建器日志与重试历史。进行中可取消；失败可重试；`abandoned` 可「复活」；可通过「日志预览」弹窗快速查看事件日志并复制。构建事件同时经 SSE（`image-build`）局部更新与轮询兜底。

### 3. 构建器与调度检查

1. 打开「构建器状态」查看节点 ID、连接方式（`ws`/`http`）、在线状态与最后心跳；在线窗口由 `maas.image.builder.online-window-seconds` 控制（默认 30 秒）。
2. 构建调度按节点目录匹配架构与厂商：原生节点优先，无在线空闲原生节点时按 `MAAS_IMAGE_BUILD_ALLOW_EMULATED`（默认开启）进行仿真兜底；同一构建器同一时刻只执行一个构建（串行守卫）。
3. 多架构构建由节点成对部署的 `buildkit`（受控 privileged，unix socket）与 `image-builder` 执行；构建器轮询只上报 `nodeId`，架构、厂商与算力由 `image-service` 查询节点目录解析。
4. 节点组件异常时，转到 `/components` 对应组件详情使用「诊断」「重试」「重启」「编辑配置」「升级镜像」「回滚上一版本」等能力；构建任务详情页可查看构建器容器日志。

### 4. 查看产物、索引与安全处置

1. 「镜像产物」页签展示仓库/标签、摘要、大小、构建时间、本地可用性与安全摘要（已签名、SBOM 构件数、C/H/M/L 计数），支持按仓库/摘要搜索、排序、批量安全扫描与批量删除；本地可用性在首屏渲染后后台批量探测（`GET /api/v1/images/artifacts/probe?ids=`）。
2. 产物详情页可执行「安全扫描」「结构分析」「重新校验」「删除」，查看概览、仓库路径、结构档案与构件、漏洞表（支持过滤）、事件时间线（构建事件与扫描事件合流）；列表「预览」弹窗可查看漏洞扫描、SBOM 与签名。
3. 「索引」页签展示 role、tag、repository、digest、处置策略与构建时间；后端 `GET /api/v1/images/index` 支持 `role/tag/disposition/keyword` 与分页参数。
4. 安全处置：扫描完成后由 `ImageDispositionService` 按严重度策略计算 `allow/warn/block/quarantine`，默认 `critical=block`、`high=warn`、`medium=allow`、`low=allow`，许可证拒绝列表命中按 `license-deny`（默认 `block`）叠加；基础镜像或产物处于 `block/quarantine` 时详情页可填写原因执行「豁免」（记录豁免人、原因、时间），构建提交前会检查底座仓库是否被阻断。

### 5. 扫描、签名与通知配置

1. 安全扫描由独立扫描器组件（`maas/image-scanner:*-sec`，含 trivy/syft）或带扫描工具的 `image-builder` 领取；扫描任务可在基础镜像/产物详情页查看状态（`none/pending/running/succeeded/failed`）、取消或重试，扫描结果状态为 `scanned` 或 `flagged`。
2. 上游签名校验由 `MAAS_IMAGE_VERIFY_MODE`（`off/warn/block`，默认 `off`）与 `MAAS_IMAGE_COSIGN_PATH` 控制；未配置 cosign 路径时跳过并记录告警。
3. 拉取/扫描事件可配置 `MAAS_IMAGE_NOTIFY_WEBHOOK` 外发；部署级环境变量与镜像清单关系见 `docs/ref/deploy-env.md`。
4. 镜像相关 Prometheus 指标由 `/internal/images/metrics` 暴露，监控栈告警规则位于 `deploy/monitoring/alerts.yml`（拉取/构建失败率、队列积压、构建器离线、磁盘水位、扫描 flagged 等）。

## 字段与权限

| 字段/配置 | 说明 | 默认值 | 风险 |
|---|---|---|---|
| `name` / `sourceRef` | 基础镜像名称与上游源引用 | 无 | 源引用错误会导致拉取失败 |
| `pullStatus` | 拉取状态：`registered/queued/pulling/paused/mirrored/failed/cancelled` | `registered` | `pulling/queued` 时可暂停或取消 |
| `localRef` / `localAvailable` / `localPlatforms` | 本地仓库引用、可用性与平台列表 | 探测结果 | 本地失效时需要「重新校验」或重拉 |
| `specJson` | ImageSpec 全文（JSON/YAML 规范化后保存） | 无 | 修改后生成新版本 |
| `baseImageDigest` / `baseImageOrigin` | 基础镜像摘要与来源（本地仓/公网） | 无 | 建议固定 digest，避免 tag 漂移 |
| `platforms` / `vendor` / `accelerator` | 目标平台、厂商与加速器 | 依规约 | 多架构需 buildkit 与 binfmt 支持 |
| 构建状态 | `pending/running/succeeded/failed/cancelled/abandoned` | 无 | 删除/取消不可恢复 |
| `phase` / `progress` | 构建阶段（`validating/planning/building/pushing`）与进度 | 无 | 进度单调递增，成功固定为 100% |
| `disposition` | 安全处置：`allow/warn/block/quarantine` | 按阈值计算 | `block/quarantine` 阻断后续构建 |
| `MAAS_IMAGE_PULL_PLATFORMS` | 拉取平台过滤 | `linux/amd64,linux/arm64/v8` | 不匹配会拉取失败 |
| `MAAS_IMAGE_PULL_CONCURRENCY` | 拉取并发数 | `2` | 过大易抢占带宽/触发上游限流 |
| `MAAS_IMAGE_PULL_MIN_FREE_PERCENT` / `_BYTES` | 拉取磁盘安全水位 | `10` / `5000000000` | 低水位会拒绝拉取 |
| `MAAS_IMAGE_DISPOSITION_*` | 严重度到处置策略映射 | `block/warn/allow/allow` | 放宽策略会降低安全闸门 |
| `MAAS_IMAGE_SCAN_DENY_LICENSES` | 许可证拒绝列表（逗号分隔） | 空 | 命中后按 `license-deny` 处置 |
| `MAAS_IMAGE_GC_ENABLED` / `_RETENTION_DAYS` / `_KEEP_LAST` | 产物 GC 开关、保留天数、每仓库保留最近版本数 | `true` / `30` / `3` | GC 会清理旧产物 |
| `MAAS_IMAGE_BUILD_ALLOW_EMULATED` | 原生节点不可用时允许仿真兜底 | `true` | 关闭后可能长时间等待原生节点 |

权限说明：后端控制器以 `@RequirePermission(module = "image", action = "create|read|update|delete|publish")` 校验，其中构建提交与规约创建为 `create`，拉取/暂停/取消/扫描/重试/规约更新为 `update`，产物删除为 `publish`，规约删除为 `delete`。权限拦截总开关 `security.permission_enabled` 默认关闭；开启后平台管理员放行，其他角色需在角色权限中具备 `image` 模块对应动作（当前 `PermissionCatalog` 尚未列出 `image` 模块，启用前请先核对角色配置）。平台级配置项修改会记录审计日志。

## 验证结果

- 基础镜像拉取成功后列表状态为 `mirrored`，详情页仓库路径卡显示本地可用与平台列表；`POST /api/v1/images/base-images/{id}/verify-local` 返回 `available`。
- 结构分析完成后基础镜像/产物显示结构档案、分层与构件；安全扫描完成后显示状态、构件数、漏洞列表与处置策略，必要时出现「豁免」入口。
- 构建任务状态变为 `succeeded`、进度 100%，详情页展示产物仓库/摘要与 `docker pull` 命令；产物列表「本地可用」为可用。
- 构建器状态弹窗显示在线；registry 校验可执行：
  ```bash
  curl -s http://<registry>:15000/v2/maas/model-trainer/tags/list
  docker buildx imagetools inspect <registry>:15000/<repo>:<tag>
  CONTROL=http://localhost:18080 MAAS_TOKEN=<jwt> bash deploy/scripts/check-built-platforms.sh <buildId>
  ```
- 指标与告警可在监控栈确认：`GET /internal/images/metrics`、Prometheus `image_pull_tasks`/`image_build_tasks`/`image_scan_total`/`image_builders_online`/`image_disk_used_percent`。

## 风险与回滚

- **强制重拉**会先删除本地既有 tag 再推送新内容，可能影响正在引用旧摘要的任务或规格；操作前确认无运行任务，并记录上游与本地摘要。
- **删除基础镜像/产物/规约会**影响列表与后续引用；删除前确认构建、训练或推理任务未使用，必要时先记录 `repository@digest` 以便重新构建或拉取。
- **取消/暂停拉取**：暂停会保留已完成层供继续，取消后需重新拉取；不再需要的终态任务可清理，彻底删除会同时删除拉取日志与临时文件且不可恢复。
- **规约回滚**通过生成新版本实现，不会抹除历史；需回退到旧版本时在规约详情页选择历史版本并确认。
- **产物回滚**：registry 标签不可覆盖，后端 `POST /api/v1/images/artifacts/{id}/rollback {tag}` 会创建同仓库别名 tag 指向既有 digest（默认 `<tag>-rollback-<yyyyMMddHHmm>`），消费方应固定 digest 使用。
- **构建缓存与构建器**：buildkit 数据目录按组件实例隔离，重建构建器可能清空本地缓存（registry 远程缓存仍可复用）；非必要不要反复重建，清理缓存使用 `buildctl debug prune`。
- **扫描异常**：缺少 trivy/syft 时安全扫描会长期 pending 或失败，需部署 `*-sec` 扫描镜像/扫描器；扫描超时或内存不足时按 `docs/ref/troubleshooting.md` 调整并发与内存后重试。
- **策略放宽回滚**：修改处置阈值或豁免后，可在详情页核对处置与严重度计数；误豁免需修正策略并按需重新扫描/重新评估。

## 相关文档

- 镜像服务与构建器契约
- image-service API 契约
- 镜像命名与摘要规范
- 运行时镜像治理原则
- 构建器节点策略
- [多架构镜像构建](../ref/multi-arch-build.md)
- buildkitd Runbook
- 训练镜像发布与节点拉取 Runbook
- [部署环境变量规范](../ref/deploy-env.md)
- [故障排查（Troubleshooting）](../ref/troubleshooting.md)
- [部署 FAQ：构建与镜像](../ref/deployment-faq/06-build-images.md)
