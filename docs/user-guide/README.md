# OpenMaas 用户指南

[简体中文](./README.md) | [English](./README.en.md)

> 面向使用 OpenMaas 控制台的业务用户、算法工程师和租户操作员。
> 部署与安装请先阅读 [Quickstart](../quickstart.md) 和 [部署常见问题](../ref/deployment-faq/README.md)；平台运维与租户治理请阅读 [管理员指南](../admin-guide/README.md)。

## 阅读方式

- 第一次使用：从「快速开始」开始，按「界面与导航」了解页面结构；
- 完成一次完整链路：按「基座模型 → 数据集 → 训练 → 模型制品 → 推理服务 → 评测」阅读；
- 使用高级能力：按需阅读「模型压缩」「训推流水线」和「应用」章节；
- 遇到问题：查看「常见问题」或 [平台故障排查](../ref/troubleshooting.md)。

## 章节

| 章节 | 内容 |
|---|---|
| [01 快速开始](./01-getting-started.md) | 登录、首次配置、角色与基本操作 |
| [02 界面与导航](./02-navigation-and-account.md) | 侧边栏、工作台、主题、语言、通知和个人设置 |
| [03 基座模型](./03-base-models.md) | 注册、拉取、扫描、变体与文件预览 |
| [04 数据集](./04-datasets.md) | 注册、上传、导入、预览、版本、扫描和子集 |
| [05 训练](./05-training.md) | 创建训练任务、监控、暂停/恢复、日志和指标 |
| [06 模型制品](./06-model-artifacts.md) | 制品详情、Model Card、晋级和发布治理 |
| [07 推理与 OpenAI 接入](./07-inference-and-openai.md) | 推理端点、对话、模型别名和租户级 API Key |
| [08 模型评测](./08-evaluation.md) | 金标集、评测任务、结果和门禁摘要 |
| [09 模型压缩](./09-model-compression.md) | 压缩方案、任务、质量报告和制品输出 |
| [10 训推流水线](./10-pipelines.md) | 预检、运行、阶段状态、模板、触发器和审批 |
| [11 元境对话](./11-chat.md) | 多模态对话应用 |
| [12 语音中心](./12-speech.md) | ASR、TTS 与语言目录 |
| [13 翻译](./13-translation.md) | 文本翻译、语言路由和术语表 |
| [14 图像生成](./14-image-generation.md) | 文生图、参考图、任务队列和快照 |
| [15 智伴助手](./15-assistant.md) | 在线助手、知识库和上下文 |
| [16 模型体验](./16-model-playground.md) | 模型服务调试与平台会话调用 |
| [17 常见问题](./17-troubleshooting.md) | 用户侧问题与处理入口 |
| [术语表](./appendix-glossary.md) | 常用术语与缩写 |

## 页面模板

每章统一使用 [_template.md](./_template.md) 的结构：概述、适用角色、页面入口、操作步骤、字段说明、结果验证、常见问题、相关文档。

## 截图约定

- 默认浅色主题，使用产品现有设计令牌（主色 `#2563eb`）；
- 中文文档使用中文界面截图，英文文档使用英文界面截图；
- 截图放在 `docs/images/user-guide/zh/` 与 `docs/images/user-guide/en/`，文件名与章节语义对应；
- 图片中的示例数据只使用演示环境 seed 数据，不包含真实客户信息或密钥。
