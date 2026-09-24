# Mirmir

Mirmir is a native macOS video upscaler built for explicit, local processing.
Version **1.4.0 (build 6)** includes the deterministic ASH P06 CPU and Metal
engine beside the supported Apple-native routes, real deterministic resource
budgets, live/completed comparison, and exportable privacy-filtered diagnostics.
It preserves the completed simulator-only M7 decision while keeping backend,
media-preservation, resource-clamp, and failure boundaries visible.

![Mirmir Dashboard](images/dashboard-dark.png)

_Historical dashboard capture. It does not show the 1.4.0 Settings,
Diagnostics, or comparison surfaces and is not current feature evidence._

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
- Processing shows bounded matched source/output production-frame samples;
  verified completion switches to synchronized dual playback.
- Settings offers four real resource levels for new deterministic jobs, with
  explicit host-safety clamps. Apple-native scheduling remains framework-owned.
- Diagnostics retains a bounded local journal and exports privacy-filtered JSON
  or Markdown, including typed failures and measured resource counters.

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
does not assert that version 1.4.0 has been publicly released. A previously
prepared signed archive remains historical release-tooling evidence only.

The 1.4.0 post-M7 corrective qualification is separate and remains **In
progress** until its full Debug scheme, complete backend matrix, original
attached-picture MP4/final-output recovery, comparison UI, diagnostic export,
resource benchmark, P06 identity replay, and non-distribution universal
Release-build evidence are checked in. Current receipt:
`PENDING_FINAL_EVIDENCE_RECEIPT`.

## Live roadmap tracker

[![Deterministic Engine v4 roadmap status](https://github.com/flynn33/Mirmir/blob/main/docs/v4/roadmap-status.svg?raw=true)](https://github.com/flynn33/Mirmir/blob/main/DETERMINISTIC_ENGINE_V4_ROADMAP.md)

The tracker is regenerated and checked on every source-repository push. It
shows the recorded passing-receipt count across the authoritative eight-gate
post-M7 map; select it to open the authoritative roadmap.

## Start here

- [Getting Started](Getting-Started)
- [User Workflow and Interface](User-Workflow-and-Interface)
- [Settings and Diagnostics](Settings-and-Diagnostics)
- [Backend Catalog and Selection](Backend-Catalog-and-Selection)
- [Media Format Support](Media-Format-Support)
- [Testing and Verification](Testing-and-Verification)
- [Troubleshooting](Troubleshooting)

The repository documents remain authoritative:
[README](https://github.com/flynn33/Mirmir/blob/main/README.md),
[Product Support](https://github.com/flynn33/Mirmir/blob/main/PRODUCT_SUPPORT.md),
[v4 Roadmap](https://github.com/flynn33/Mirmir/blob/main/DETERMINISTIC_ENGINE_V4_ROADMAP.md), and
[Changelog](https://github.com/flynn33/Mirmir/blob/main/CHANGELOG.md).
