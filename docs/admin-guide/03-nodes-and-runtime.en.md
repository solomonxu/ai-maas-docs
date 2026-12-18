# Nodes and Runtime

[English](./03-nodes-and-runtime.en.md) | [简体中文](./03-nodes-and-runtime.md)

> Audience: platform administrators/operations personnel responsible for node onboarding, component orchestration, and runtime operations
> Prerequisites: the management plane and `node-service` are deployed; target compute nodes can access the management plane and image registry (registry, default host port `15000`) and have Docker installed; deployment variables such as `MAAS_HOST_IP`, `MAAS_BOOTSTRAP_TOKEN`, and `MAAS_AGENT_IMAGE` are configured
> Risk level: High (node disable/remove, component start/stop/delete, agent upgrade, and container privileges)
> Verified version: verified against current repository code and documentation (2026-12-15)

## Overview

Node and runtime capabilities are composed of `node-agent`, `node-service` (`/api/v1/nodes/**`, `/api/v1/components/**`), and read-only runtime node APIs of business services:

- **Compute Node**: a host running `maas-node-agent`, registering via WebSocket `ws://<control-plane>/ws/node-agent`, reporting hostname, IP, CPU/memory/disk, OS, GPU, architecture, fixed components, and environment snapshots. States are `online` / `offline` / `disabled` / `decommissioning` / `decommissioned`.
- **Runtime Component**: a container instance issued by the control plane and started on the node by node-agent, divided into service components (Service) and job containers (Job); lifecycle states include `pending`, `deploying`, `running`, `stopping`, `stopped`, `failed`, `unknown`, `removed` (the state machine also has intermediate upgrading/uninstalling states). Component roles and image catalog come from `deploy/images/components.yaml`.
- **Runtime Node**: WS runtime connections maintained in the in-memory registry of each business service (such as `model-puller`, `model-trainer`, `model-inference-worker`, `model-ollama-worker`, `model-compressor`, `dataset-importer`, `model-scanner`, etc.), used to display online status, heartbeat, and capability backends (`backends`).

Boundary: the node agent mounts `/var/run/docker.sock`, which is equivalent to host root privileges, and can only be deployed on trusted compute nodes; orchestration and task scheduling of runtime nodes are handled by business services, and this page only provides aggregated read-only display. For complete commands for node onboarding and component image building, see Node Agent and Component Orchestration Deployment Guide and ARM64 Compute Node Onboarding.


![Compute nodes and runtime](../images/admin-guide/en/nodes-runtime.png)

*Figure 1: Compute nodes and runtime*

## Entry Points

- Frontend navigation: **Infrastructure → Compute Nodes** `/nodes`, with tabs "Node List", "Component List", "Runtime Nodes", and "One-Click Onboarding"; the list supports pagination (default 10), keyword/status filtering, show removed, auto refresh, and manual refresh.
- Node details: `/nodes/:nodeId`, with tabs "Overview", "Components", "Logs", and "Events"; supports previous/next node navigation.
- Cross-node component page: **Delivery and Runtime → Runtime Components** `/components`, grouped into "Service Components" and "Job Containers", supporting list/by-role views and batch operations; component details `/components/:componentId`.
- Backend APIs:
  - Nodes: `GET /api/v1/nodes`, `GET /api/v1/nodes/page`, `GET /api/v1/nodes/{nodeId}`, `GET /api/v1/nodes/{nodeId}/events`, `GET /api/v1/nodes/{nodeId}/engines`, `GET /api/v1/nodes/{nodeId}/fit`, `GET /api/v1/nodes/join-command`, `POST /api/v1/nodes/{nodeId}/update-agent`, `GET /api/v1/nodes/{nodeId}/check-update`, `PUT /api/v1/nodes/{nodeId}`, `PUT /api/v1/nodes/{nodeId}/status`, `POST /api/v1/nodes/{nodeId}/decommission`, `POST /api/v1/nodes/{nodeId}/purge`.
  - Components: `GET /api/v1/components/page`, `GET /api/v1/components/roles`, `GET /api/v1/components/image-catalog`, `GET /api/v1/components/presets`, `GET /api/v1/components/{id}`, `GET /api/v1/components/{id}/metrics`, `GET /api/v1/components/{id}/logs`, `GET /api/v1/components/{id}/diagnose`, `POST /api/v1/components/{id}/retry`, `PUT /api/v1/components/{id}/config`, `POST /api/v1/components/{id}/upgrade`, `POST /api/v1/components/{id}/rollback`, `POST /api/v1/components/batch`, `POST /api/v1/components/cleanup`, `POST /api/v1/components/prune`.
  - Runtime node aggregation: `/api/v1/runtime/nodes`, `/api/v1/serving-runtime/nodes`, `/api/v1/training-runtime/nodes`, `/api/v1/compress-runtime/nodes`, `/api/v1/dataset-runtime/nodes`.

## Steps

### 1. Control Plane and Node Onboarding Preparation

1. In the management plane `.env`, set the shared variables `MAAS_HOST_IP` (required), `MAAS_PUBLIC_PORT` (default `18080`), and optional `MAAS_PUBLIC_BASE_URL`; to include the built-in registry, enable `--profile registry` (default host port `15000`, protocol `MAAS_REGISTRY_SCHEME=http`, or `https` when TLS is used).
2. Confirm that `MAAS_BOOTSTRAP_TOKEN` has been changed from the default to a production random value, `MAAS_AGENT_IMAGE` points to the target node-agent image containing amd64/arm64, and `MAAS_JOIN_TTL_SECONDS` controls join code validity (default `600` seconds).
3. Install and start Docker on the target node, ensuring access to the control plane `MAAS_HOST_IP:18080` and registry `MAAS_HOST_IP:15000`; for HTTP registry, configure `insecure-registries` in Docker (the install script detects this and can write it automatically); in production, HTTPS is recommended with trust in the CA issued by the control plane.

### 2. One-Click Onboarding of a New Node

1. Go to "Compute Nodes → One-Click Onboarding"; the page calls `GET /api/v1/nodes/join-command` to generate Linux/Windows commands and shows the validity period. The page supports switching between Linux and Windows commands and copying the command.
2. Run the corresponding command on the target compute node. The command requests the control-plane-hosted `GET /api/v1/nodes/install-script/install-node-agent.sh?join=<join-code>` (or Windows `bootstrap-windows.ps1`); the control plane validates the 8-character short code and injects the control plane address, registry, script base URL, bootstrap token, `MAAS_AGENT_IMAGE`/version, along with the management plane `TZ`/`MAAS_TZ`.
3. The join code can be reused within the TTL; expired or invalid short codes return 400. CLI arguments > environment variables > server-injected defaults > interactive prompts.
4. When offline or when the node cannot pull images, use `MAAS_SRC_DIR` for local build or `MAAS_IMAGE_TAR` to import images according to deployment documentation; for Windows/Docker Desktop see the relevant deployment guide section.
5. ARM64 nodes can use the same "One-Click Onboarding" command; alternatively use `install-node-arm64.sh --control <host>:18080 --join <join-code> --yes` per the ARM64 Onboarding Runbook. For Jetson nodes, the script detects Tegra and reports unified-memory GPU information.

### 3. Check Node Health and Environment

1. In "Node List", view name/node ID, status, IP, OS, CPU model, vendor, component count, GPU count, and last heartbeat; supports filtering by online/offline/disabled/removed. When "Update available" appears next to a node name, hover over the hint to view current/target image, digest, and update reason.
2. In node details "Overview", verify:
   - Identity: node name, node ID, status, Agent version/image/version update time, registration time, last heartbeat;
   - Agent update panel: current and target image/version/digest; reason may be `version`, `digest`, `registry_unreachable`, `no_arch_image`, `none`;
   - System and resources: OS, CPU, kernel, architecture, Python, Docker, disk/memory usage progress bars, GPU vendor/ROCm/CUDA;
   - Network and onboarding: hostname, IP, control plane address, onboarding status, component count, GPU count;
   - "Available Engines": gives `recommended` / `compatible` / `experimental` engines and reasons based on hardware capabilities; "Model Fit" allows selecting an available base model to evaluate required memory/budget and alternative engines (requires manual confirmation, does not automatically convert formats);
   - "GPU List": per-card GPU memory, utilization, temperature, power, unified memory flag.
3. The node details "Components" tab shows components on that node and allows "Reclaim Invalid" (`POST /api/v1/nodes/{nodeId}/components/prune`); the "Logs" tab shows the latest 200 lines per component with keyword/level search; the "Events" tab shows lifecycle events such as `register`, `rename`, `enable`, `disable`, `offline`, `decommission`, `purge`, `agent_update`.
4. If environment fields are missing (Docker/IP/distribution, etc.), restart node-agent on the node or re-run the install script to re-register as prompted on the page.

### 4. Deploy Runtime Components

1. In the node list/node details click "Deploy Component", or on the "Runtime Components" page click "Deploy Component" (target can be selected across nodes).
2. Fill in/select: component type (from image catalog), instance name (auto-generated `<role>-<4-digit hex>`, not manually editable), image (local registry path read-only) and version, CPU/memory/GPU card count, container ports (`image-builder` exposes no ports); advanced configuration allows volume mounts, restart policy (`unless-stopped` / `always` / `on-failure` / `no`), log level, and environment variables.
3. Before submission, the page validates that resource reservations do not exceed node CPU/memory/GPU; the backend also validates component name conflicts and whether the image manifest includes the node architecture (`ensureArchSupported`), rejecting missing architectures and prompting to build multi-architecture images.
4. Submission is asynchronous deployment (`wait=false`): the record state is `pending` and a `deploy` instruction is issued; node-agent pulls the image, creates the container, and writes back status in the background; `buildkit` and `image-builder` are automatically paired, and only `buildkit` allows privileged containers.
5. The control plane automatically injects environment variables by role (such as `MAAS_NODE_ID`, `MAAS_TENANT_ID`, `MAAS_BOOTSTRAP_TOKEN`, `MAAS_INTERNAL_TOKEN`, `MAAS_ADMIN_URL`, `MAAS_HUB_URL`, `MAAS_MINIO_ENDPOINT`, `MAAS_HF_ENDPOINT`, `MAAS_MODELSCOPE_ENDPOINT`; image-builder injects `MAAS_IMAGE_URL`, `MAAS_REGISTRY_URL`, `MAAS_BUILDER_NODE_ID`), with explicit user configuration taking precedence.

### 5. Component Lifecycle and Failure Handling

1. "Runtime Components" supports switching between service components/job containers; the list shows instance name, role, node, image, resource reservations, status, and real-time CPU/memory overview (running components are fetched asynchronously in the background); supports filtering by node/role/status and list/by-role aggregated views.
2. Single actions for service components: start, stop, restart; more actions include retry (rebuild container from persisted specification), edit configuration (environment variables/CPU/memory/GPU/log level, effective after container rebuild), redeploy, upgrade image, roll back to previous version, delete (preset components are protected).
3. Batch operations: after checking items, perform batch start/stop/restart/uninstall, with a result dialog showing success/failure per item; the top "Clean Failed Components" first previews the online/offline distribution of failed components, then issues uninstall to online nodes and cleans records for offline nodes; "Reclaim Orphan Containers" notifies online nodes to reclaim exited invalid containers without directly deleting component records.
4. The component details page provides overview, real-time metrics (CPU/memory, retaining old values with a latency hint on failure), resources and ports, image and container, environment variables, volume mounts, event timeline, and logs; the top "Diagnose" pulls database metadata and actual node-side container status (container state/exit code/OOM/mounts/log tail), and "Console" provides a container terminal (constrained by environment variables such as `MAAS_CONTAINER_EXEC_ENABLED`).
5. The node "Logs" tab and component details logs support `tail`, keyword, and level filtering. When component operations fail, first check `errorMessage`, event timeline, diagnostic results, and node/gateway logs, then "Retry", "Restart", "Edit Configuration", or "Upgrade/Rollback" as needed.

### 6. Node Operations, Upgrade, and Removal

1. **Enable/Disable**: disabling a node closes its node-agent session and rejects subsequent registration and heartbeats; after enabling, it returns to `offline` and waits for the next heartbeat to come online. Disabled/being-removed nodes reject registration.
2. **Rename**: the node list action or details button can change the display name, written to node events.
3. **Agent Update**:
   - The node list shows "Update available" or details show current/target; you can click "Refresh Update Check" to clear the manifest cache and compare in real time (current script/code comparison cache TTL is about 15 seconds).
   - Before clicking "Update Agent", the backend checks whether the target `MAAS_AGENT_IMAGE` manifest includes the node architecture; if missing, it rejects and prompts `build-components.sh --role node-agent --platform linux/amd64,linux/arm64`; during update, the node briefly disconnects and polls version/digest changes within 90 seconds.
   - Old agents older than the self-update capability need to re-run one-click onboarding once on the node to upgrade; when `MAAS_NODE_AUTO_UPDATE_AGENT=true`, heartbeats detecting an update can issue updates automatically (disabled by default, cooldown `MAAS_NODE_UPDATE_COOLDOWN_SECONDS=300`).
4. **Decommission**: first set the status to `decommissioning`; online nodes are sent component `uninstall` to drain, components are set to `removed`, and finally it enters the `decommissioned` tombstone and blocks revival of the same ID. The list hides removed nodes by default; check "Show Removed" to view them.
5. **Purge**: only available for `decommissioned` nodes; deletes the node and its component records and cannot be recovered.
6. A node is judged offline after exceeding `NODE_OFFLINE_SECONDS` (default 60 seconds); offline exceeding `MAAS_NODE_GC_DAYS` (default 7 days) and without running components is only recorded, and is automatically removed only when `MAAS_NODE_AUTO_DECOMMISSION=true`.

### 7. Runtime Nodes and Registration

1. The "Runtime Nodes" tab aggregates read-only APIs of business services, showing `nodeId`, `runtimeType`, online status, supported methods (`backends`), and last heartbeat. This view does not modify nodes or components.
2. At runtime, connect to the corresponding hub path via WebSocket and send `AUTH`/`NODE_REGISTER` (carrying `nodeId`, `runtimeType`, `tenantId`, capability snapshot, and `runtimeCapabilities.backends`); for example, inference workers support `vllm`/`transformers`/`llama-cpp`/`dry-run`, and Ollama supports `ollama`/`dry-run`. After a node comes online/reconnects, pending tasks are re-issued by the hub.
3. The runtime node list is used to confirm whether tasks can be scheduled; if a task stays pending for a long time, check whether the corresponding component is `running`, whether the node is online, and whether the runtime node appears with the expected `backends`. For runtime contracts see Runtime Contract.

### 8. Common Failure Handling

- A node repeatedly goes offline and agent logs show `HTTP 429`: check gateway rate limiting and `/ws/**` exclusions; for emergencies, run `deploy/scripts/clear-ratelimit.sh`.
- Accessing `localhost` inside a component container is rejected: confirm that component details environment variables have injected reachable addresses such as `MAAS_HUB_URL`, `MAAS_MINIO_ENDPOINT`, `MAAS_IMAGE_URL`.
- Node image pull fails: check registry address, `insecure-registries`/CA trust, `MAAS_REGISTRY_SCHEME`, and node network/bridge; you can run `deploy/scripts/diagnose-registry.sh <registry> <control>`, `deploy/scripts/diagnose-node-network.sh`, `sudo bash deploy/scripts/fix-docker-network.sh`.
- Pulling an amd64 image on ARM64/Jetson results in `exec format error`: build and push a multi-architecture image containing `linux/arm64` for the component; see [Multi-Architecture Image Building](../ref/multi-arch-build.md).
- For more common issues see [Troubleshooting](../ref/troubleshooting.md).

## Fields and Permissions

| Field/State | Description | Default/Values | Risk |
|---|---|---|---|
| Node status | Onboarding and availability | `online/offline/disabled/decommissioning/decommissioned` | Disable/remove blocks registration; purge is unrecoverable |
| Node `hostname` / `nodeId` | Display name and business identifier | Registered by node-agent or overridden by `MAAS_NODE_ID` | `nodeId` is derived from machine-id+GPU UUID; renaming does not affect ID |
| Node `env.arch` | CPU architecture, used for image/update validation | Reported value (normalized `amd64`/`arm64`) | Architecture mismatch rejects deployment/update |
| Node `agentVersion` / `agentDigest` | Agent version and image digest | Reported value | Inconsistent with `MAAS_AGENT_IMAGE` shows update available |
| Component status | Component container lifecycle | `pending/deploying/running/stopping/stopped/failed/unknown/removed` | Components may show `unknown`/`stopped` when the node is offline |
| Component `role` / `name` / `image` / `tag` | Role, instance name, image reference | From catalog/presets, instance name auto-generated | Same-name conflict rejected; unknown roles are still managed with a hint |
| Component `resources` | CPU/memory(MiB)/GPU reservation | According to role presets and page input | Exceeding node resources is rejected; reservation is not real-time usage |
| Component `restartPolicy` | Container restart policy | `unless-stopped`, etc. | Job containers are usually `no`, archives retained for `MAAS_NODE_JOB_RETENTION_HOURS=168` |
| `privileged` | Privileged container flag | Only `buildkit` allows | High risk, equivalent to amplifying host privileges |
| `MAAS_AGENT_IMAGE` | Single source of truth for the desired node-agent image | Deployment configuration | Missing architecture is rejected by `update-agent`; must include amd64/arm64 |
| `MAAS_BOOTSTRAP_TOKEN` / `MAAS_JOIN_TTL_SECONDS` | Node bootstrap token and join code TTL | Development default must be overridden / `600` seconds | Token leakage can be used for onboarding; join code is short-lived |
| `MAAS_NODE_AUTO_UPDATE_AGENT` / `MAAS_NODE_AUTO_DECOMMISSION` | Auto-update agent / auto-remove offline nodes | `false` / `false` | Automatic operations may cause restarts or node removal impact |
| `GATEWAY_RATELIMIT_EXCLUDE_PATHS` | Gateway rate limit exclusion prefixes | `/ws/,/actuator,/internal` | If changed, ensure `/ws/` is not rate-limited |

Permission notes: node and component APIs uniformly require `@RequirePermission(module = "node", action = "...")`: read is `read`, join command/deploy/engine deploy is `create`, start/stop/update/config/upgrade/cleanup, etc. are `update`, and purge is `delete`. The master switch for permission interception is disabled by default; when enabled, ensure roles have the corresponding `node` permissions (the permission catalog includes the `node` module). Container terminal and file transfer are also constrained by deployment variables such as `MAAS_CONTAINER_EXEC_ENABLED` and `MAAS_CONTAINER_FILE_ENABLED`.

## Verification

- After a node runs one-click onboarding, it appears in the "Compute Nodes" list with status `online`, and environment fields such as architecture/CPU/memory/disk/GPU match the details "Overview"; the last heartbeat keeps updating within the `NODE_OFFLINE_SECONDS` (default 60 seconds) cycle.
- After component deployment is submitted, the status goes `pending` → `deploying` → `running`; the details page shows container ID, image digest, ports, resources, and real-time metrics; the component count in the node list changes synchronously.
- The node/component statuses returned by `GET /api/v1/nodes` and `GET /api/v1/components/page` match the page; node `events` show `register`, deployment, and start/stop records.
- The "Runtime Nodes" tab shows the corresponding `runtimeType`, is online, and `backends` includes the expected engine; tasks can enter scheduling after creation.
- Node update detection shows the target version/digest; after `POST /api/v1/nodes/{nodeId}/update-agent`, the node briefly goes offline and recovers, the event `agent_update` appears; when the target image lacks the architecture, a clear rejection message is returned.
- Component logs/diagnostics can read container state, exit code, OOM flag, and log tail; the "Clean Failed Components" preview count matches actual cleanup; after removing a node it is hidden from the default list and visible when "Show Removed" is checked.
- Auxiliary validation commands:
  ```bash
  bash deploy/scripts/check-agent-version.sh
  bash deploy/scripts/check-agent-platforms.sh
  docker buildx imagetools inspect <registry>:15000/maas/node-agent:<tag>
  ```

## Risk and Rollback

- **Disabling/removing a node** affects all components and tasks on it; removing an online node issues component uninstall, and deletion/purge is unrecoverable. Before operating, confirm that business has been migrated or can be rebuilt, and retain node ID/event records.
- **node-agent privileges** (binding docker.sock, controlled privileged buildkit) are high risk; deploy only on trusted nodes; do not casually expand privileged to non-buildkit roles.
- **Agent updates** briefly disconnect; when crossing old versions, re-run one-click onboarding first; if the update fails, troubleshoot image architecture, registry trust, and node network, and if necessary re-run the onboarding command on the node to overwrite and repair.
- **Component deletion/uninstall** may delete dependencies of running tasks; preset components cannot be directly deleted while running—stop them first, then clean up; deletion records are logical deletes and may be affected by the EnsureJob rebuild policy, so confirm.
- **Component upgrade/rollback** replaces the container image; if the new version is abnormal, use "Roll back to previous version" to return to `prevImage/prevTag`; without a previous version, redeploy or upgrade to a known version.
- **Node registry trust and Docker network** issues are common after sleep/hibernation or reinstallation; run diagnostic/fix scripts as prompted on the page; in production, HTTPS + credentials are recommended and hibernation should be disabled.
- **Runtime node anomalies** block task dispatch; prioritize restoring component and node connections, and restart the component (which rebuilds the container) or redeploy if necessary.

## Related Documents

- Node Agent and Component Orchestration Deployment Guide
- ARM64 Compute Node Onboarding Runbook
- [Multi-Architecture Image Building](../ref/multi-arch-build.md)
- buildkitd Runbook
- [Deployment Environment Variables Specification](../ref/deploy-env.md)
- Runtime Contract
- [Troubleshooting](../ref/troubleshooting.md)
- [Images and Builders](./06-images-and-registries.md)
- [GPU Governance](./04-gpu-governance.md)
