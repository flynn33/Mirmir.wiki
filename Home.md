# Mirmir

Latest candidate **1.7.2 (20)** binds compiled source `fdf6e01d` and runtime `37d8db73`. Reuse authenticated runtime metadata while checking trust, filesystem inventory, size bounds and artifact hashes on every load; all 12 engine payloads remain unchanged. Normal Debug/universal Release builds and the default Xcode Archive pass with **zero warnings/errors**. Affected development Xcode tests: **180 passed, zero failed, 11 opt-ins skipped**, zero runtime warnings. The optimized diagnostic reduces aggregate export time from 516.406 to 462.785 ms with exact preceding-current pixels, but its P05 ratio **0.8184** (95% upper **0.8378**) still fails the unchanged **≤0.80** requirement. Strict performance and shipment qualification remain open. [Repair, profiles and evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/runtime-metadata-cache-fdf-51/REPORT.md).

A fresh GitHub download of `0392042d` verifies all **14,586 files/modes** and builds default universal Release **1.7.2 (20)** with **zero warnings/errors**. All compiled inputs and five FFmpeg libraries are repository/build/SDK-contained; development flags/test payloads are excluded. Strict performance and shipment acceptance remain open. [Exact build and cleanup evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/fresh-download-metadata-fdf-52/REPORT.md).

## Earlier recorded qualification

The preceding `a7eb1a55` default Release passes complete native and independent readback of the 213,617-frame 4× movie after an orderly pause, quit and fresh-process resume. Both audio tracks, presentation timing, retained packets, chapters and structural dates pass; native closed-store authentication verifies all 3,561 segments and publication receipts. Other required shipment acceptance remains open. [Full-length evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/full-current-release-completion-a7-48/REPORT.md).

**1.7.2 (20)** passes the fresh-download universal Release build and default Xcode Archive action with **zero warnings/errors** and all 89 audited development markers excluded. The complete updated non-UI target finishes with **1,195 passed, 3 failed, 21 skipped and zero runtime warnings**, with both checkers loaded. The current full-length Release movie and orderly fresh-process recovery now pass; other required acceptance remains open. [Completed-target evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/updated-full-target-a7-08/REPORT.md).

The complete test-readback repair removes the eight previously recorded runtime warnings. All three native-media/Apple-processing failures, 21 skips and separate physical fixture failures remain explicit. Build, archive, runtime, performance and shipment evidence retain their own boundaries.

The current default Release restart comparison also passes: temporal state is byte-identical after frames 360 and 600; native and independent readers match pixels/timing at all 120 checked frame positions around the real fresh-process resume. This earlier bounded comparison is separate from the completed full-movie verification above and does not establish shipment acceptance. [Evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-restart-equivalence-a7-09/REPORT.md).

A fresh GitHub `2147e71fc` copy verifies all 13,538 files/modes and builds default universal Release **1.7.2 (20)** with zero warnings/errors, contained dependencies and all 89 development markers excluded. The local candidate project is `/Volumes/DockCase/Codex/worktrees/mirmir-export-readiness/Mirmir.xcodeproj`; the older dirty primary checkout remains preserved. [Exact build and scope](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-download-build-a7-11/REPORT.md).

The three unchanged native AVI, Apple interpolation and supported-geometry super-resolution tests now also pass against current `a7eb1a55` on the physical M4 Pro: 3 passed, zero failures/exceptions/skips, all available processing branches exercised. The original current-source one-frame CPU 8K allocation gate also passes with all eleven assertions and DEBUG diagnostics. [8K evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/physical-8k-current-a7-16/REPORT.md). The complete guest target retains its 3 failures/21 skips; this component result is separate from integrated/default Release and shipment acceptance. [Current physical evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/physical-native-current-a7-12/REPORT.md).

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
