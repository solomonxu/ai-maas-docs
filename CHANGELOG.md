# Changelog

OpenMaas follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and semantic versioning.

## [Unreleased]

## [0.2.0] - 2026-12-15

OpenMaas v0.2.0 public release documentation sync.

### Added

- Public source repository links and source-build Quickstart commands.
- Supported scope and known limitations for v0.2.0.

### Changed

- Documentation aligned with the public repository (`openmaas-org/openmaas`), CPU Quickstart, ModelScope default support, and component naming.

### Added

- Self-hosted platform for base models, datasets, training, artifacts, inference, evaluation, compression, image management, and resource governance.
- Training-to-inference pipeline with preflight snapshots, stage state machines, database leases, retries, cancellation, cost attribution, templates, and triggers.
- WebSocket runtime control plane for Python pullers, trainers, inference workers, compressors, scanners, and node agents.
- Tenant-aware platform services, audit, notifications, approvals, and budget-aware cost governance.
- Vue 3 web console with goal-first pipeline flows and operational resource views.

### Changed

- Public documentation now targets OpenMaas rather than the earlier AI MaaS name.
- Historical `PLAN.md` content is archived under `docs/archive/`.
- Internal engineering notes and UI review checklists are no longer part of the public documentation tree.

### Fixed

- Documentation links, deployment guidance, and public security/contribution pages have been aligned with the current project state.
