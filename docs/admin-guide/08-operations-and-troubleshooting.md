# 运维与故障排查

[简体中文](./08-operations-and-troubleshooting.md) | [English](./08-operations-and-troubleshooting.en.md)

> 适用对象：平台管理员、运维人员；需要在宿主机执行 Docker Compose 命令或查看容器日志
> 前置条件：已进入部署目录（单机默认 `deploy/docker-compose`）；已知当前使用的 Compose overlay、`.env` 文件与控制面端口；具备宿主机/容器日志与数据库只读排查权限
> 风险级别：中高（重启、重建、数据目录操作可能中断服务或丢失数据）
> 验证版本：基于当前仓库 Compose、FAQ 与运维文档核对（2026-12-15）

## 概述

本章提供 OpenMaas 管理面的运维入口与排障索引，覆盖：

- **服务健康**：网关统一健康检查、各 Java 服务与依赖容器健康检查、页面内健康入口、可观测性指标。
- **启动/重启/恢复**：启动顺序、单服务重建、节点组件恢复、OOM 与数据库异常处理思路。
- **日志入口**：组件详情日志、节点日志检索、构建任务日志、容器日志与日志级别调整。
- **依赖组件**：PostgreSQL、MinIO、Redis、Nacos、网关、镜像 registry 的检查方式与常见问题链接。
- **常见故障处理**：按现象跳转到已有排障/FAQ/Runbook 文档，不在本章重复完整排障步骤。

边界：本章不替代 [故障排查（Troubleshooting）](../ref/troubleshooting.md)、[部署常见问题](../ref/deployment-faq/README.md) 与各专项 Runbook。涉及数据删除、数据库恢复、镜像重建前请先备份并确认环境。


![运行组件健康状态](../images/admin-guide/zh/components-health.png)

*图 1：运行组件健康状态*

## 入口

- 页面：`/settings` →「关于」显示版本与后端健康状态（通过 `GET /api/v1/system/public-config` 判断网关/后端可达，不等同于完整依赖体检）。
- 运行组件：`/components` 列表与 `/components/:componentId` 详情（状态、指标、事件时间线、日志、诊断、容器终端、配置、升级/回滚/重试）。
- 计算节点：`/nodes` 与 `/nodes/:nodeId`（节点状态、组件列表、日志检索、事件）。
- 构建与镜像：`/images/builds/:id` 可查看构建器日志与事件；`/images/base-images/:id` 可查看拉取日志。
- 统一健康检查：`curl http://localhost:18080/actuator/health`（网关）；各 Java 服务容器内 `/actuator/health`。
- 监控栈（可选）：`deploy/monitoring/docker-compose.monitoring.yml`，Prometheus `http://localhost:19090`、Alertmanager `http://localhost:19093`、Grafana `http://localhost:13000`。
- 命令入口：`deploy/docker-compose` 下的 `docker compose ps/logs/up`；脚本位于 `deploy/scripts/`。

## 操作步骤

### 1. 检查服务健康状态

1. 查看容器与健康状态：
   ```bash
   cd deploy/docker-compose
   docker compose ps
   docker inspect -f '{{.Name}} {{.State.Status}} health={{if .State.Health}}{{.State.Health.Status}}{{else}}-{{end}} oom={{.State.OOMKilled}} policy={{.HostConfig.RestartPolicy.Name}}' $(docker ps -aq)
   ```
   Quickstart 叠加文件为 `--env-file .env.quickstart -f docker-compose.yml -f docker-compose.quickstart.yml`。
2. 检查网关统一入口：`curl -s http://localhost:18080/actuator/health`，返回 `UP` 表示网关及自身健康端点正常。
3. 检查业务容器健康：容器名如 `maas-model-service`、`maas-dataset-service`、`maas-training-service`、`maas-image-service`、`maas-serving-service`、`maas-admin-service`、`maas-gateway` 等，Compose 对 Java 服务使用 `http://localhost:<port>/actuator/health` 健康检查。
4. 检查页面入口：进入 `/settings` 的「关于」分组，后端健康状态显示「正常」说明 `/api/v1/system/public-config` 可达；若「不可用」先按下一节检查网关与依赖。
5. 需要指标与趋势时启动监控栈：`docker compose -f deploy/monitoring/docker-compose.monitoring.yml up -d`，核对 Prometheus Targets 是否 `UP`，并查看 `deploy/monitoring/alerts.yml` 中的容器 OOM、重启风暴、Java 服务不可达、镜像构建器离线、节点离线等告警。

### 2. 启动、重启与恢复

1. **启动顺序**：`PostgreSQL → Nacos / Redis / MinIO → 业务服务 → Gateway → Web`。Compose 已配置 `depends_on` 健康条件，首次启动仍需等待初始化与 Flyway 迁移完成。
2. **日常启动**：`cd deploy/docker-compose && docker compose up -d --build`；日常环境严禁叠加 `docker-compose.e2e.yml`。
3. **单服务重建**：修改配置或重建某个服务后执行：
   ```bash
   docker compose up -d --no-deps --force-recreate <service>
   ```
   容器重建后若经网关出现 500/“网络异常”，检查网关是否仍指向旧容器 IP，并执行 `docker compose up -d --no-deps --force-recreate maas-gateway`。
4. **节点组件操作**：在 `/components` 或组件详情页对运行组件执行启动/停止/重启/重试/重新部署/编辑配置/升级镜像/回滚上一版本；异常时使用「诊断」查看容器状态、退出码、OOM、特权、挂载与日志尾部。组件异常不依赖登录节点手工操作，但节点离线时需先恢复 node-agent。
5. **OOM 恢复**：先 `docker inspect` 确认 `OOMKilled=true` 与重启策略，执行 `docker compose up -d --no-deps <service>`；堆转储位于 `deploy/docker-compose/docker_data/heapdumps/`。长期处理需核对容器内存上限、JVM 堆或 Python worker 峰值，避免并发重负载。
6. **数据库异常/迁移失败**：用 `docker logs maas-model-service`、`docker logs maas-postgres` 检查；确认镜像版本与数据库版本匹配，不要直接修改已执行迁移，恢复数据目录前必须先备份。
7. **节点离线恢复**：检查 node-agent 日志、控制面地址、bootstrap token、网关限流（429）与旧限流键；必要时在组件/节点页面重启相关组件。限流清理使用 `deploy/scripts/clear-ratelimit.sh`。
8. **本地数据重置（仅演示/开发且已备份）**：`docker compose down` 后删除 `deploy/docker-compose/docker_data/` 会清空 PostgreSQL、MinIO、Nacos、Redis 数据，禁止对生产目录执行。

### 3. 查日志

1. **组件日志**：`/components/:componentId` 的「日志」卡片展示最近 300 行，容器运行中每 5 秒刷新；「诊断」弹窗同时返回容器日志尾部。节点详情 `/nodes/:nodeId` 的「日志」页签可按组件/关键字检索。
2. **构建/拉取日志**：构建任务 `/images/builds/:id` 展示构建器日志与状态事件；基础镜像详情页展示拉取日志与结构/扫描状态；拉取队列弹窗展示任务错误信息。
3. **容器日志**：`docker logs -f maas-gateway`、`docker logs -f maas-image-service`、`docker compose logs --tail=200 maas-gateway`；合并采集可使用 `docker compose logs --tail=200 > /tmp/openmaas-logs.txt`。
4. **日志格式与级别**：业务日志默认 `INFO`，统一英文 `[模块缩写] 动词 名词 key=value` 格式（如 `[GATEWAY]`、`[REST]`、`[DB QUERY]`、`[PIPELINE LEASE]`、`[IMAGE PULL]`/`[IMAGE MIRROR]`/`[IMAGE ROLLBACK]`/`[IMAGE GC]`、`[GPU ALERT]`）。排障时可用 env `LOGGING_LEVEL_COM_MAAS=DEBUG` 临时开启，完成后恢复；Java 控制台经 `logback-spring.xml` 异步输出。
5. **脱敏**：网关日志中的 `authorization/cookie/token/x-user-permissions` 会脱敏；向外提交日志前仍需删除 Token、密码、内网 IP、数据库连接串与对象存储密钥。

### 4. 检查依赖组件

| 依赖 | 容器/入口 | 检查方式 | 常见问题 |
|---|---|---|---|
| PostgreSQL | `maas-postgres`，宿主 `15432` | `docker exec -it maas-postgres psql -U maas -d maas -c '\dn'`；查看容器健康 | 业务表缺失、连错库、误叠 E2E overlay → [FAQ 05](../ref/deployment-faq/05-dependencies.md) / [FAQ 07](../ref/deployment-faq/07-runtime-recovery.md) |
| MinIO | `maas-minio`，宿主 `19000/19001` | `curl -f http://localhost:19000/minio/health/live`；核对桶与挂载 | 预签名 URL 指向容器名、CORS、公网端点配置 → [FAQ 05](../ref/deployment-faq/05-dependencies.md) |
| Redis | `maas-redis`，宿主 `16379` | `docker exec maas-redis redis-cli ping` 期望 `PONG` | 密码/地址不一致、网络隔离 |
| Nacos | `maas-nacos`，宿主 `18848` | `curl -f http://localhost:18848/nacos` | 启动慢、端口冲突、数据库未就绪 |
| 网关 | `maas-gateway`，宿主 `18080` | `curl -s http://localhost:18080/actuator/health`；查看路由日志 | 503/500、旧容器 IP、限流 429 → [FAQ 05](../ref/deployment-faq/05-dependencies.md) / [Troubleshooting](../ref/troubleshooting.md) |
| 镜像仓库 | `maas-registry`（Zot，profile `registry`，宿主 `15000`） | `curl -s http://localhost:15000/v2/_catalog`；`docker buildx imagetools inspect` | on-demand sync 挂起、TLS/CA、磁盘水位 → [Troubleshooting](../ref/troubleshooting.md) |
| 监控（可选） | `deploy/monitoring/` | Prometheus/Alertmanager/Grafana 容器状态与 Targets | 外部网络名、SMTP/Webhook 配置 → 监控说明 |

依赖检查命令均可配合 `docker logs -f <container>` 定位；涉及容器重建后统一检查网关是否需要重建。

### 5. 按现象定位常见故障

| 现象/关键字 | 处理入口 |
|---|---|
| 日常栈报 `relation "xxx" does not exist`、数据为空 | 严禁 E2E overlay；[部署 FAQ 07](../ref/deployment-faq/07-runtime-recovery.md)、事故记录 |
| 重建服务后网关 500 / `Connection refused` | [部署 FAQ 07](../ref/deployment-faq/07-runtime-recovery.md)、[Troubleshooting](../ref/troubleshooting.md) |
| `OutOfMemoryError` / `OOMKilled` / 容器不自动重启 | [部署 FAQ 07](../ref/deployment-faq/07-runtime-recovery.md)、[Troubleshooting](../ref/troubleshooting.md)、容器韧性规划 |
| 节点离线、agent 反复 HTTP 429 | [Troubleshooting](../ref/troubleshooting.md)、[部署 FAQ 07](../ref/deployment-faq/07-runtime-recovery.md) |
| 组件容器内 `localhost` 连接被拒 / 环境变量未注入 | [Troubleshooting](../ref/troubleshooting.md) |
| 基础镜像拉取失败（415/400/416/closed）、拉取不恢复 | [Troubleshooting](../ref/troubleshooting.md)、[FAQ 06](../ref/deployment-faq/06-build-images.md) |
| 安全扫描失败、`trivy` 不存在、扫描一直 running | [Troubleshooting](../ref/troubleshooting.md)、[镜像与环境变量](../ref/deploy-env.md)、[第六章](./06-images-and-registries.md) |
| 构建器离线/多架构构建失败/buildkit 异常 | buildkitd Runbook、[多架构镜像构建](../ref/multi-arch-build.md)、[第六章](./06-images-and-registries.md) |
| 镜像 tag 解析挂起、registry on-demand sync | [Troubleshooting](../ref/troubleshooting.md) |
| 界面整体变慢、DEBUG 日志过多 | [Troubleshooting](../ref/troubleshooting.md)、[部署 FAQ 10](../ref/deployment-faq/10-appendix.md) |
| 登录被踢/频繁要求登录、Token/权限异常 | [Troubleshooting](../ref/troubleshooting.md)、[部署 FAQ 08](../ref/deployment-faq/08-security-access.md) |
| serving-service 健康 DOWN / 网关 503 | [部署 FAQ 07](../ref/deployment-faq/07-runtime-recovery.md) |
| 流水线卡在 QUEUED、租约失联、审批/预算/日志检索 | [AI 流水线运维 Runbook](../ref/pipeline-operations-runbook.md) |
| GPU 租约、释放未确认、显存不足、告警邮件 | [第四章](./04-gpu-governance.md)、[Troubleshooting](../ref/troubleshooting.md)、[通知与审计](./07-notifications-and-audit.md) |
| 计算节点磁盘增长、同基模重复下载 | [Troubleshooting](../ref/troubleshooting.md) |
| 网络/镜像源/Maven/PyPI/HF 拉取问题 | [部署 FAQ 02](../ref/deployment-faq/02-network-registry.md) |
| 磁盘/资源不足、Windows WSL 问题 | [部署 FAQ 03](../ref/deployment-faq/03-disk-resources.md) |
| `.env`/端口/密码/启动顺序问题 | [部署 FAQ 04](../ref/deployment-faq/04-config-startup.md) |
| 时区/海外部署时间偏移 | [部署时区指南](../ref/deployment-timezone.md) |

### 6. 常见巡检与守卫脚本

- `bash deploy/scripts/check-container-oom.sh [--fail-on-oom]`：巡检 OOMKilled、重启次数与重启策略。
- `bash deploy/scripts/check-container-restart.sh`：校验长期运行容器重启策略。
- `bash deploy/scripts/check-java-memory.sh`、`bash deploy/scripts/check-python-memory.sh`：核对容器内存上限与运行时基线。
- `bash deploy/scripts/check-gpu-workloads.sh`：检查新增 GPU compose 服务是否登记并接入租约。
- `bash deploy/scripts/check-resource-profile.sh`：检查 cgroup/slice/CPU/内存/磁盘前置条件。

## 字段与权限

| 入口/字段 | 说明 | 默认值 | 风险 |
|---|---|---|---|
| 网关健康检查 | `http://localhost:18080/actuator/health` | — | 仅反映网关及暴露的健康组件 |
| 页面健康状态 | `/settings`「关于」调用 `/api/v1/system/public-config` | — | 仅代表公共配置接口可达 |
| 容器重启策略 | Compose 长期运行容器 `restart: unless-stopped` | `unless-stopped` | 策略缺失会导致 OOM 后不自动重启 |
| 日志级别 | `LOGGING_LEVEL_COM_MAAS`、框架级 DEBUG 环境变量 | `INFO` | DEBUG 会显著增加日志与延迟，需及时关闭 |
| `docker_data` | 本地 PostgreSQL/MinIO/Nacos/Redis 数据目录 | `deploy/docker-compose/docker_data` | 删除即清空本地数据 |
| 堆转储 | image-service 等 OOM 堆转储目录 | `docker_data/heapdumps/` | 含内存数据，注意保管与清理 |
| `MAAS_INTERNAL_TOKEN` | 服务间内部接口令牌 | Compose 环境配置 | 不一致会导致内部调用 403 |
| `MAAS_BOOTSTRAP_TOKEN` | 节点接入/运行时握手令牌 | `dev-bootstrap-token`（生产需覆盖） | 影响节点上线与运行时鉴权 |

权限说明：页面侧组件/节点操作受管理角色与权限控制；宿主机 `docker compose`、日志与数据目录操作需运维主机权限。审计日志仅平台管理员/租户管理员可查询，详见[通知与审计](./07-notifications-and-audit.md)。修改 `.env` 后需要重建对应容器使配置生效。

## 验证结果

- `curl -s http://localhost:18080/actuator/health` 返回 `UP`；`docker compose ps` 中目标服务为 `healthy/running`；`docker inspect` 显示 `oom=false` 且重启策略为 `unless-stopped`。
- 页面 `/settings`「关于」显示「正常」；`/components` 中组件状态正确刷新，诊断弹窗可获取容器状态与日志。
- 日志中不再持续出现 `ERROR`/OOM/健康检查失败；调整日志级别后确认 `LOGGING_LEVEL_COM_MAAS` 已恢复 INFO 或已重建容器。
- 依赖检查：PostgreSQL `\dn` 可见业务 schema，MinIO health 返回 200，Redis `PING` 返回 `PONG`，Nacos 页面/探测返回 200。
- 监控栈启动后 Prometheus Targets 为 `UP`，Alertmanager 配置加载正常；巡检脚本输出无异常。

## 风险与回滚

- **严禁日常环境使用 `docker-compose.e2e.yml`**：该 overlay 会把 PostgreSQL/MinIO/Nacos/Redis 切到独立 E2E 命名卷，可能表现为数据整体丢失；应使用独立 project 名在专用测试环境运行。误用后按 事故记录 与 FAQ 07 恢复挂载。
- **慎用 `docker compose down -v` 或删除 `docker_data/`**：会删除本地持久化数据且不可恢复；执行前确认环境并完成备份。
- **单服务重建/网关重建**会有短暂不可用；重建后若仍异常，检查容器名称、健康检查、Nacos 注册与网关路由目标，再按需回滚镜像 tag。
- **组件升级/回滚**：组件详情支持回滚上一版本与编辑配置；操作前确认节点在线和配置正确，避免同时重建多个被网关强依赖的服务。
- **数据库迁移失败**：不要手工改写已执行迁移或直接替换数据目录；先保留日志与备份，再匹配镜像/数据库版本。
- **调试日志**：排障后忘记关闭 DEBUG 会放大日志量并拖慢请求；网关禁止开启框架级 DEBUG 以免输出完整请求头。
- **日志/Issue 脱敏**：提交 Issue 或日志前删除 Token、密码、内网 IP、数据库连接串与 MinIO 密钥。

## 相关文档

- [故障排查（Troubleshooting）](../ref/troubleshooting.md)
- [部署常见问题（FAQ）](../ref/deployment-faq/README.md)
- [部署 FAQ：依赖组件](../ref/deployment-faq/05-dependencies.md)
- [部署 FAQ：运行与恢复](../ref/deployment-faq/07-runtime-recovery.md)
- [部署 FAQ：安全与访问](../ref/deployment-faq/08-security-access.md)
- [部署 FAQ：附录与日志采集](../ref/deployment-faq/10-appendix.md)
- [部署环境变量规范](../ref/deploy-env.md)
- [AI 流水线运维 Runbook](../ref/pipeline-operations-runbook.md)
- 容器持续运行与 OOM 韧性
- Java 微服务运行时治理
- [部署时区指南](../ref/deployment-timezone.md)
- 监控与告警说明
- [第三章：节点与运行时](./03-nodes-and-runtime.md)
- [第六章：镜像与构建器](./06-images-and-registries.md)
- [第七章：通知与审计](./07-notifications-and-audit.md)
