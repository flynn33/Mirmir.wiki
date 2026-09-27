# Mirmir

Mirmir is a native macOS video upscaler built for explicit, local processing.
Version **1.3.3 (build 7)** includes the deterministic ASH P06 CPU and Metal
engine beside the supported Apple-native routes and records the completed
simulator-only M7 decision while keeping backend choice, media-preservation
policy, and failure boundaries visible.

![Mirmir Dashboard](images/dashboard-dark.png)

## Product status

- The deterministic CPU and Metal routes use one canonical P06 fixed-point
  execution plan. An explicit route is never silently replaced by another.
- Native deterministic processing covers 8-bit NV12, 10-bit P010/HDR,
  field-aware deinterlacing, rational display geometry, arbitrary integral
  target dimensions, bounded temporal history, and ProRes 4444 alpha output.
- The whole-asset plan accounts for every enabled video, audio, subtitle,
  caption, chapter, timecode, timed-metadata, and auxiliary track.
- With audio preservation enabled, conventional and Deterministic v4 jobs keep
  every source audio track and validate its language, enabled/default state,
  and alternate-group topology.
- Jobs are bookmark-backed and durable. Segment and temporal checkpoints
  support pause/resume, while launch recovery contains corrupt or foreign work.
- Output is reopened and semantically verified before atomic publication.
- User-selected regular sources may have multiple hard links; queue-owned
  private snapshots retain their single-link invariant.
- Smooth Motion + Spatial Upscale is gated by the Mac's VideoToolbox 2×
  source-frame geometry limits, which are independent of display resolution.
- The resource-allocation control is deferred and is not included.

## Qualification status

M7 is complete under its headless XCTest frame-simulator qualification scope.
At source commit
[`ce780af87107d90142d860f328dca4a72fea3047`](https://github.com/flynn33/Mirmir/commit/ce780af87107d90142d860f328dca4a72fea3047),
the locked five-candidate comparison ranked `candidate_v4` first:

| Gate | Selected-candidate result |
| --- | ---: |
| Quality index | 122.792052 |
| Paired 95% bootstrap lower bound | 122.312761 |
| Total processing-time ratio | 0.025213 |
| Median processing-time ratio | 0.026859 |
| p95 processing-time ratio | 0.030117 |
| Total processing-time reduction | 97.478689% |

The quality results exceed the 105 minimum, and all three processing-time
ratios are below the 0.80 maximum. The
[sealed evidence set](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/m7-simulation-selection-2026-09-21)
contains the candidate captures, evaluator output, selection report, identity
bindings, and a manifest sealing 1,372 artifacts.

This result is intentionally limited to simulator candidate selection. M7 does
not require physical hardware, notarization, shipping, or distribution, and it
does not assert that version 1.3.3 has been publicly released. A previously
prepared signed archive remains historical release-tooling evidence only.

The 1.3.2 conformance checkpoint also closes the reported MP4 migration
failure: exact track timing, AAC wrapper semantics, decoded cadence,
video-range samples, destination-bound temporary files, and durable source
identity now have focused regression coverage. Its clean Debug run completed
493 tests with 490 passes, zero failures, and three expected capture skips.

The 1.3.3 rollback qualification retained the pre-resource-control tree and
added only hard-link source admission plus Smooth Motion source-geometry
preflight. Real-file deterministic CPU and Metal outputs retained 241 frames,
audio, and attached picture with identical decoded frames. Attached-picture
preservation remains specific to deterministic v4, and Automatic does not
select deterministic v4 for opaque H.264 input.

Build 7 also accepts legal 90 kHz NTSC timestamp quantization, and every
error-16 (`invalidSampleTiming`) throw carries a stable site identifier. The
original 1:43 Deterministic v4 beta asset has not been rerun, so that reported
large-file failure remains open. The local TestFlight handoff archive is at
`/Users/jimdaley/Desktop/Mirmir-Beta-1.3.3-7.xcarchive`; it is not in Git, and
upload remains an owner action.

## Live roadmap tracker

[![Deterministic Engine v4 roadmap status](https://github.com/flynn33/Mirmir/blob/main/docs/v4/roadmap-status.svg?raw=true)](https://github.com/flynn33/Mirmir/blob/main/DETERMINISTIC_ENGINE_V4_ROADMAP.md)

The tracker is regenerated and checked on every source-repository push. Select
it to open the authoritative roadmap.

## Start here

- [Getting Started](Getting-Started)
- [User Workflow and Interface](User-Workflow-and-Interface)
- [Backend Catalog and Selection](Backend-Catalog-and-Selection)
- [Media Format Support](Media-Format-Support)
- [Testing and Verification](Testing-and-Verification)
- [Troubleshooting](Troubleshooting)

The repository documents remain authoritative:
[README](https://github.com/flynn33/Mirmir/blob/main/README.md),
[Product Support](https://github.com/flynn33/Mirmir/blob/main/PRODUCT_SUPPORT.md),
[v4 Roadmap](https://github.com/flynn33/Mirmir/blob/main/DETERMINISTIC_ENGINE_V4_ROADMAP.md), and
[Changelog](https://github.com/flynn33/Mirmir/blob/main/CHANGELOG.md).
