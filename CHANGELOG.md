# Changelog

OpenMaas follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and semantic versioning.

## [Unreleased]

### Changed

- Switched the default object storage image to Silo (`pgsty/silo:RELEASE.2026-12-16T00-00-00Z`) across Quickstart, Compose, Helm, and deployment documentation.

## [0.2.1] - 2026-12-18

- Published default Quickstart CPU `linux/amd64` prebuilt images to `ghcr.io/openmaas-org/maas/*:0.2.1`.

OpenMaas v0.2.1 public release documentation sync.

### Added

- Bilingual User Guide and Admin Guide with Chinese and English screenshots.
- First-deployment prerequisites, Quickstart environment preflight, and LAN access guidance.
- Capability map, lifecycle, and deployment topology diagrams.
- Third-party component license notices.

### Changed

- Updated documentation for the OpenAI-compatible inference entry and access management UI.
- Public release version references updated to `v0.2.1`.
- Source and documentation footers use project contributor attribution.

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
