# OpenMaas 管理员指南

[简体中文](./README.md) | [English](./README.en.md)

> 面向平台管理员和租户管理员：用户与权限、系统设置、节点与运行时、GPU 治理、存储治理、镜像构建和审计通知。
> 安装与部署请参见 [Quickstart](../quickstart.md)、[部署环境变量](../ref/deploy-env.md) 和 [部署常见问题](../ref/deployment-faq/README.md)。

## 章节

| 章节 | 内容 |
|---|---|
| [01 租户、用户与角色](./01-tenants-users-roles.md) | 租户、用户、内置角色、权限与重置密码 |
| [02 系统设置](./02-system-settings.md) | 公共访问配置、公告/策略与运行参数 |
| [03 节点与运行时](./03-nodes-and-runtime.md) | 节点接入、组件、运行时注册和健康状态 |
| [04 GPU 治理](./04-gpu-governance.md) | 资源视图、租约、队列、事件和告警 |
| [05 存储治理](./05-storage-governance.md) | 存储使用、清理任务、制品保留和空间回收 |
| [06 镜像与构建器](./06-images-and-registries.md) | 基础镜像、规格、构建器与镜像拉取 |
| [07 通知与审计](./07-notifications-and-audit.md) | 通知中心、审计日志和告警设置 |
| [08 运维与故障排查](./08-operations-and-troubleshooting.md) | 服务健康、恢复和排障入口 |

## 页面模板

每章统一使用 [_template.md](./_template.md) 的结构：概述、适用对象、前置条件、入口、操作步骤、字段说明、验证、风险与回滚、相关文档。

## 截图与示例约定

- 截图使用浅色主题，并遵循用户指南的截图规范；
- 中英文文档分别使用对应语言界面截图；
- 仅使用演示环境 seed 数据，不展示真实 Token、密码、客户数据或内网地址。
