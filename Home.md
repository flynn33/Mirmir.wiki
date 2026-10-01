# Mirmir

Mirmir is a native macOS video upscaler built for explicit, local processing.
Version **1.4.2 (build 11)** includes the deterministic ASH P06 CPU and Metal
engine beside the supported Apple-native routes, multi-audio preservation,
stable timing diagnostics, authenticated durable recovery, and an independent
completed-video Compare player. Settings can move the durable cache to selected
storage and remove inactive jobs or owned cache artifacts without deleting
completed destination movies. The 1.4.2 patch repairs the confirmation actions
and queue readback that unlocks cache-location selection after cleanup. It
preserves the completed simulator-only M7
decision while keeping backend, media-preservation, and failure boundaries
visible.

![Mirmir Dashboard](images/dashboard-dark.png)

_Historical dashboard capture. It does not show the current Upscale and
Compare surfaces and is not current feature evidence._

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
- One persistent development diagnostic journal captures processing,
  checkpoint, timing, disk, audio-topology, and nested-error evidence and
  exports the same records as JSON or Markdown.
- Upscale shows a live sampled processing preview without presenting it as a
  completed before/after review.
- Compare accepts any two readable movies, or the last completed job, for
  synchronized dual playback with shared scrubbing and a draggable split.
- A failed durable job may resume only from its last authenticated compatible
  nonterminal checkpoint; uncommitted next-boundary work is discarded.
- The workflow cache has one explicit active root. Location changes require an
  empty queue, active jobs reject deletion, and unavailable custom roots can
  return to internal storage without silent migration.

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
does not assert that version 1.4.2 has been publicly released. A local
universal Apple Distribution TestFlight archive exists for 1.4.2 build 11 at
`/Users/jimdaley/Library/Developer/Xcode/Archives/2026-10-01/Mirmir-1.4.2-11-TestFlight.xcarchive`.
It has not been uploaded, installed, or shipped. The historical 1.4.1 build-10
archive remains separate. The
installed DockCase app remains version 1.3.4 build 8.

Version 1.4.1 reconstructs exact nominal frame starts and uses one shared
exact-or-admitted-adjacent source-clock policy for nonterminal and terminal
boundaries. Before the owner-authorized October 1 cache clear, the Ferris job
had 2,469 committed 60-frame segments,
`nextInputSampleIndex` 148,140, and a 36-frame remainder from its 148,176-frame
source. The installed 1.3.4 (8) app failed that remainder at timing site 054.
The approximately 91 GB job was not resumed; its cached checkpoint, segments,
and recovery lock were subsequently removed during the authorized live clear.
Source/fixture tests and a signed archive do not
assert a completed large-media output. Deterministic resource allocation and
automatic VideoToolbox geometry adaptation remain post-first-release targets.

## Live roadmap tracker

[![Deterministic Engine v4 roadmap status](https://github.com/flynn33/Mirmir/blob/main/docs/v4/roadmap-status.svg?raw=true)](https://github.com/flynn33/Mirmir/blob/main/DETERMINISTIC_ENGINE_V4_ROADMAP.md)

The tracker is regenerated and checked on every source-repository push. It
shows the recorded passing-receipt count across the authoritative eight-gate
post-M7 map; select it to open the authoritative roadmap.

## Start here

- [Getting Started](Getting-Started)
- [User Workflow and Interface](User-Workflow-and-Interface)
- [Settings and Diagnostics](Settings-and-Diagnostics)
- [Cache Management](Cache-Management)
- [Backend Catalog and Selection](Backend-Catalog-and-Selection)
- [Media Format Support](Media-Format-Support)
- [Testing and Verification](Testing-and-Verification)
- [Troubleshooting](Troubleshooting)

The repository documents remain authoritative:
[README](https://github.com/flynn33/Mirmir/blob/main/README.md),
[Product Support](https://github.com/flynn33/Mirmir/blob/main/PRODUCT_SUPPORT.md),
[v4 Roadmap](https://github.com/flynn33/Mirmir/blob/main/DETERMINISTIC_ENGINE_V4_ROADMAP.md), and
[Changelog](https://github.com/flynn33/Mirmir/blob/main/CHANGELOG.md).
