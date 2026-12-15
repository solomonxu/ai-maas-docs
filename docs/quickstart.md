# 快速开始（Quickstart）

[简体中文](./quickstart.md) | [English](./quickstart.en.md)

> 目标：在单台 Linux + CPU 机器上从源码启动 OpenMaas，打开 Web 控制台并完成首次登录。

## 前置条件

- Linux（完整验证）或 Windows + WSL2（仅建议最小构建/核心栈验证）
- Docker 24+
- Docker Compose v2
- 建议 16 GB 以上内存、20 GB 以上可用磁盘
- 首次构建需要访问 Maven / npm / PyPI 依赖源

## 1. 获取代码

```bash
git clone https://gitee.com/openmaas-org/openmaas.git
cd openmaas
```

## 2. 启动单机环境

```bash
bash deploy/scripts/quickstart.sh
```

脚本会生成 `.env.quickstart` 与随机密钥，构建基础镜像，并通过 Docker Compose 启动单机栈。首次构建耗时较长。

入口：

```text
Web:      http://localhost:5173
Gateway:  http://localhost:18080
账号:     admin
密码:     启动脚本输出
```

## 3. 首次使用建议顺序

1. 确认计算节点和运行时组件在线；
2. 登记基座模型并拉取（默认支持 HuggingFace 与 ModelScope）；
3. 导入或登记数据集；
4. 创建训练任务，查看指标和日志；
5. 注册模型制品；
6. 创建推理服务，使用 OpenAI 兼容端点调用；
7. 按需运行评测、压缩和流水线。

## 4. 使用流水线

在 Web 中进入“训推流水线”：

```text
选择目标 → 选择资源 → 选择模板 → 预检 → 创建运行 → 启动
```

也可以先保存“流水线定义”，再在触发器页面引用，用于 Cron 或 Webhook 自动化。

## 5. 停止与清理

```bash
cd deploy/docker-compose
docker compose --env-file .env.quickstart \
  -f docker-compose.yml -f docker-compose.quickstart.yml down
```

保留数据，不删除 `docker_data/`。如需彻底清理本地数据，确认后再删除该目录。

## 6. 常见问题

- 首次启动慢：镜像较多，耐心等待；
- 端口冲突：修改 `.env.quickstart` 后重启；
- 中国网络拉取 Docker Hub 失败：可使用 `bash deploy/scripts/quickstart.sh --china-mirror`（`image-service` 等功能按需使用）；
- MinIO 镜像拉取被镜像站拒绝：配置代理或离线导入固定 tag 镜像，不要使用 `latest`；
- 模型拉取失败：检查网络、HuggingFace/ModelScope endpoint 配置和 Token；
- ModelScope 依赖：Quickstart 默认设置 `INSTALL_MODELSCOPE=true`；不需要时可设为 `false`；
- GPU 不可用：检查节点架构、驱动、镜像和设备映射；
- 预检失败：先根据预检项修复资源或兼容性问题，再启动。

## 支持范围与已知限制

- 默认验证路径为 Linux 单机 + CPU；
- CUDA / ROCm GPU 需要对应基础镜像与驱动环境，不在默认 CPU Quickstart 路径内；
- 公共预构建镜像将随 Release 发布；未发布前请使用源码构建；
- 镜像扫描器、GPU 推理、图像生成、语音、翻译等可选能力按需启用。

## 更多

- [部署](./deployment.md)
- [架构](./architecture.md)
- [开发](./development.md)
- [安全](../SECURITY.md)
