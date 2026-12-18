# OpenMaas User Guide

[English](./README.en.md) | [简体中文](./README.md)

> For business users, ML engineers, and tenant operators using the OpenMaas console.
> For installation and deployment, start with [Quickstart](../quickstart.en.md) and the [Deployment FAQ](../ref/deployment-faq/README.en.md). For platform operations and tenant governance, see the [Admin Guide](../admin-guide/README.en.md).

## How to Read

- First time: start with Getting Started, then read Interface and Navigation;
- End-to-end workflow: Base Models → Datasets → Training → Model Artifacts → Inference → Evaluation;
- Advanced features: read Model Compression, Training & Inference Pipelines, and Applications as needed;
- Troubleshooting: see FAQ or [Platform Troubleshooting](../ref/troubleshooting.en.md).

## Chapters

| Chapter | Topics |
|---|---|
| [01 Getting Started](./01-getting-started.en.md) | Login, first-time setup, roles, basic operations |
| [02 Interface and Navigation](./02-navigation-and-account.en.md) | Sidebar, dashboard, theme, language, notifications, account |
| [03 Base Models](./03-base-models.en.md) | Register, pull, scan, variants, file preview |
| [04 Datasets](./04-datasets.en.md) | Register, upload, import, preview, versions, scanning, subsets |
| [05 Training](./05-training.en.md) | Create jobs, monitor, pause/resume, logs, metrics |
| [06 Model Artifacts](./06-model-artifacts.en.md) | Artifact detail, Model Card, promotion, release governance |
| [07 Inference and OpenAI Access](./07-inference-and-openai.en.md) | Endpoints, chat, model aliases, tenant API keys |
| [08 Evaluation](./08-evaluation.en.md) | Golden sets, eval tasks, results, gate summary |
| [09 Model Compression](./09-model-compression.en.md) | Plans, jobs, quality reports, output artifacts |
| [10 Pipelines](./10-pipelines.en.md) | Preflight, runs, stages, templates, triggers, approvals |
| [11 Chat](./11-chat.en.md) | Multimodal chat application |
| [12 Speech Center](./12-speech.en.md) | ASR, TTS, language catalog |
| [13 Translation](./13-translation.en.md) | Text translation, language routing, glossary |
| [14 Image Generation](./14-image-generation.en.md) | Text-to-image, reference images, queue, snapshots |
| [15 Assistant](./15-assistant.en.md) | Online assistant, knowledge base, context |
| [16 Model Playground](./16-model-playground.en.md) | Model service debugging and platform session calls |
| [17 Troubleshooting](./17-troubleshooting.en.md) | User-side troubleshooting entry points |
| [Glossary](./appendix-glossary.en.md) | Common terms and abbreviations |

## Page Template

Each chapter follows [_template.en.md](./_template.en.md): Overview, Intended Audience, Entry Points, Steps, Field Reference, Verify Result, FAQ, Related Documents.

## Screenshot Conventions

- Light theme with existing product design tokens (primary `#2563eb`);
- Chinese docs use Chinese UI screenshots; English docs use English UI screenshots;
- Screenshots live under `docs/images/user-guide/zh/` and `docs/images/user-guide/en/` with semantic filenames;
- Screenshots use only deterministic demo seed data, with no customer data or secrets.
