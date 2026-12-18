# Operations and Troubleshooting

[English](./08-operations-and-troubleshooting.en.md) | [简体中文](./08-operations-and-troubleshooting.md)

> Audience: platform administrators and operations personnel; requires running Docker Compose commands on the host or viewing container logs
> Prerequisites: in the deployment directory (single-machine default `deploy/docker-compose`); know the currently used Compose overlay, `.env` file, and control-plane port; have host/container log and database read-only troubleshooting permissions
> Risk level: Medium-high (restart, rebuild, and data directory operations may interrupt services or cause data loss)
> Verified version: checked against the current repository Compose, FAQ, and operations docs (2026-12-15)

## Overview

This chapter provides operations entry points and troubleshooting indexes for the OpenMaas management plane, covering:

- **Service Health**: gateway unified health check, health checks for each Java service and dependency containers, in-page health entry, observability metrics.
- **Start/Restart/Recovery**: startup order, single-service rebuild, node component recovery, OOM and database anomaly handling approaches.
- **Log Entry Points**: component detail logs, node log search, build task logs, container logs, and log level adjustment.
- **Dependency Components**: check methods and common issue links for PostgreSQL, MinIO, Redis, Nacos, gateway, and image registry.
- **Common Failure Handling**: jump to existing troubleshooting/FAQ/Runbook docs by symptom; full troubleshooting steps are not repeated in this chapter.

Boundary: this chapter does not replace [Troubleshooting](../ref/troubleshooting.md), the [Deployment FAQ](../ref/deployment-faq/README.md), or specialized Runbooks. Before data deletion, database recovery, or image rebuild, back up first and confirm the environment.


![Runtime components health](../images/admin-guide/en/components-health.png)

*Figure 1: Runtime components health*

## Entry Points

- Page: `/settings` → "About" shows version and backend health status (determines gateway/backend reachability via `GET /api/v1/system/public-config`, not equivalent to a full dependency health check).
- Runtime components: `/components` list and `/components/:componentId` details (status, metrics, event timeline, logs, diagnostics, container terminal, configuration, upgrade/rollback/retry).
- Compute nodes: `/nodes` and `/nodes/:nodeId` (node status, component list, log search, events).
- Builds and images: `/images/builds/:id` shows builder logs and events; `/images/base-images/:id` shows pull logs.
- Unified health check: `curl http://localhost:18080/actuator/health` (gateway); `/actuator/health` inside each Java service container.
- Monitoring stack (optional): `deploy/monitoring/docker-compose.monitoring.yml`, Prometheus `http://localhost:19090`, Alertmanager `http://localhost:19093`, Grafana `http://localhost:13000`.
- Command entry points: `docker compose ps/logs/up` under `deploy/docker-compose`; scripts under `deploy/scripts/`.

## Steps

### 1. Check service health status

1. View containers and health status:
   ```bash
   cd deploy/docker-compose
   docker compose ps
   docker inspect -f '{{.Name}} {{.State.Status}} health={{if .State.Health}}{{.State.Health.Status}}{{else}}-{{end}} oom={{.State.OOMKilled}} policy={{.HostConfig.RestartPolicy.Name}}' $(docker ps -aq)
   ```
   The Quickstart overlay files are `--env-file .env.quickstart -f docker-compose.yml -f docker-compose.quickstart.yml`.
2. Check the gateway unified entry: `curl -s http://localhost:18080/actuator/health`; returning `UP` means the gateway and its own health endpoint are normal.
3. Check business container health: container names such as `maas-model-service`, `maas-dataset-service`, `maas-training-service`, `maas-image-service`, `maas-serving-service`, `maas-admin-service`, `maas-gateway`, etc.; Compose uses `http://localhost:<port>/actuator/health` health checks for Java services.
4. Check the page entry: go to the "About" section of `/settings`; if backend health status shows "Normal", `/api/v1/system/public-config` is reachable; if "Unavailable", check gateway and dependencies per the next section first.
5. When metrics and trends are needed, start the monitoring stack: `docker compose -f deploy/monitoring/docker-compose.monitoring.yml up -d`, verify whether Prometheus Targets are `UP`, and check alerts in `deploy/monitoring/alerts.yml` such as container OOM, restart storms, Java service unreachable, image builder offline, and node offline.

### 2. Start, restart, and recovery

1. **Startup order**: `PostgreSQL → Nacos / Redis / MinIO → business services → Gateway → Web`. Compose has configured `depends_on` health conditions; first startup still requires waiting for initialization and Flyway migrations to complete.
2. **Daily startup**: `cd deploy/docker-compose && docker compose up -d --build`; never layer `docker-compose.e2e.yml` in daily environments.
3. **Single-service rebuild**: after modifying configuration or rebuilding a service, run:
   ```bash
   docker compose up -d --no-deps --force-recreate <service>
   ```
   If 500/"network anomaly" occurs via the gateway after container rebuild, check whether the gateway still points to the old container IP, and run `docker compose up -d --no-deps --force-recreate maas-gateway`.
4. **Node component operations**: on `/components` or the component detail page, start/stop/restart/retry/redeploy/edit configuration/upgrade image/rollback to previous version for running components; on anomalies use "Diagnose" to view container state, exit code, OOM, privilege, mounts, and log tail. Component anomalies do not require logging into the node for manual operations, but when the node is offline, recover node-agent first.
5. **OOM recovery**: first use `docker inspect` to confirm `OOMKilled=true` and the restart policy, then run `docker compose up -d --no-deps <service>`; heap dumps are in `deploy/docker-compose/docker_data/heapdumps/`. For long-term handling, verify container memory limits, JVM heap, or Python worker peak usage to avoid concurrent heavy load.
6. **Database anomalies/migration failure**: check with `docker logs maas-model-service` and `docker logs maas-postgres`; confirm image version matches database version, do not directly modify executed migrations, and back up before restoring the data directory.
7. **Node offline recovery**: check node-agent logs, control-plane address, bootstrap token, gateway rate limiting (429), and old rate-limit keys; restart related components on the component/node page if needed. Use `deploy/scripts/clear-ratelimit.sh` to clear rate limits.
8. **Local data reset (demo/development only and after backup)**: after `docker compose down`, deleting `deploy/docker-compose/docker_data/` clears PostgreSQL, MinIO, Nacos, and Redis data; never execute this against production directories.

### 3. Check logs

1. **Component logs**: the "Logs" card on `/components/:componentId` shows the latest 300 lines, refreshing every 5 seconds while the container is running; the "Diagnose" dialog also returns the container log tail. The "Logs" tab on node details `/nodes/:nodeId` supports search by component/keyword.
2. **Build/pull logs**: build tasks `/images/builds/:id` show builder logs and state events; base image detail pages show pull logs and structure/scan state; the pull queue dialog shows task error messages.
3. **Container logs**: `docker logs -f maas-gateway`, `docker logs -f maas-image-service`, `docker compose logs --tail=200 maas-gateway`; for combined collection use `docker compose logs --tail=200 > /tmp/openmaas-logs.txt`.
4. **Log format and levels**: business logs default to `INFO`, unified English `[module abbreviation] verb noun key=value` format (such as `[GATEWAY]`, `[REST]`, `[DB QUERY]`, `[PIPELINE LEASE]`, `[IMAGE PULL]`/`[IMAGE MIRROR]`/`[IMAGE ROLLBACK]`/`[IMAGE GC]`, `[GPU ALERT]`). During troubleshooting temporarily enable env `LOGGING_LEVEL_COM_MAAS=DEBUG`, and restore after completion; Java console outputs asynchronously via `logback-spring.xml`.
5. **Redaction**: `authorization/cookie/token/x-user-permissions` in gateway logs are redacted; before submitting logs externally, still remove tokens, passwords, internal IPs, database connection strings, and object storage keys.

### 4. Check dependency components

| Dependency | Container/Entry | Check Method | Common Issues |
|---|---|---|---|
| PostgreSQL | `maas-postgres`, host `15432` | `docker exec -it maas-postgres psql -U maas -d maas -c '\dn'`; check container health | Missing business tables, wrong database, mistakenly layered E2E overlay → [FAQ 05](../ref/deployment-faq/05-dependencies.md) / [FAQ 07](../ref/deployment-faq/07-runtime-recovery.md) |
| MinIO | `maas-minio`, host `19000/19001` | `curl -f http://localhost:19000/minio/health/live`; verify buckets and mounts | Presigned URL points to container name, CORS, public endpoint configuration → [FAQ 05](../ref/deployment-faq/05-dependencies.md) |
| Redis | `maas-redis`, host `16379` | `docker exec maas-redis redis-cli ping` expects `PONG` | Password/address mismatch, network isolation |
| Nacos | `maas-nacos`, host `18848` | `curl -f http://localhost:18848/nacos` | Slow startup, port conflicts, database not ready |
| Gateway | `maas-gateway`, host `18080` | `curl -s http://localhost:18080/actuator/health`; check route logs | 503/500, old container IP, rate limit 429 → [FAQ 05](../ref/deployment-faq/05-dependencies.md) / [Troubleshooting](../ref/troubleshooting.md) |
| Image Registry | `maas-registry` (Zot, profile `registry`, host `15000`) | `curl -s http://localhost:15000/v2/_catalog`; `docker buildx imagetools inspect` | on-demand sync hangs, TLS/CA, disk watermark → [Troubleshooting](../ref/troubleshooting.md) |
| Monitoring (optional) | `deploy/monitoring/` | Prometheus/Alertmanager/Grafana container status and Targets | External network name, SMTP/Webhook configuration → Monitoring Guide |

Dependency check commands can all be combined with `docker logs -f <container>` for diagnosis; after any container rebuild, uniformly check whether the gateway needs rebuilding.

### 5. Locate common failures by symptom

| Symptom/Keyword | Handling Entry |
|---|---|
| Daily stack reports `relation "xxx" does not exist`, data empty | Strictly avoid E2E overlay; [Deployment FAQ 07](../ref/deployment-faq/07-runtime-recovery.md), Incident Record |
| Gateway 500 / `Connection refused` after service rebuild | [Deployment FAQ 07](../ref/deployment-faq/07-runtime-recovery.md), [Troubleshooting](../ref/troubleshooting.md) |
| `OutOfMemoryError` / `OOMKilled` / container does not auto-restart | [Deployment FAQ 07](../ref/deployment-faq/07-runtime-recovery.md), [Troubleshooting](../ref/troubleshooting.md), Container Resilience Plan |
| Node offline, agent repeatedly HTTP 429 | [Troubleshooting](../ref/troubleshooting.md), [Deployment FAQ 07](../ref/deployment-faq/07-runtime-recovery.md) |
| `localhost` connection refused inside component container / environment variables not injected | [Troubleshooting](../ref/troubleshooting.md) |
| Base image pull failure (415/400/416/closed), pull not resuming | [Troubleshooting](../ref/troubleshooting.md), [FAQ 06](../ref/deployment-faq/06-build-images.md) |
| Security scan failure, `trivy` missing, scan stuck in running | [Troubleshooting](../ref/troubleshooting.md), [Images and Environment Variables](../ref/deploy-env.md), [Chapter 6](./06-images-and-registries.md) |
| Builder offline/multi-architecture build failure/buildkit anomaly | buildkitd Runbook, [Multi-Architecture Image Build](../ref/multi-arch-build.md), [Chapter 6](./06-images-and-registries.md) |
| Image tag resolution hangs, registry on-demand sync | [Troubleshooting](../ref/troubleshooting.md) |
| UI overall slow, too many DEBUG logs | [Troubleshooting](../ref/troubleshooting.md), [Deployment FAQ 10](../ref/deployment-faq/10-appendix.md) |
| Login kicked out/frequent login prompts, Token/permission anomalies | [Troubleshooting](../ref/troubleshooting.md), [Deployment FAQ 08](../ref/deployment-faq/08-security-access.md) |
| serving-service health DOWN / gateway 503 | [Deployment FAQ 07](../ref/deployment-faq/07-runtime-recovery.md) |
| Pipeline stuck in QUEUED, lease lost, approval/budget/log search | [AI Pipeline Operations Runbook](../ref/pipeline-operations-runbook.md) |
| GPU lease, release unconfirmed, insufficient VRAM, alert emails | [Chapter 4](./04-gpu-governance.md), [Troubleshooting](../ref/troubleshooting.md), [Notifications and Audit](./07-notifications-and-audit.md) |
| Compute node disk growth, repeated base model downloads | [Troubleshooting](../ref/troubleshooting.md) |
| Network/image source/Maven/PyPI/HF pull issues | [Deployment FAQ 02](../ref/deployment-faq/02-network-registry.md) |
| Insufficient disk/resources, Windows WSL issues | [Deployment FAQ 03](../ref/deployment-faq/03-disk-resources.md) |
| `.env`/port/password/startup order issues | [Deployment FAQ 04](../ref/deployment-faq/04-config-startup.md) |
| Timezone/overseas deployment time offset | [Deployment Timezone Guide](../ref/deployment-timezone.md) |

### 6. Common inspection and guard scripts

- `bash deploy/scripts/check-container-oom.sh [--fail-on-oom]`: inspect OOMKilled, restart count, and restart policy.
- `bash deploy/scripts/check-container-restart.sh`: validate restart policy for long-running containers.
- `bash deploy/scripts/check-java-memory.sh`, `bash deploy/scripts/check-python-memory.sh`: verify container memory limits and runtime baselines.
- `bash deploy/scripts/check-gpu-workloads.sh`: check whether new GPU compose services are registered and integrated with leases.
- `bash deploy/scripts/check-resource-profile.sh`: check cgroup/slice/CPU/memory/disk prerequisites.

## Field Reference

| Entry/Field | Description | Default | Risk |
|---|---|---|---|
| Gateway health check | `http://localhost:18080/actuator/health` | — | Only reflects the gateway and exposed health components |
| Page health status | `/settings` "About" calls `/api/v1/system/public-config` | — | Only indicates the public config API is reachable |
| Container restart policy | Compose long-running container `restart: unless-stopped` | `unless-stopped` | Missing policy prevents auto-restart after OOM |
| Log level | `LOGGING_LEVEL_COM_MAAS`, framework-level DEBUG environment variables | `INFO` | DEBUG significantly increases logs and latency; disable promptly |
| `docker_data` | Local PostgreSQL/MinIO/Nacos/Redis data directory | `deploy/docker-compose/docker_data` | Deleting clears local data |
| Heap dumps | OOM heap dump directory for image-service, etc. | `docker_data/heapdumps/` | Contains memory data; handle storage and cleanup carefully |
| `MAAS_INTERNAL_TOKEN` | Internal inter-service API token | Compose environment configuration | Mismatch causes internal calls 403 |
| `MAAS_BOOTSTRAP_TOKEN` | Node onboarding/runtime handshake token | `dev-bootstrap-token` (must override in production) | Affects node registration and runtime authentication |

Permission notes: page-side component/node operations are controlled by administrator roles and permissions; host `docker compose`, log, and data directory operations require operations host permissions. Audit logs can only be queried by platform/tenant administrators; see [Notifications and Audit](./07-notifications-and-audit.md). After modifying `.env`, recreate the corresponding containers for configuration to take effect.

## Verification

- `curl -s http://localhost:18080/actuator/health` returns `UP`; target services in `docker compose ps` are `healthy/running`; `docker inspect` shows `oom=false` and restart policy `unless-stopped`.
- The `/settings` "About" page shows "Normal"; component status in `/components` refreshes correctly, and the diagnostics dialog can retrieve container state and logs.
- Logs no longer continuously show `ERROR`/OOM/health check failures; after adjusting log levels, confirm `LOGGING_LEVEL_COM_MAAS` has been restored to INFO or the container has been rebuilt.
- Dependency checks: PostgreSQL `\dn` shows business schemas, MinIO health returns 200, Redis `PING` returns `PONG`, Nacos page/probe returns 200.
- After starting the monitoring stack, Prometheus Targets are `UP`, Alertmanager configuration loads normally; inspection scripts report no anomalies.

## Risk and Rollback

- **Strictly forbidden to use `docker-compose.e2e.yml` in daily environments**: this overlay switches PostgreSQL/MinIO/Nacos/Redis to separate E2E named volumes, which may appear as total data loss; run it in a dedicated test environment with an independent project name. After misuse, restore mounts per the Incident Record and FAQ 07.
- **Use caution with `docker compose down -v` or deleting `docker_data/`**: this deletes local persistent data irreversibly; confirm the environment and complete backups first.
- **Single-service rebuild/gateway rebuild** causes brief unavailability; if anomalies persist after rebuild, check container names, health checks, Nacos registration, and gateway route targets, then roll back image tags as needed.
- **Component upgrade/rollback**: component details support rollback to previous version and editing configuration; confirm the node is online and configuration is correct before operating, and avoid rebuilding multiple services heavily depended on by the gateway at the same time.
- **Database migration failure**: do not manually rewrite executed migrations or directly replace the data directory; preserve logs and backups first, then match image/database versions.
- **Debug logs**: forgetting to disable DEBUG after troubleshooting amplifies log volume and slows requests; framework-level DEBUG is forbidden on the gateway to avoid outputting complete request headers.
- **Log/Issue redaction**: remove tokens, passwords, internal IPs, database connection strings, and MinIO keys before submitting issues or logs.

## Related Documents

- [Troubleshooting](../ref/troubleshooting.md)
- [Deployment FAQ](../ref/deployment-faq/README.md)
- [Deployment FAQ: Dependency Components](../ref/deployment-faq/05-dependencies.md)
- [Deployment FAQ: Runtime and Recovery](../ref/deployment-faq/07-runtime-recovery.md)
- [Deployment FAQ: Security and Access](../ref/deployment-faq/08-security-access.md)
- [Deployment FAQ: Appendix and Log Collection](../ref/deployment-faq/10-appendix.md)
- [Deployment Environment Variables Specification](../ref/deploy-env.md)
- [AI Pipeline Operations Runbook](../ref/pipeline-operations-runbook.md)
- Container Continuous Operation and OOM Resilience
- Java Microservice Runtime Governance
- [Deployment Timezone Guide](../ref/deployment-timezone.md)
- Monitoring and Alerting Guide
- [Chapter 3: Nodes and Runtime](./03-nodes-and-runtime.md)
- [Chapter 6: Images and Builders](./06-images-and-registries.md)
- [Chapter 7: Notifications and Audit](./07-notifications-and-audit.md)
