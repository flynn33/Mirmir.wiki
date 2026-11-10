# Architecture Overview

Mirmir’s architecture is the software expression of ASH: **observe facts once**, **bind an authenticated semantic kernel**, **execute one immutable plan**, **verify before publish**, and **recover only identity-compatible work**.

ASH supplies the measurement, code, branch, and temporal vocabulary. The product wraps that kernel in media planning, durable jobs, and explicit backend identity. Background: [ASH Model](ASH-Model) · [ASH and Mirmir](ASH-and-Mirmir).

## System shape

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

```mermaid
flowchart TB
  subgraph ashkernel ["ASH semantic kernel"]
    MEAS["Measurements + hysteresis"]
    CODE["[9,4,4] code + parity"]
    BR["Branch program"]
    OP["Operators + scoring"]
    TEMP["Temporal state"]
  end
  subgraph product ["Product shell"]
    UI["Upscale · Compare · Settings"]
    Q["Durable queue + cache"]
    MEDIA["AVFoundation whole-asset plan"]
    DIAG["Diagnostics journal"]
  end
  ashkernel --> P06["P06 CPU / Metal executors"]
  MEDIA --> P06
  P06 --> Q
  Q --> UI
  Q --> DIAG
```

## Core boundaries

1. **Observe.** AVFoundation supplies ordered track, timing, geometry, color, field, alpha, and metadata facts without inventing missing declarations.
2. **Canonicalize.** `CanonicalMediaState` preserves those facts as stable, typed values.
3. **Plan.** The v4 planner binds source facts, target, explicit backend, verified P06 runtime, track actions, temporal/reset rules, and verifier obligations into a canonical plan identity.
4. **Execute.** CPU and Metal consume the same coefficients, rounding, clamps, temporal policy, and plan. Executors do not invent fallback policy.
5. **Persist.** The durable reducer records jobs, events, bookmarks, segment checkpoints, runtime identity, and registered artifacts—including ASH measurement/hysteresis state.
6. **Verify and publish.** Output is reopened and compared with the plan before an atomic destination update.
7. **Recover.** Relaunch reconciles the durable ledger and owned artifacts, resuming only identity-compatible work.
8. **Diagnose.** One bounded journal retains session/job identity, sparse progress, failures, recovery, and publication facts without media bytes or credential-shaped values.

Apple-native routes retain their framework-controlled scheduling and do not inherit the full deterministic P06 format contract. See [Backend Catalog and Selection](Backend-Catalog-and-Selection).

## Determinism boundary

```mermaid
flowchart TD
  BUNDLE["P06 authenticated bundle"] --> ADM{"Preparation admission"}
  ADM -->|pass| PLAN["Immutable ASHExecutionPlan"]
  ADM -->|fail| STOP["Fail closed"]
  PLAN --> CPU["CPU Reference"]
  PLAN --> MTL["Metal Accelerated"]
  CPU --> PARITY["Visible-plane parity<br/>on admitted matrix"]
  MTL --> PARITY
  PARITY --> SEM["Semantic media equality"]
```

The P06 bundle authenticates the measurement contract, branch program, operator controls, fixed-point kernel, Metal library, algebra certificate, corpora, and builder/source provenance. Missing, stale, or modified assets fail engine preparation.

The release contract requires byte-identical visible CPU/Metal planes for the admitted conformance matrix. Container bytes may differ when a system encoder writes non-semantic data; semantic media equality remains mandatory.

Historical 1.4.3 bundle identities (for forensic continuity):

- Semantic runtime-manifest identity `b58b8e53d083b0f15d9a3027c2f043f07f1657a029cbd6303484a25e4d1789c5`
- Production-source revision `3f0ef7491ee543409a32d3f5d38c5d67180bebb871e1affd32943b4412faf720`
- Builder-source identity `a7ff1bba43dd090b04a39d9098a69a11843a19cc58dc5e7ac7b48a1941d975de`

## Parallelism without forking ASH semantics

Version **1.6.0** partitions deterministic motion matching into bounded parallel block batches. Completion order does not affect vector order, integer reductions, or history. Frames and checkpoint commits remain ordered. See [Deterministic Motion Parallelism](Deterministic-Motion-Parallelism).

Version **1.7.0** adds bounded parallel spatial conditioning with disjoint row stripes and immutable boundary rows so the serial integer stencil and controls are preserved. See [Deterministic Spatial Parallelism](Deterministic-Spatial-Parallelism).

Active work holds scoped user-initiated process activities; waiting work does not.

## Media and durability

```mermaid
flowchart TD
  PLAN["Canonical whole-asset plan"] --> WORK["Registered sibling work artifacts"]
  WORK --> TRACKS["Ordered track migration"]
  TRACKS --> EXEC["Declared deterministic or Apple executor"]
  EXEC --> CKPT["Segment checkpoints"]
  CKPT --> TERM["Terminal source-sample completeness"]
  TERM --> ASM["Deterministic assembly"]
  ASM --> VER["Reopen + semantic verification"]
  VER -->|ok| PUB["Atomic destination publication"]
  VER -->|fail| CONT["Contain or discard owned work"]
```

Detail: [AVFoundation Media Pipeline](AVFoundation-Media-Pipeline) · [Atomic Output and Failure Safety](Atomic-Output-and-Failure-Safety) · [Media Clock Conversion Policy](Media-Clock-Conversion-Policy) · [Cache Management](Cache-Management).

## Qualification boundary (summary)

Current source identity is **1.7.1 build 19**. Dense dated receipts live on [Testing and Verification](Testing-and-Verification); open items on [Known Issues](https://github.com/flynn33/Mirmir/blob/main/KNOWN_ISSUES.md).

| Milestone | Scope | Result |
| --- | --- | --- |
| M7 | Headless XCTest frame-simulator selection | `candidate_v4` selected; sealed 1,372-artifact evidence set |
| 1.7.0 finish-stage repair | Saved Metal job finalization | 148,176 frames, 2 audio, 14 chapters verified; fresh full GPU render not repeated |
| Spatial stage | Fixture timing | Measured stage speedups; full-movie time unqualified |
| Open | Product honesty | Decoded H.264 parity incident; runtime source-identity gate |

M7 does not require physical-device behavior, notarization, shipping, or distribution.

## Version thread (compact)

| Version | Architectural addition |
| --- | --- |
| 1.3.0 | Deterministic engine, media, durable workflow |
| 1.3.2–1.3.4 | Conformance repairs; Upscale/Compare split; multi-audio; authenticated failed-job resume |
| 1.4.x | Cache management; exact media-clock policy; terminal sample inventory |
| 1.5.0 | Diagnostic journal efficiency; scaler/auth path cost reductions |
| 1.6.0 | Parallel motion; processing activities; NTSC metadata recognition |
| 1.7.0 | Finish-stage repair; parallel spatial conditioning |
| 1.7.1 | Window > Show Main Window lifecycle |

Authoritative roadmap: [DETERMINISTIC_ENGINE_V4_ROADMAP.md](https://github.com/flynn33/Mirmir/blob/main/DETERMINISTIC_ENGINE_V4_ROADMAP.md).

## Related pages

- [ASH Model](ASH-Model)
- [ASH and Mirmir](ASH-and-Mirmir)
- [Active Source Boundary](Active-Source-Boundary)
- [Deterministic ASH CPU Reference](Deterministic-ASH-CPU-Reference)
- [Deterministic ASH Metal Accelerated](Deterministic-ASH-Metal-Accelerated)
- [Testing and Verification](Testing-and-Verification)
