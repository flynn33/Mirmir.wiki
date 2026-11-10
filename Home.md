# Mirmir Wiki

**Mirmir is a native macOS video upscaler—and a working proof that the [ASH Model](https://github.com/flynn33/ASH-Model) can develop real software.**

ASH supplies the deterministic state algebra, measurement projection, branch program, and recovery vocabulary. Mirmir turns those semantics into a product: explicit local processing, authenticated P06 CPU and Metal executors, whole-asset media planning, durable jobs, and fail-closed verification.

Current source identity: **1.7.1 (build 19)**. Public binary distribution is a separate operator action.

```mermaid
flowchart LR
  ASH["ASH Model<br/>finite algebra + mapping"] --> SEM["Deterministic semantics<br/>measure · branch · recover"]
  SEM --> P06["Mirmir P06 runtime<br/>CPU + Metal"]
  P06 --> APP["macOS product<br/>plan · execute · verify · publish"]
  APP --> PROOF["Working software proof"]
```

## Why this wiki centers on ASH

| Layer | What it is | Where to read |
| --- | --- | --- |
| **ASH Model** | Verified 9-bit hypercube mathematics, `[9,4,4]` code, Adinkra/Garden checks, deterministic image/video mapping | [ASH Model in Mirmir](ASH-Model) · [ASH-Model repo](https://github.com/flynn33/ASH-Model) |
| **Software proof** | How ASH concepts become Mirmir components, workflows, and release gates | [ASH and Mirmir](ASH-and-Mirmir) |
| **Product architecture** | Observe → plan → execute → verify → publish around one hashed ASH execution plan | [Architecture Overview](Architecture-Overview) |
| **Deterministic engines** | Explicit P06 CPU and Metal routes that share one fixed-point contract | [CPU Reference](Deterministic-ASH-CPU-Reference) · [Metal Accelerated](Deterministic-ASH-Metal-Accelerated) |

ASH distinguishes **proved finite mathematics**, **specified deterministic computation**, and **interpretive research**. Mirmir product claims stay inside the first two: executable, authenticated, and testable software semantics—not cosmology validation.

## Reading map

```mermaid
flowchart TD
  H["Home"] --> A["ASH Model"]
  H --> M["ASH and Mirmir"]
  A --> M
  M --> ARCH["Architecture Overview"]
  ARCH --> CPU["Deterministic ASH CPU"]
  ARCH --> MTL["Deterministic ASH Metal"]
  ARCH --> PIPE["AVFoundation Media Pipeline"]
  H --> START["Getting Started"]
  START --> FLOW["User Workflow"]
  H --> TEST["Testing and Verification"]
```

### Start with ASH

1. [ASH Model](ASH-Model) — structure, principles, claim boundaries
2. [ASH and Mirmir](ASH-and-Mirmir) — concept → component mapping and development workflow
3. [Architecture Overview](Architecture-Overview) — how the product is organized around ASH

### Use the product

4. [Getting Started](Getting-Started)
5. [User Workflow and Interface](User-Workflow-and-Interface)
6. [Backend Catalog and Selection](Backend-Catalog-and-Selection)
7. [Settings and Diagnostics](Settings-and-Diagnostics)
8. [Troubleshooting](Troubleshooting)

### Dig into engines and evidence

9. [Deterministic ASH CPU Reference](Deterministic-ASH-CPU-Reference)
10. [Deterministic ASH Metal Accelerated](Deterministic-ASH-Metal-Accelerated)
11. [Deterministic Spatial Parallelism](Deterministic-Spatial-Parallelism)
12. [Deterministic Motion Parallelism](Deterministic-Motion-Parallelism)
13. [Testing and Verification](Testing-and-Verification)

## Product snapshot

![Mirmir Dashboard](images/dashboard-dark.png)

_Historical dashboard capture. It does not show the current Upscale and Compare surfaces and is not current feature evidence._

**What Mirmir does**

- Explicit, local video upscaling on macOS 15.4+
- Deterministic ASH P06 CPU and Metal routes beside supported Apple-native backends
- Whole-asset planning for video and associated media tracks
- Durable bookmark-backed jobs with segment/temporal checkpoints
- Semantic verification before atomic publication

**What Mirmir does not claim here**

- Public binary distribution or App Store / notarized shipping status
- Whole-movie throughput guarantees from stage-level speedups
- That interpretive ASH cosmology work is validated by the app

Authoritative source documents: [README](https://github.com/flynn33/Mirmir/blob/main/README.md) · [Product Support](https://github.com/flynn33/Mirmir/blob/main/PRODUCT_SUPPORT.md) · [v4 Roadmap](https://github.com/flynn33/Mirmir/blob/main/DETERMINISTIC_ENGINE_V4_ROADMAP.md) · [Changelog](https://github.com/flynn33/Mirmir/blob/main/CHANGELOG.md)

## Current status at a glance

| Topic | Status | Detail |
| --- | --- | --- |
| Source version | **1.7.1 (19)** | [Window > Show Main Window](Window-Lifecycle) (**Command-0**) |
| Deterministic engines | P06 CPU + Metal | Shared fixed-point plan; no silent backend substitution |
| Spatial parallelism | Bounded row stripes | Measured stage speedups; full-movie time unqualified — [Spatial Parallelism](Deterministic-Spatial-Parallelism) |
| Motion parallelism | Bounded parallel batches | Fixed-order merge; sequential history — [Motion Parallelism](Deterministic-Motion-Parallelism) |
| Finish-stage repair | Verified for saved Metal job | 148,176 frames, 2 audio, 14 chapters — [Finalization Repair](Deterministic-Finalization-Repair) |
| M7 selection | Complete (simulator scope) | `candidate_v4` sealed evidence — [Testing](Testing-and-Verification) |
| Open gates | Documented | Decoded H.264 parity incident; runtime source-identity — [Known Issues](https://github.com/flynn33/Mirmir/blob/main/KNOWN_ISSUES.md) |

## Live roadmap tracker

[![Deterministic Engine v4 roadmap status](https://github.com/flynn33/Mirmir/blob/main/docs/v4/roadmap-status.svg?raw=true)](https://github.com/flynn33/Mirmir/blob/main/DETERMINISTIC_ENGINE_V4_ROADMAP.md)

The tracker is regenerated and checked on every source-repository push.

## Navigation

| Section | Pages |
| --- | --- |
| **ASH** | [ASH Model](ASH-Model) · [ASH and Mirmir](ASH-and-Mirmir) · [Glossary](Glossary) |
| **Product guide** | [Getting Started](Getting-Started) · [User Workflow](User-Workflow-and-Interface) · [Window Lifecycle](Window-Lifecycle) · [Settings](Settings-and-Diagnostics) · [Cache](Cache-Management) · [FAQ](FAQ) · [Troubleshooting](Troubleshooting) |
| **Architecture** | [Overview](Architecture-Overview) · [Active Source Boundary](Active-Source-Boundary) · [Media Pipeline](AVFoundation-Media-Pipeline) · [Media Clock](Media-Clock-Conversion-Policy) · [Atomic Output](Atomic-Output-and-Failure-Safety) |
| **Engines** | [Apple-Native](Apple-Native-Backends) · [ASH CPU](Deterministic-ASH-CPU-Reference) · [ASH Metal](Deterministic-ASH-Metal-Accelerated) · [Spatial](Deterministic-Spatial-Parallelism) · [Motion](Deterministic-Motion-Parallelism) |
| **Reference** | [Media Formats](Media-Format-Support) · [Security](Security-and-Privacy) · [Testing](Testing-and-Verification) · [Versioning](Versioning-and-Release-Workflow) · [Legal](Legal-Licensing-and-Notices) |

External: [Mirmir source](https://github.com/flynn33/Mirmir) · [ASH Model](https://github.com/flynn33/ASH-Model) · [ASH Model wiki](https://github.com/flynn33/ASH-Model/wiki)
