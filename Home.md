# Mirmir

Mirmir is a native macOS video upscaler for Macs with **Apple silicon**.
The current candidate is **1.7.2 (21)**. Debug and Release target **arm64 only**;
Intel and Rosetta are outside the supported product scope by the owner's
November 6, 2026 instruction. Earlier universal results remain historical.

The complete current Debug non-UI target finished with **1,199 passed, three failed, 22 skipped and zero recorded runtime warnings**. Four original opt-ins and the physical CPU 8K allocation case pass separately; the original full-run failures/skips remain. The exact default Release also passes a 13-value native ownership control and one untimed backend call, with all copies freed and its app payload unchanged. Strict Release performance and shipment acceptance remain unfinished. [Completed target and opt-ins](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-build21-full-target-optins-98/REPORT.md) · [Release native capture](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-release-native-capture-94/REPORT.md).

Default Debug build-for-testing, Release build and Release Archive pass with
zero compiler warnings/errors. All three arm64 application signatures verify
strictly; the Archive has no debugger entitlement. The authenticated binding
preserves all twelve deterministic engine payloads byte for byte. Current
archive/support checks pass. Current release consumers now use explicit arm64
policy, with historical contracts retained; remaining processing, scale,
platform and incident work stays open.

Fresh GitHub source `37971d08c` verifies all 14,639 files/modes and builds default Apple silicon Release **1.7.2 (21)** in 104.49 seconds with zero compiler warnings/errors. Dependencies are contained and development observers are excluded. Shipment acceptance remains unfinished. [Evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/fresh-download-apple-silicon-80/REPORT.md).

Build 21 completes the selected macOS15.4 CPU/Metal JPEG, interlaced ProRes and
software-ASF matrix: six normal exports,576 output frames, complete native and
independent media/preservation reads, and native copied-document authentication.
All124 raw captured store files remain unchanged. Current release tooling also
passes204 current and120 historical tests across the recorded cohorts. These
results do not close the full application suite, required opt-ins, current UHD,
strict shipping-performance or customer-incident requirements. [Minimum-OS evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/minimum-arm64-build21-82/REPORT.md) · [Tool evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/arm64-release-consumers-81/REPORT.md).

Removed one redundant extracted test store after verifying all 14,264 files against its retained archive manifest: **81.4 GB logical bytes**. DockCase reports about **273.5 GiB free** afterward. The authenticated archive, original jobs, failures and replay results remain; application inputs and version/build are unchanged. [Cleanup evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/verified-duplicate-cleanup-84/REPORT.md).

The current default Release has started the full **129,600-frame UHD job** through normal source selection and Start. Its latest frozen raw checkpoint records **25,260 video frames / 421 segments**; native and independent final-movie checks and closed-store authentication remain pending. The phased storage workflow preserves the original job and avoids three full copies. [Running job](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-uhd-build21-running-85/REPORT.md) · [Latest raw checkpoint](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-build21-full-target-optins-98/current-uhd-progress.json).

Compacted nine detached historical test images from 4.83 GB into a byte-verified 21.36 MB archive and removed 35.77 GB logical disposable VM download-cache files. DockCase reports about 251 GiB free afterward; APFS sharing and concurrent jobs prevent equating logical removals with physical reclamation. Original failure bytes, source, saved jobs, current builds and running qualifications remain intact. [Cleanup evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/detached-image-and-cache-cleanup-89/REPORT.md).

Current build 21 physical checks now include four 8K/parity/reset/checkpoint passes and three native AVI/Apple methods with retained capability attachments. All three Apple configurations report Available, so the original processing branches check eleven Apple output frames; native AVI checks 72 frames. These are Debug component results. The full guest target retains separate native AVI/Apple failures, and current UHD, remaining opt-ins, strict default Release performance and customer-incident acceptance stay open. [Engine checks](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/physical-current-build21-engine-88/REPORT.md) · [Actual Apple branches](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-build21-apple-capabilities-91/REPORT.md).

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
