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
8. **Observe.** A separate bounded diagnostic journal records stable typed
   lifecycle, failure, and actual resource measurements without storing media,
   user paths, credentials, or localized error prose.

Apple-native routes retain their framework-controlled scheduling.
Deterministic resource allocation is a post-first-release target and is not
part of the version 1.4.0 product contract.

## Determinism boundary

The P06 bundle authenticates the measurement contract, branch program,
operator controls, fixed-point kernel, Metal library, algebra certificate,
corpora, and builder/source provenance. Missing, stale, or modified assets fail
engine preparation.

The release contract requires byte-identical visible CPU/Metal planes for the
admitted conformance matrix. Container bytes may differ when a system encoder
writes non-semantic data; semantic media equality remains mandatory.

## Current qualification boundary

The engine implementation originally landed in version 1.3.0; the current
repository identity is version 1.4.2 build 11. M7 is complete under its headless
XCTest frame-simulator scope: the five-candidate run for source commit
`ce780af87107d90142d860f328dca4a72fea3047` selected `candidate_v4`, with a
quality index of 122.792052, a paired 95% lower bound of 122.312761, and
total/median/p95 processing-time ratios of 0.025213/0.026859/0.030117. The
total processing-time reduction was 97.478689%.

The [sealed simulator evidence](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/m7-simulation-selection-2026-09-21)
is the 1,372-artifact qualification record. M7 does not require or establish
physical-device behavior, notarization, shipping, or distribution. The signed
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
removed with owner authorization. The installed 1.3.4 build 8 app does not
contain this correction.

Version 1.4.2 repairs the Settings and Queue cache confirmations and reads
back durable queue state after cleanup. Isolated tests verified completed,
failed, cancelled, paused, and contained job removal and the empty-queue
location gate. The installed `/Applications` app remains 1.4.1 build 10; its
live cache was cleared with owner authorization and now has zero jobs.

Source: [v4 roadmap](https://github.com/flynn33/Mirmir/blob/main/DETERMINISTIC_ENGINE_V4_ROADMAP.md).
