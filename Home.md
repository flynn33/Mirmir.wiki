# Mirmir

Mirmir is a native macOS video upscaler built for explicit, local processing.
Version **1.3.0 (build 3)** adds the deterministic ASH P06 CPU and Metal
engine beside the supported Apple-native routes while keeping backend choice,
media-preservation policy, and failure boundaries visible.

![Mirmir Dashboard](images/dashboard-dark.png)

## Product status

- The deterministic CPU and Metal routes use one canonical P06 fixed-point
  execution plan. An explicit route is never silently replaced by another.
- Native deterministic processing covers 8-bit NV12, 10-bit P010/HDR,
  field-aware deinterlacing, rational display geometry, arbitrary integral
  target dimensions, bounded temporal history, and ProRes 4444 alpha output.
- The whole-asset plan accounts for every enabled video, audio, subtitle,
  caption, chapter, timecode, timed-metadata, and auxiliary track.
- Jobs are bookmark-backed and durable. Segment and temporal checkpoints
  support pause/resume, while launch recovery contains corrupt or foreign work.
- Output is reopened and semantically verified before atomic publication.

## Qualification status

A signed universal Developer ID archive for source commit
[`36b749d20b173eb324385cdae552a9698d5d74b9`](https://github.com/flynn33/Mirmir/commit/36b749d20b173eb324385cdae552a9698d5d74b9)
has been prepared and audited as version 1.3.0 (build 3). It is **not** a public
release. Notarization and distribution are owner-deferred.

The final frozen-candidate M7 result is also still open. The archive has not
yet proved, as one complete eight-lane evidence set:

- at least 5% higher quality than the locked P05 baseline;
- at least 20% lower processing time on the locked benchmark matrix;
- the notarized-and-stapled application smoke lane; or
- the aggregate release decision.

Implementation tests and historical measurements do not substitute for those
candidate-bound gates.

## Start here

- [Getting Started](Getting-Started)
- [User Workflow and Interface](User-Workflow-and-Interface)
- [Backend Catalog and Selection](Backend-Catalog-and-Selection)
- [Media Format Support](Media-Format-Support)
- [Testing and Verification](Testing-and-Verification)
- [Troubleshooting](Troubleshooting)

The repository documents remain authoritative:
[README](https://github.com/flynn33/Mirmir/blob/b5a5261d4b1b30b383cb7733f6d1fe2ffa7e5315/README.md),
[Product Support](https://github.com/flynn33/Mirmir/blob/b5a5261d4b1b30b383cb7733f6d1fe2ffa7e5315/PRODUCT_SUPPORT.md),
[v4 Roadmap](https://github.com/flynn33/Mirmir/blob/b5a5261d4b1b30b383cb7733f6d1fe2ffa7e5315/DETERMINISTIC_ENGINE_V4_ROADMAP.md), and
[Changelog](https://github.com/flynn33/Mirmir/blob/b5a5261d4b1b30b383cb7733f6d1fe2ffa7e5315/CHANGELOG.md).
