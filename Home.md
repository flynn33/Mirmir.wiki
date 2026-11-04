# Mirmir

Mirmir is a native macOS video upscaler built for explicit, local processing.
The current local stabilization candidate is **1.7.2 (build 20)**. It retains
the deterministic engine and integrates native/AVI and repository-contained
FFmpeg 8.1.3 decoding through the shared decoded-delivery contract.

**Release acceptance remains unfinished.** The current source `cacd02cf…` builds in default Debug and universal Release with zero compiler warnings or errors. Twelve focused cancellation checks pass. The default Release excludes all 86 development markers checked in both architecture slices. On the preceding managed-workspace source, both retained 4:2:2 and 4:4:4 JPEG fixtures completed CPU and Metal export and recovery in a signed development build. Independent readers verified all eight output movies. [Current testing results](Testing-and-Verification).

The November 3 optimized hosted suite passed **1,133 tests, zero failures, 19 opt-in skips**, including both actual Apple
quality-processing gates. Default Debug and universal Release compile for arm64
and x86_64 with **zero warnings and errors**. All 81 development markers are
absent from both Release architectures, with separate positive controls; normal
product diagnostics remain available. These checks establish their own build and
test boundaries rather than a shippable release.

The preceding heartbeat repair reports a real lease-heartbeat failure as a failure instead of
user cancellation, preserves private source authority, and retains explicit user
cancellation and unrelated engine errors. The partial feature-length UHD attempt
stopped at 1,200 frames after a debugger stop consistent with lease expiry; it
produced no qualified full UHD movie. A replacement attempt is pending. Physical
Intel runtime qualification, exact historical customer error-11 attribution,
final source/wiki synchronization and a fresh GitHub download build remain open.
Jim handles notarization and App Store Connect.

See [Testing and Verification](Testing-and-Verification), the repository's
[current stabilization status](https://github.com/flynn33/Mirmir/blob/main/docs/stabilization/STATUS.md),
and [requirements ledger](https://github.com/flynn33/Mirmir/blob/main/docs/stabilization/requirements.json).
Current candidate publication is pending. The [October 26 report](Bounded-Conventional-QA-2026-10-26)
and the dated evidence below retain their historical source and executable identities.

**Window > Show Main Window** (**Command-0**) remains available to reopen or
focus the workspace. Historical verification is in [Window Lifecycle](Window-Lifecycle).

The patch retains the 1.7.0 deterministic finish-stage assembly and
whole-asset migration repairs and bounded parallel spatial conditioning on both
deterministic routes. Disjoint row stripes and immutable boundary rows
retain the serial integer stencil, rounding, pixels, and controls. At 3840×1632,
five alternating pairs after warmup measured 91.325 ms serial and 10.248 ms
with 14 workers, an **8.91× spatial-stage speedup**. These stage measurements
do not establish whole-movie throughput. See
[Deterministic Spatial Parallelism](Deterministic-Spatial-Parallelism).

The earlier spatial update for **1.7.0 (17)** was published on `main` at
[9c1dcc8](https://github.com/flynn33/Mirmir/commit/9c1dcc848716471e12dc01b53a8a096bbba25f44),
with a verified Jim Daley signature. Published source history is on
[main](https://github.com/flynn33/Mirmir/tree/main); the stabilization candidate
and wiki updates still await final publication.

It retains the 1.6.0 independent deterministic motion searches in
bounded parallel batches, combines their results in fixed row-major order, and
keeps frame history sequential. Scoped user-initiated activities protect active
planning, processing, finalization, resume, and publication recovery from App
Nap while permitting display sleep. It retains the 1.5.0 diagnostic efficiency
changes and recognizes rounded short-track NTSC metadata without weakening
decoded timing validation. It also preserves PCM sample clocks and planned
audio edits during final migration. Full-source SHA-256 authentication still runs at
every segment boundary. See
[Deterministic Motion Parallelism](Deterministic-Motion-Parallelism). It carries the
deterministic ASH P06 CPU and Metal engine beside the supported Apple-native
routes, multi-audio preservation,
stable timing diagnostics, authenticated durable recovery, and an independent
completed-video Compare player. Settings can move the durable cache to selected
storage and remove inactive jobs or owned cache artifacts without deleting
completed destination movies. It includes the 1.4.2 confirmation and queue
readback repairs, makes exact source-clock conversion independent of a distinct
container boundary, and checks terminal decoded progress against an encoded
source-sample inventory. It preserves the completed simulator-only M7
decision while keeping backend, media-preservation, and failure boundaries
visible.

![Mirmir Dashboard](images/dashboard-dark.png)

_Historical dashboard capture. It does not show the current Upscale and
Compare surfaces and is not current feature evidence._

## October 7 finish-stage repair

The complete saved deterministic Metal job now passes normal production
finalization: **148,176 video frames, two audio tracks, and 14 chapters** at
3840×1632. Independent verification passed for all encoded video and audio
packets, exact stored timing and edits, chapter data, both audio names, and
complete decoded audio PCM. Native beginning/middle/end seek decoding and a
QuickTime seek passed.

The signed universal **1.7.0 (17)** repair was installed and launched on October 7;
native readback confirms its version, build, and idle Metal route. Native Debug
verification passed **658 tests, zero failures, 12 explicit opt-in skips**.
Fresh native Release passed **653 tests, zero failures, 13 opt-in skips**,
with no runtime warnings. The complete migration suite passed **102/102**,
with no skips. Source, checkpoint,
cache and app backups are preserved. The historical queue entry remains
contained. Recovery reused completed GPU segments; a fresh full GPU render,
matched whole-movie throughput, continuous playback, and audible speaker
playback were not repeated. See
[Deterministic Finalization Repair](Deterministic-Finalization-Repair).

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
- Product diagnostics retain detailed failures,
  session and job identity, sparse progress and process samples, recovery, and
  final publication. Progress separates source authentication, segment
  processing, and checkpoint time. **JSON…** and **Markdown…** export the same
  journal; **App Logs…** exports current-process unified logs. See
  [Settings and Diagnostics](Settings-and-Diagnostics) for collection scope.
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
[sealed evidence set](https://github.com/flynn33/Mirmir/tree/ced723ef7f2304083356d41e14b3cd58d89f55d9/docs/v4/evidence/m7-simulation-selection-2026-09-21)
contains the candidate captures, evaluator output, selection report, identity
bindings, and a manifest sealing 1,372 artifacts.

This result is intentionally limited to simulator candidate selection. M7 does
not require physical hardware, notarization, shipping, or distribution, and it
does not assert that version 1.7.0 has been distributed as a binary. A historical
universal Apple Distribution TestFlight archive exists for 1.4.2 build 11 at
the retained local `Mirmir-1.4.2-11-TestFlight.xcarchive`.
It has not been uploaded, installed, or shipped. The historical 1.4.1 build-10
archive remains separate. The installed `/Applications/Mirmir.app` was checked
on October 4 as **1.4.5 (14)**. On October 6, the installed app was verified as
**1.5.0 (15)**. An earlier October 7 check found **1.6.0 (16)** still installed
and its full-length job active. After the verified finish-stage repair, the
signed **1.7.0 (17)** app replaced that installation and launched successfully.
The original app and complete cache remain backed up; the historical job
record remains contained. Host installation is separate from public binary
distribution.

Version 1.4.3 makes that shared source-clock policy exact-first: every exactly
representable rational is returned exactly, while only an incommensurate value
may use an independently admitted adjacent floor or ceiling tick. A checked-in
241-frame source regression covers the site-057 case where exact nominal end
`123392/12288` differs from container end `123396/12288`. The durable
coordinator independently checks encoded primary-video sample count against the
terminal decoded ordinal, so the clock rule cannot conceal a missing sample.

Retained spatial-candidate evidence was recorded on October 7 before version
alignment. Native Debug passed **635 tests, zero failures, six opt-in skips**.
Release passed **630 tests, one failure, five opt-in skips**. All 156 pre-encoder
frames match in the retained strict H.264 comparison; decoded ordinals 125–148
and 154 differ. Four traced repeats match, and the cause was unknown at that checkpoint.
The passing fresh Release run below does not identify or repair this earlier
incident. Forced parallel/reference
spatial tests retain full pixel/control equality, including all 256 ASH states
and native movie dimensions. The unsealed development quality replay matched
all 840 baseline artifacts, but its 64×48 planes use the serial path. The
runtime source-identity gate and stale frozen capture-observer locks remain
open; assets, trust constants, assertions, and historical seals were not
changed to force qualification. See [Testing and Verification](Testing-and-Verification)
and [Known Issues](https://github.com/flynn33/Mirmir/blob/main/KNOWN_ISSUES.md).

Earlier spatial-publication **1.7.0 (17)** native test builds and the universal
production Release
build passed with zero compiler warnings or errors. The production app has
both arm64 and x86_64 slices, the original bundle identifier, and a verified
strict signature. The actual Xcode Any Mac build succeeded at 2:04 PM on
October 7 with an empty unfiltered Issue Navigator. Build success does not
close the retained parity or runtime source-binding issues.

The earlier spatial-publication default Debug suite passed **635 tests, zero failures,
six skips** out of 641. Fresh default Release passed **630 tests, zero failures,
six skips** out of 636. Both report no runtime warnings. The explicitly
enabled one-frame 4096×2160 → 8192×4320 CPU allocation gate passed **1/1**, with
no failures, skips, or reported runtime warnings. It is separate from 8K Metal
and full-movie qualification. The retained failed Release run remains
unexplained despite the passing fresh suites.

Actual pre-change/current optimized binaries independently confirmed the stage
gain across ten alternating pairs after five warmups: **99.776 → 12.518 ms
(7.971×)** at 3840×1632 and **21.922 → 3.175 ms (6.905×)** at 1920×816. Pixels,
controls, and output digests match. Ferris remained active with no build/test
overlap. This and the original five-pair 8.91× observation are fixture results,
not guaranteed movie multipliers. See
[independent validation](https://github.com/flynn33/Mirmir/blob/main/docs/v4/evidence/spatial-parallelism-2026-10-07/INDEPENDENT_VALIDATION.md).

Historical **1.6.0 (16)** native suites passed: Debug 628 passed and Release 623
passed, each with zero failures and five opt-in skips. The universal
`arm64 x86_64` Release app build passed with zero compiler errors and warnings.
A corrected native deterministic Metal workflow
completed a synthetic 66-frame 1080p-to-4K MOV in two segments; independent
output verification passed 35/35 checks. Optimized
motion-analysis medians improved by 6.46× and 6.48× with identical fields;
these are separate measurements with different scopes. Source was published on `main` at [817f1f2](https://github.com/flynn33/Mirmir/commit/817f1f2f56f5b59a5d36818505c368e12069bf48). See
[Testing and Verification](Testing-and-Verification) for the dated results and current limits.

Historical source **1.5.0 (15)** passed a clean full Debug run: **594 passed, zero
failed, and four existing opt-in skips** out of 598 tests. A clean universal
`arm64 x86_64` Release build passed. Both build logs contain zero warnings and
errors; the correct GitHub project also showed **Build Succeeded** and **No
Issues** in Xcode. The signed source is published at
[`cc0f9b2e47e212d9a98c7b28dad906ed2ec0e0ea`](https://github.com/flynn33/Mirmir/commit/cc0f9b2e47e212d9a98c7b28dad906ed2ec0e0ea).

The historical hot-path replay and pre-existing P06 source-provenance gate
remain unresolved. No evidence was resealed, and these checks do not establish
full-movie throughput or close DV4-002. See
[Testing and Verification](Testing-and-Verification).

The historical 1.4.5 (14) source was published at
[`3a1b3481a19106d895306c2f20b0833d27fabc9e`](https://github.com/flynn33/Mirmir/commit/3a1b3481a19106d895306c2f20b0833d27fabc9e).

The historical 1.4.3 (12) source was published at
[`379cfc2cab749f97ecbde725c409787e7e4fc4af`](https://github.com/flynn33/Mirmir/commit/379cfc2cab749f97ecbde725c409787e7e4fc4af).
Its recorded source qualification includes 586 of 590 Debug tests passing with
zero failures and four explicit opt-in skips, 388 of 388 Python contracts,
universal Release analysis, and a 66-of-66 short-source production
postvalidation with 241 video frames and 470 audio packets preserved. No
version 1.4.3 application archive was created; application building, signing,
and distribution remain owner actions.

Before the owner-authorized October 1 cache clear, the historical Ferris job
had 2,469 committed 60-frame segments,
`nextInputSampleIndex` 148,140, and a 36-frame remainder from its 148,176-frame
source. The then-installed 1.3.4 (8) app failed that remainder at timing site 054.
The approximately 91 GB job was not resumed; its cached checkpoint, segments,
and recovery lock were subsequently removed during the authorized live clear.
That older job is distinct from the complete saved-cache recovery verified
on October 7. Historical source/fixture tests and signed archives do not
assert that older job completed. Deterministic resource allocation and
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
- [Deterministic Finalization Repair](Deterministic-Finalization-Repair)
- [Deterministic Spatial Parallelism](Deterministic-Spatial-Parallelism)
- [Deterministic Motion Parallelism](Deterministic-Motion-Parallelism)
- [Backend Catalog and Selection](Backend-Catalog-and-Selection)
- [Media Format Support](Media-Format-Support)
- [Testing and Verification](Testing-and-Verification)
- [Troubleshooting](Troubleshooting)

The repository documents remain authoritative:
[README](https://github.com/flynn33/Mirmir/blob/main/README.md),
[Product Support](https://github.com/flynn33/Mirmir/blob/main/PRODUCT_SUPPORT.md),
[v4 Roadmap](https://github.com/flynn33/Mirmir/blob/main/DETERMINISTIC_ENGINE_V4_ROADMAP.md), and
[Changelog](https://github.com/flynn33/Mirmir/blob/main/CHANGELOG.md).
