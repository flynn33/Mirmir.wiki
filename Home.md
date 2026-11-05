# Mirmir

Current candidate **1.7.2 (20)**, source `a7eb1a55`, preserves source-declared terminal holds when processed video has a nonzero media origin. The failed complete-source finalization reproduces in eight frames; all three original CPU/Metal/vImage cases, 61 affected checks and 53 engine/export checks now pass. Universal Release builds with zero warnings/errors and excludes 89 development markers from both architectures. Full-source finalization/recovery, integrated-suite and remaining model/performance/hardware acceptance remain open. [Current research and evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/nonzero-terminal-hold-01/REPORT.md).

The full Debug test target compiles for both architectures with zero warnings/errors; integrated execution remains open. A fresh GitHub download of `5bd7e5dc5` verifies 12,992 blobs/modes and builds default development-signed universal Release 1.7.2 (20) without warnings/errors; dependency containment and 89-marker exclusion pass. Earlier published results retain their original source identities; the prior source67 fresh build is separate. Notarization, App Store Connect and release remain operator actions.

## Start here

- [Getting Started](Getting-Started)
- [User Workflow and Interface](User-Workflow-and-Interface)
- [Settings and Diagnostics](Settings-and-Diagnostics)
- [Cache Management](Cache-Management)
- [Deterministic Finalization Repair](Deterministic-Finalization-Repair)
- [Deterministic Spatial Parallelism](Deterministic-Spatial-Parallelism)
- [Deterministic Motion Parallelism](Deterministic-Motion-Parallelism)
- [Backend Catalog and Selection](Backend-Catalog-and-Selection)
- [Media Format Support](Media-Format-Support)
- [Testing and Verification](Testing-and-Verification)
- [Troubleshooting](Troubleshooting)

The repository documents remain authoritative:
[README](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/README.md),
[Product Support](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/PRODUCT_SUPPORT.md),
[v4 Roadmap](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/DETERMINISTIC_ENGINE_V4_ROADMAP.md), and
[Changelog](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/CHANGELOG.md).

[GitHub checkpoint and backup scope](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/GITHUB_CHECKPOINT.md) · [Latest startup investigation](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-incident-startup-07/REPORT.md)

[Current full-source admission and progress](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-full-source-admission-07/REPORT.md)
