# Architecture Overview

Mirmir v4 is organized around an immutable, hash-addressed execution plan.
Media facts are observed once, canonicalized into typed state, planned before
processing, executed by one declared backend, semantically verified, and only
then published.

```mermaid
flowchart LR
  A["Media probe + request"] --> B["CanonicalMediaState"]
  B --> C["Pure v4 planner"]
  R["Verified P06 RuntimeManifest"] --> C
  C --> P["Hashed ASHExecutionPlan"]
  P --> J["Durable job reducer"]
  J --> X{"Declared executor"}
  K["Shared fixed-point kernel IR"] --> X
  H["Bounded temporal history"] <--> X
  X --> V["Pixel + semantic verifier"]
  V --> O["Atomic segment assembly + commit"]
  J <--> D["Events + checkpoints + artifacts"]
  J --> L["Privacy-filtered diagnostic journal"]
```

## Core boundaries

1. **Observe.** AVFoundation supplies ordered track, timing, geometry, color,
   field, alpha, and metadata facts without inventing missing declarations.
2. **Canonicalize.** `CanonicalMediaState` preserves those facts as stable,
   typed values.
3. **Plan.** The v4 planner binds source facts, target, explicit backend,
   verified P06 runtime, track actions, temporal/reset rules, and verifier
   obligations into a canonical plan identity.
4. **Execute.** CPU and Metal consume the same coefficients, rounding, clamps,
   temporal policy, and plan. Executors do not invent fallback policy.
5. **Persist.** The durable reducer records jobs, events, bookmarks, segment
   checkpoints, runtime identity, and registered artifacts.
6. **Verify and publish.** Output is reopened and compared with the plan before
   an atomic destination update.
7. **Recover.** Relaunch reconciles the durable ledger and owned artifacts,
   resuming only identity-compatible work.
8. **Observe.** One bounded diagnostic journal retains session/job identity,
   sparse active-job progress and process measurements, detailed failures,
   recovery, and final publication. Unchanged appends reuse validated history.
   Development records retain privacy-permitted local paths and error prose
   while rejecting credential-shaped values and media bytes.

Apple-native routes retain their framework-controlled scheduling.
Version 1.6.0 partitions deterministic motion matching into bounded parallel
block batches. Completion order does not affect vector order, integer
reductions, or history. Frames, source/output motion phases, and checkpoint
commits remain ordered. Active work holds scoped user-initiated process
activities; waiting work does not. See
[Deterministic Motion Parallelism](Deterministic-Motion-Parallelism).

## Determinism boundary

The P06 bundle authenticates the measurement contract, branch program,
operator controls, fixed-point kernel, Metal library, algebra certificate,
corpora, and builder/source provenance. Missing, stale, or modified assets fail
engine preparation.

The release contract requires byte-identical visible CPU/Metal planes for the
admitted conformance matrix. Container bytes may differ when a system encoder
writes non-semantic data; semantic media equality remains mandatory.

The historical 1.4.3 bundle binds semantic runtime-manifest identity
`b58b8e53d083b0f15d9a3027c2f043f07f1657a029cbd6303484a25e4d1789c5`,
production-source revision
`3f0ef7491ee543409a32d3f5d38c5d67180bebb871e1affd32943b4412faf720`, and
builder-source identity
`a7ff1bba43dd090b04a39d9098a69a11843a19cc58dc5e7ac7b48a1941d975de`.

## Current qualification boundary

The engine implementation originally landed in version 1.3.0; the current
source identity is version 1.7.2 build 20. Release clearance remains on hold; see
[Testing and Verification](Testing-and-Verification). Historical native menu lifecycle and
development-signed universal Release build verification passed; see
[Window Lifecycle](Window-Lifecycle).
The historical 1.7.0 (17) finish-stage repair passed the
full native Debug suite with 658 tests, zero failures and 12 explicit opt-in
skips, and the complete migration suite with 102/102 passing and no skips.
Production finalization and independent verification passed for the complete
saved 148,176-frame Metal job, both audio tracks and 14 chapters. The signed
universal repair was installed and launched on October 7. Recovery reused
completed GPU segments; a fresh full GPU render was not repeated. See
[Deterministic Finalization Repair](Deterministic-Finalization-Repair). Earlier
spatial-publication Debug passed 635 tests and Release passed 630, each with
zero failures and six skips; both reported no runtime warnings. These passing
runs do not identify or repair the earlier
decoded H.264 parity incident. The pre-version-alignment spatial
candidate passed Debug with 635 tests, zero failures, and six opt-in skips.
Release passed 630 tests with one strict decoded H.264 parity failure and five
opt-in skips. All 156 pre-encoder frames match; decoded ordinals 125–148 and
154 differ. Four traced repeats match, but the cause was unknown at that checkpoint. Exact
spatial-reference tests and the isolated 8.91× stage measurement do not close
that issue. At that checkpoint the runtime source-identity gate was open; production stopped at
stale frozen capture-observer locks; assets, trust constants, and checks were
retained unchanged. See [Deterministic Spatial Parallelism](Deterministic-Spatial-Parallelism)
and [Testing and Verification](Testing-and-Verification).

Historical 1.6.0 native Debug and Release
suites passed with zero failures, and the universal Release app passed with
zero compiler warnings and errors. The corrected native 66-frame
1080p-to-4K workflow completed with 35/35 independent output checks, and
optimized motion benchmarks retained identical fields. Source was published on `main` at [817f1f2](https://github.com/flynn33/Mirmir/commit/817f1f2f56f5b59a5d36818505c368e12069bf48). See
[Testing and Verification](Testing-and-Verification). M7 is complete under its headless
XCTest frame-simulator scope: the five-candidate run for source commit
`ce780af87107d90142d860f328dca4a72fea3047` selected `candidate_v4`, with a
quality index of 122.792052, a paired 95% lower bound of 122.312761, and
total/median/p95 processing-time ratios of 0.025213/0.026859/0.030117. The
total processing-time reduction was 97.478689%.

The [sealed simulator evidence](https://github.com/flynn33/Mirmir/tree/ced723ef7f2304083356d41e14b3cd58d89f55d9/docs/v4/evidence/m7-simulation-selection-2026-09-21)
is the 1,372-artifact qualification record. The historical P06 source-provenance
gate rejected both the unchanged 1.4.5 source and the 1.5.0 tree because their
production source closures differed from the packaged revision. That gate was
open; passing build and behavior tests does not close it. M7 does not require
or establish physical-device behavior, notarization, shipping, or distribution. The signed
Developer ID archive for commit `36b749d` remains separate historical
release-tooling evidence.

Version 1.3.2 adds post-qualification conformance corrections for exact
processed-video media origins and edit-map timescales, codec-aware AAC wrapper
normalization, decoded cadence, legal video-range excursions, destination-bound
temporary artifacts, and durable original-source identity. These corrections
do not replace or reinterpret the sealed M7 candidate selection.

Version 1.3.4 separates the live Upscale preview from the independent Compare
player, preserves multiple audio tracks, corrects legal NTSC cadence handling,
adds stable timing-site diagnostics, and permits authenticated recovery from a
failed job's last verified nonterminal checkpoint.

Version 1.4.0 adds one selectable bookmark-backed durable-cache root, return to
internal storage, inactive individual and bulk job deletion, and owned cache
cleanup. Cache moves require an empty queue, active lifecycles reject deletion,
and completed destination movies are outside every deletion namespace.

Version 1.4.1 reconstructs exact nominal frame starts and centralizes exact or
explicitly admitted adjacent-tick conversion for source, writer, and assembly
clocks. Nonterminal and terminal segment boundaries use the same fail-closed
policy. Before the October 1 cache clear, the incomplete Ferris job had 148,140
committed frames and a 36-frame terminal remainder; its cached data was then
removed with owner authorization. The then-installed 1.3.4 build-8 app did not
contain this correction.

Version 1.4.2 repaired the Settings and Queue cache confirmations and read
back durable queue state after cleanup. Isolated tests verified completed,
failed, cancelled, paused, and contained job removal and the empty-queue
location gate. The owner-authorized live cache clear used the then-installed
1.4.1 build-10 app. The installed `/Applications/Mirmir.app` was checked on
October 4 as 1.4.5 (14); that historical observation is separate from current
source verification.

Version 1.4.3 makes clock conversion exact-first at the shared
`MediaClockConversionPolicyV4` boundary. Every value representable on the
declared clock is returned exactly without consulting a distinct admitted
boundary. Only incommensurate values require an independently admitted
adjacent floor or ceiling tick. The durable coordinator separately inventories
encoded primary-video samples and requires the terminal decoded ordinal to
account for the full inventory before finalization or recovery publication.

Version 1.5.0 reuses validated diagnostic journal history, collects sparse
active-job summaries, and corrects Mach CPU-counter units. Cheap cumulative
segment timers split source authentication, engine processing, and checkpoint
commit/working cleanup. The deterministic scaler restores cheaper NV12/P010
validation, and source hashing avoids buffer copies. Full-source authentication
still occurs at every segment boundary; no full-movie throughput result follows
from the isolated append or scaler measurements.

Version 1.7.0 adds bounded parallel spatial conditioning after the selected
fixed-point scaler. Workers own disjoint row stripes and three-row rings; saved
original boundary rows preserve the serial stencil and full pixel/control
parity. CPU conditioning remains shared by both routes, and frame history
stays sequential.

Version 1.6.0 adds bounded parallel motion matching and scoped processing
activities without reverting the exact cadence policy or parallelizing frame
history. Both CPU and Metal retain their declared spatial executor. Short NTSC
tracks with rounded average-rate metadata now resolve to exact `1001/24000`
cadence only with distinguishing fine-clock evidence. Decoded cadence remains
strict: nonadjacent timestamps and real gaps still fail.

Source: [v4 roadmap](https://github.com/flynn33/Mirmir/blob/main/DETERMINISTIC_ENGINE_V4_ROADMAP.md).
