# Quickstart

[English](./quickstart.en.md) | [简体中文](./quickstart.md)

> Goal: start OpenMaas from source on a single Linux + CPU machine, open the web console, and complete the first login.

## Prerequisites

- Linux (fully validated) or Windows + WSL2 (minimal build / core stack only)
- Docker 24+
- Docker Compose v2
- 16 GB+ RAM and 20 GB+ free disk recommended
- Network access to Maven / npm / PyPI sources for the first build

## 1. Get the Code

```bash
git clone https://gitee.com/openmaas-org/openmaas.git
cd openmaas
```

## 2. Start a Single-Node Environment

```bash
bash deploy/scripts/quickstart.sh
```

The script generates `.env.quickstart` with random secrets, builds base images, and starts the single-node stack with Docker Compose. The first build can take time.

Endpoints:

```text
Web:      http://localhost:5173
Gateway:  http://localhost:18080
Username: admin
The startup script prints the initial administrator password.
```

## 3. First Steps

1. Confirm that compute nodes and runtime components are online;
2. Register and pull a base model (HuggingFace and ModelScope supported by default);
3. Import or register a dataset;
4. Create a training job and inspect metrics and logs;
5. Register the resulting artifact;
6. Create an inference service and call the OpenAI-compatible endpoint;
7. Run evaluation, compression, or a pipeline when needed.

## 4. Use the Pipeline

In the web UI, open **Pipelines**:

```text
choose a goal → choose resources → choose a template
→ preflight → create a run → start
```

You can also save a pipeline definition first and reference it from a trigger for Cron or Webhook automation.

## 5. Stop and Clean Up

```bash
cd deploy/docker-compose
docker compose --env-file .env.quickstart \
  -f docker-compose.yml -f docker-compose.quickstart.yml down
```

Data is preserved in `docker_data/`; delete that directory only after confirming cleanup.

## 6. Troubleshooting

- Slow first startup: many images are required; wait for completion.
- Port conflicts: update `.env.quickstart` and restart.
- Docker Hub failures in China: try `bash deploy/scripts/quickstart.sh --china-mirror` (optional capabilities such as `image-service` may require it).
- MinIO image rejected by a mirror: use a proxy or import the pinned tag offline; do not switch to `latest`.
- Model pull failure: check network, HuggingFace/ModelScope endpoint settings, and tokens.
- ModelScope dependency: Quickstart defaults to `INSTALL_MODELSCOPE=true`; set it to `false` if not needed.
- GPU unavailable: check node architecture, drivers, images, and device mappings.
- Preflight failure: fix the reported resource or compatibility issue before starting.

## Supported Scope and Known Limitations

- The default validated path is single-node Linux + CPU;
- CUDA / ROCm GPU workloads require matching base images and drivers and are outside the default CPU Quickstart;
- Prebuilt public images will be published with the release; use the source build until then;
- Scanner, GPU inference, image generation, speech, and translation are optional capabilities enabled on demand.

## More

- [Deployment](./deployment.en.md)
- [Architecture](./architecture.en.md)
- [Development](./development.en.md)
- [Security](../SECURITY.en.md)
