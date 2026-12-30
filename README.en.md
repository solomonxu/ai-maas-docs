# OpenMaas

> **Open Model-as-a-Service** · Self-hosted AI platform · Base-model agnostic

[English](./README.en.md) | [简体中文](./README.md)

> GitHub: https://github.com/solomonxu/ai-maas-docs · Gitee: https://gitee.com/solomonxu/ai-maas-docs

OpenMaas is a self-hosted platform for model training, inference, and evaluation. It covers base models, datasets, training, model artifacts, inference services, evaluation, model compression, image management, and resource governance, and connects these capabilities through a unified training-to-inference pipeline.

> **Current release:** `v0.2.1` · Code repository: [Gitee](https://gitee.com/openmaas-org/openmaas) / [GitHub](https://github.com/openmaas-org/openmaas)
> **License:** [Apache-2.0](./LICENSE)
> **Authors:** OpenMaas Team · XU Meng (许猛)

## Capability Map

![OpenMaas Capability Map](./docs/public-assets/readme/openmaas-capability-map.en.svg)

The platform organizes base models, datasets, training, compression, evaluation, artifacts, inference, and applications on a unified governance foundation, covering the full path from asset onboarding to business delivery.

## Why OpenMaas

- **Self-hosted**: Data, models, and run records stay in your own environment, suitable for compliance-sensitive scenarios such as finance, legal, and government.
- **Base-model agnostic**: Unified model description and inference backend adaptation; swapping base models such as Qwen, Llama, or DeepSeek requires no business code changes.
- **End-to-end**: From model pulling, data import, training, artifacts, and inference to evaluation, covering the complete training and inference chain.
- **Pipeline as a run**: Preflight snapshots, stage state machines, database leases, and failure recovery make long-running cross-service transactions recoverable, explainable, and governable.
- **Operational governance**: Tenant isolation, permissions, audit, GPU resource governance, cost aggregation, and release gates.

## Architecture Overview

![OpenMaas Deployment & Runtime Topology](./docs/public-assets/readme/openmaas-runtime-topology.en.svg)

The platform is accessed through the Web console and API clients, enters the Java management plane and WebSocket Runtime Hub via Spring Cloud Gateway, controls Python runtimes and compute nodes, and shares PostgreSQL, Silo (MinIO-compatible object storage), Redis, and Nacos. It supports single-host Compose, split management/runtime deployment, and Helm/K8s. For detailed architecture, see [Architecture](./docs/architecture.en.md); for full documentation, see the documentation site.

## Core Capabilities

| Module | Capabilities |
|---|---|
| Base Model | Registration, pulling, scanning, variant assets |
| Dataset | Import, scanning, versions, subsets, lineage |
| Training | LoRA/QLoRA/full-parameter, multi-paradigm training, job lifecycle |
| Model Artifact | Artifact registration, promotion, Model Card, publication governance |
| Inference Service | Multi-engine runtimes, OpenAI-compatible endpoints, API Key |
| Evaluation | Golden sets, evaluation jobs, quality gates |
| Model Compression | Quantization, pruning, distillation, quality reports |
| Training & Inference Pipeline | Preflight, stage state machine, recovery, cost, approval, triggers |
| Resource Governance | GPU leases, queues, nodes, images, and capacity views |
| App Plane | Chat, Speech, Translation, Image Generation (optional) |

## End-to-End Model Lifecycle

![OpenMaas End-to-End Model Lifecycle](./docs/public-assets/readme/openmaas-model-lifecycle.en.svg)

The training and inference pipeline connects asset onboarding, model R&D, artifact release, inference experience, and the app center into a recoverable and governable run through preflight snapshots, stage state machines, failure recovery, approval, and cost aggregation.

## Quick Start

> **First deployment?** For China-network image pull failures, WSL, port, or disk issues, read the First Deployment Checklist below and the [Deployment FAQ](./docs/ref/deployment-faq/README.en.md) first.

CPU single-machine experience (source build, no internal registry dependency):

```bash
git clone https://gitee.com/openmaas-org/openmaas.git
cd openmaas
bash deploy/scripts/quickstart.sh
```

The startup script detects the host IP automatically and prints the actual access URLs at the end:

| Scenario | Desktop browser URL | Notes |
|---|---|---|
| Local machine / SSH tunnel / IDE port forwarding | `http://localhost:5173` | Web login page; port forwarding recommended for remote environments |
| LAN / cloud host | `http://<host-ip>:5173` | Allow 5173 in the firewall/security group; 19000 is also needed for file preview |
| Gateway API / health check | `http://<host-ip>:18080` | Not the Web login page; health check at `/actuator/health` |

For remote SSH, use port forwarding (no public ports):

```bash
ssh -N -L 5173:127.0.0.1:5173 -L 19000:127.0.0.1:19000 \
  -L 18080:127.0.0.1:18080 -L 19001:127.0.0.1:19001 <user>@<host>
```

For localhost-only access use `MAAS_HOST_IP=127.0.0.1 bash deploy/scripts/quickstart.sh`; to specify an IP use `--host-ip <IP>`. The first build takes a while; see [Quickstart](./docs/quickstart.en.md) for detailed steps.

### First Deployment Checklist

1. **Environment prerequisites**: first follow [00 Environment Prerequisites](./docs/ref/deployment-faq/00-prerequisites.en.md) to install and verify Git, Docker 24+, and Compose v2 (run `bash deploy/scripts/preflight-env.sh` for a one-command preflight); Linux or Windows 11 + WSL2 recommended (keep the repository under `~/` in WSL2, not `/mnt/c`); 16 GB+ RAM and 20 GB+ free disk recommended. For an already-installed environment, see [FAQ 01 Environment and Installation](./docs/ref/deployment-faq/01-environment.en.md).
2. **Shortest start**: run `bash deploy/scripts/quickstart.sh` from the repository root (the first build takes a while).
3. **Image pulls on Chinese networks**:
   - Source build: `bash deploy/scripts/quickstart.sh --china-mirror` or `--mirror <url>`;
   - Prebuilt images via `--pull` (ghcr): if unreachable, use a proxy/registry mirror or offline import; see [FAQ 02 Network and Registries](./docs/ref/deployment-faq/02-network-registry.en.md).
4. **Success check**: open the Web address printed by Quickstart (local/tunnel `http://localhost:5173`, LAN/cloud `http://<host-ip>:5173`); account `admin`, password printed by the startup script; Gateway `http://<host-ip>:18080` is the API entry (not the login page).
5. **Locate common errors by keyword**:

| Error keyword | Where to look |
|---|---|
| `git: command not found`, `docker: command not found`, `Cannot connect to the Docker daemon` | [FAQ 00 Environment Prerequisites](./docs/ref/deployment-faq/00-prerequisites.en.md) |
| `failed to resolve source metadata`, `registry-1.docker.io timeout`, `network is unreachable` | [FAQ 02 Network and Registries](./docs/ref/deployment-faq/02-network-registry.en.md) |
| `docker could not be found`, `bad interpreter: ^M` | [FAQ 01 Environment and Installation](./docs/ref/deployment-faq/01-environment.en.md) |
| `required variable ... is missing`, `address already in use`, `Blocked request` / non-localhost 403 | [FAQ 04 Configuration and Startup](./docs/ref/deployment-faq/04-config-startup.en.md) |
| `no space left on device`, `OOMKilled`, `OutOfMemoryError` | [FAQ 03 Disk and Resources](./docs/ref/deployment-faq/03-disk-resources.en.md) |
| `relation "xxx" does not exist`, `Connection refused`, Gateway 500 | [FAQ 07 Runtime and Recovery](./docs/ref/deployment-faq/07-runtime-recovery.en.md) |
| image digest resolution failures, `416` | [FAQ 06 Build and Images](./docs/ref/deployment-faq/06-build-images.en.md) |

Full troubleshooting: [Deployment FAQ](./docs/ref/deployment-faq/README.en.md) and [Platform Troubleshooting](./docs/ref/troubleshooting.en.md).

Public prebuilt CPU images (`linux/amd64`) are available on GHCR:

```bash
OPENMAAS_REGISTRY=ghcr.io/openmaas-org bash deploy/scripts/quickstart.sh --pull
```

## Supported Scope and Known Limitations

- **Default verification path**: Linux single machine + CPU; the full CPU Quickstart has been verified on Ubuntu Linux.
- **Windows / WSL2**: Recommended only for minimal builds or core stack verification; full end-to-end verification should use a Linux machine.
- **Public prebuilt images**: Default Quickstart CPU `linux/amd64` images are published under `ghcr.io/openmaas-org/maas/*:0.2.1`; other architectures and GPU images must be built on demand.
- **CUDA / ROCm GPU**: Requires the corresponding GPU base images and driver environment, and is not part of the default CPU Quickstart path.
- **Optional capabilities**: Image scanner, GPU inference, image generation, speech, translation, etc. are enabled on demand or require additional resources.
- **ModelScope**: Quickstart installs ModelScope dependencies by default; if not needed, set `INSTALL_MODELSCOPE=false`.

For GPU inference, separated deployment, Helm, and offline deployment, see:

- [Deployment Environment Variables](./docs/ref/deploy-env.en.md)
- [Deployment FAQ](./docs/ref/deployment-faq/README.en.md)
- [Multi-Architecture Image Build](./docs/ref/multi-arch-build.en.md)
- [Pipeline Operations](./docs/ref/pipeline-operations-runbook.en.md)

## Documentation

| Document | Description |
|---|---|
| [Overview](./docs/overview.en.md) | Positioning, scope, and target users |
| [Architecture](./docs/architecture.en.md) | Services, control plane, and data |
| [Quickstart](./docs/quickstart.en.md) | Local startup and first steps |
| [Deployment](./docs/deployment.en.md) | Compose, split deployment, GPU, Helm, offline |
| [Development](./docs/development.en.md) | Development conventions and local workflow |
| [User Guide](./docs/user-guide/README.en.md) | Task-oriented user manual covering major modules |
| [Admin Guide](./docs/admin-guide/README.en.md) | Governance and operations manual for administrators |
| [Deployment FAQ](./docs/ref/deployment-faq/README.en.md) | First-deployment prerequisites, troubleshooting and error index |
| [Security](./SECURITY.en.md) | Security policy and reporting |
| [Dev Log](./docs/dev-log/) | Daily development records |
| [Technical Articles](./docs/articles/) | Building OpenMaas series |
| [WS Schema](./docs/protocol/ws-message-schema.json) | Runtime WebSocket message contract |

## Contributing

Issues, documentation improvements, and code contributions are welcome. Read [CONTRIBUTING.en.md](./CONTRIBUTING.en.md) before submitting; report security issues as described in [SECURITY.en.md](./SECURITY.en.md).

## License

This project is licensed under [Apache-2.0](./LICENSE). Third-party models, datasets, images, and dependencies remain subject to their respective licenses; see [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) for third-party component license notices.
