# Mirmir documentation

<img src="images/brand-icon.png" alt="Mirmir application icon" width="128">

**Mirmir** is a native, sandboxed macOS video upscaler built for explicit local processing. It combines James Daley's deterministic **Adinkra-Stabilized Hypercube (ASH) Model** implementations with individually selectable Apple-native scaling technologies. Every processing method has a visible identity, a source- and target-specific availability result, and a defined contract: an explicit selection is never silently replaced by another backend.

Mirmir is published under the **Raven Forge Software** brand and developed by **James Daley**. The current documentation describes version **1.2.0** (build **2**) and was last verified on **August 2, 2026**.

> [!IMPORTANT]
> Mirmir's deterministic CPU and Metal routes are distinct from its Apple-native routes. VideoToolbox, MetalFX, Metal Performance Shaders, Core Image, Accelerate/vImage, and VideoToolbox Pixel Transfer are selectable processing methods; they are not represented as hidden stages governed by the ASH engine.

![Mirmir Dashboard in Arctic Indigo light mode](images/dashboard-light.png)

## What Mirmir provides

Mirmir is designed around clarity and reproducibility rather than a single opaque “enhance” button:

- **Explicit processing methods.** Choose Automatic, an ASH deterministic preview, or a specific Apple-native scaler. The Methods page explains exactly why each route is available, needs a model download, or cannot process the current source and target.
- **Deterministic ASH routes.** The CPU reference supports exact 2× and 3:2 spatial routes for compatible progressive 8-bit NV12 input. The Metal accelerated preview executes the checked-in P05 definitions through the existing six-stage Metal runtime without external serialized runtime files.
- **Before-and-after review.** The completed-job viewer presents the original and processed media in a synchronized split comparison with a draggable divider.
- **Live operational context.** The Dashboard reports Mirmir process CPU use, physical memory footprint, resident memory, disk I/O, queue state, video progress, and the truthful state of an explicitly selected Metal route.
- **Conservative media handling.** Work is written to a sibling temporary movie, validated, and only then moved or atomically replaced at the requested destination. Cancellation and failure remove incomplete temporary output.
- **No silent substitution.** If an explicit backend fails availability, preparation, processing, or validation, the job fails under that backend's identity. Mirmir does not quietly reroute it through a different scaler.
- **Local-first workflow.** Source and destination media are handled through the macOS App Sandbox and user-selected file URLs. The active app contains no direct analytics or networking client. Apple may perform a system-managed model download, About Mirmir links can open external websites, and macOS or a filesystem provider may transfer media when the selected file URL is on a network-mounted or cloud-backed location.

## Product at a glance

| Area | Current product contract |
| --- | --- |
| Platform | Native SwiftUI macOS application; macOS 15.4 or later |
| Source build | Xcode 26 or later; shared `Mirmir` scheme |
| Input model | One enabled local video track, optional compatible audio |
| Spatial geometry | General Apple-native scaling where supported; exact 2× and 3:2 for deterministic ASH routes |
| Pixel formats | Progressive 8-bit NV12 (`420v` video range or `420f` full range) under backend-specific constraints |
| Output | QuickTime `.mov`: HEVC, H.264, or Apple ProRes 422 |
| Timing | Source presentation timestamps retained for spatial routes; Smooth Motion adds midpoint frames while preserving normal playback duration |
| Publication | Validated sibling temporary output followed by atomic move or replacement |
| Persistent product data | Appearance preference only; the current Library and Queue views are in-memory representations of the active source and bounded job |
| Version source of truth | Repository `VERSION`, synchronized with Xcode `MARKETING_VERSION` |
| Distribution | Signing, notarization, packaging, release creation, and publication are manual |

## Processing architecture

The runtime is deliberately layered so that user intent, capability discovery, media I/O, and pixel processing remain separately testable.

```mermaid
flowchart LR
  USER["User and SwiftUI workspace"] --> VM["MirmirViewModel<br/>MainActor state"]
  VM --> CAT["Backend catalog<br/>capability snapshot"]
  VM --> CO["UpscaleCoordinator<br/>job actor"]
  CO --> PROBE["VideoProbe<br/>source facts"]
  CO --> PREP["Prepared backend<br/>one identity per job"]
  CO --> SESSION["AVFoundation media session"]
  SESSION --> PREP
  PREP --> ASH["ASH CPU or Metal preview"]
  PREP --> APPLE["Explicit Apple-native adapter"]
  SESSION --> SAFE["Validate and atomically publish"]
```

The compiled Xcode target is the authority for what is active. Earlier and experimental source remains in the repository for reference, but excluded files are not part of the shipping runtime. See [Architecture Overview](Architecture-Overview) and [Active Source Boundary](Active-Source-Boundary) before using repository-wide file counts to reason about the product.

## Choose a path through the documentation

### Use Mirmir

1. [Getting Started](Getting-Started) — requirements, cloning, building, launching, and first-run checks.
2. [User Workflow and Interface](User-Workflow-and-Interface) — Dashboard, Library, Upscale, Queue, Methods, Settings, About Mirmir, and Diagnostics.
3. [Backend Catalog and Selection](Backend-Catalog-and-Selection) — how availability is computed and how Automatic differs from explicit selection.
4. [Media Format Support](Media-Format-Support) — codecs, range, color, timing, audio, orientation, and unsupported cases.
5. [Troubleshooting](Troubleshooting) — symptom-oriented diagnosis from source probe through publication.

### Understand the implementation

1. [Architecture Overview](Architecture-Overview) — actors, state ownership, framework boundaries, and cancellation.
2. [Video Probing and Domain Model](Video-Probing-and-Domain-Model) — `AppState`, source facts, request validation, and output settings.
3. [Apple-Native Backends](Apple-Native-Backends) — VideoToolbox, MetalFX, MPS, Core Image, vImage, and pixel transfer.
4. [Deterministic ASH CPU Reference](Deterministic-ASH-CPU-Reference) — analysis, state packing, dispatch, reconstruction, and determinism.
5. [Deterministic ASH Metal Preview](Deterministic-ASH-Metal-Preview) — in-memory P05 runtime inputs, resource ring, compute stages, and preview status.
6. [AVFoundation Media Pipeline](AVFoundation-Media-Pipeline) — reader/writer lifecycle, timing, audio, and backend integration.
7. [Atomic Output and Failure Safety](Atomic-Output-and-Failure-Safety) — temporary files, validation, publication, cancellation, and cleanup.

### Develop, verify, and release

1. [Testing and Verification](Testing-and-Verification) — unit suites, deterministic matrices, commands, and the dated verification record.
2. [Security and Privacy](Security-and-Privacy) — sandbox permissions, scoped URLs, local telemetry, logs, and external boundaries.
3. [Versioning and Release Workflow](Versioning-and-Release-Workflow) — `release.feature.patch`, PR labels, consistency checks, and manual release steps.
4. [Legal, Licensing, and Notices](Legal-Licensing-and-Notices) — ASH terms, attribution, restrictions, and bundled notices.

The [FAQ](FAQ) and [Glossary](Glossary) provide quick answers and shared terminology. [Brand and Visual System](Brand-and-Visual-System) documents the Midnight Nordic and Arctic Indigo interface, while [Dashboard Telemetry](Dashboard-Telemetry) defines every operational metric.

## Supported method families

| Family | Methods | Selection behavior |
| --- | --- | --- |
| Mirmir deterministic | CPU Reference Preview; Metal Accelerated Preview | Explicit only; exact supported geometry; no Apple fallback |
| VideoToolbox enhancement | Super Resolution Quality; Super Resolution Low Latency; Smooth Motion + Spatial Upscale | macOS 26-era APIs; capability and model state are probed for the current source and target |
| Metal spatial | MetalFX Spatial; MPS Lanczos; MPS Bilinear | Requires a compatible Metal device and each adapter's exact format/color contract |
| Image and CPU frameworks | Core Image Lanczos; Core Image Bicubic; vImage High Quality; vImage Standard | Explicit format/range contracts; conversion paths may not preserve code values exactly |
| VideoToolbox utility | Pixel Transfer | Explicit progressive SDR NV12 spatial route |
| Automatic | Fixed seven-method spatial order | Considers only available Apple-native spatial methods; excludes ASH deterministic routes and Smooth Motion |

Automatic evaluates, in order: VideoToolbox Quality, VideoToolbox Low Latency, MetalFX, MPS Lanczos, Core Image Lanczos, vImage High Quality, then VideoToolbox Pixel Transfer. It chooses the first method whose availability is **Available** for the exact source and target. A model-download-required result is not treated as available.

## Important support boundaries

Mirmir intentionally refuses media it cannot handle honestly:

- No implemented route preserves P010 or 10-bit HDR end to end; HDR input is reported as unavailable rather than silently tone-mapped.
- Interlaced video, non-square pixel aspect ratio, explicit clean-aperture rescaling, alpha, arbitrary ASH geometry, and multiple enabled video tracks are outside the current contract.
- Alternate audio tracks, subtitles, captions, chapters, timecode, and auxiliary metadata are not copied.
- Current ASH CPU analysis is frame-local: history and temporal-evidence inputs are presently `nil`. The broader ASH framework supports temporal concepts, but this documentation does not claim that this product snapshot performs cross-frame ASH temporal persistence.
- The deterministic Metal implementation is a **development P05 preview**, not a release-locked P06 artifact. Its repeatability tests do not establish bit identity with the CPU reference.

See [Media Format Support](Media-Format-Support) and [Deterministic ASH Metal Preview](Deterministic-ASH-Metal-Preview) for the precise contracts.

## About the ASH Model

The **Adinkra-Stabilized Hypercube Model** is a finite-state mathematical and computational framework developed by **James Daley**. Mirmir is the first video upscaler to implement the ASH Model as a deterministic upscaling engine. Its current reference routes analyze compatible video planes, encode finite state, decode bounded dispatch decisions, and reconstruct output through explicit, testable stages.

Learn more at [ashcosmology.net](https://ashcosmology.net/) or visit the [ASH Model reference repository](https://github.com/flynn33/ASH-Model). Use and distribution of the ASH material are governed by the bundled ASH license; do not infer a general open-source or commercial-use grant from source visibility. Read [Legal, Licensing, and Notices](Legal-Licensing-and-Notices) before redistribution or commercial use.

## Current verification record

The version 1.2.0 snapshot was verified on August 2, 2026 using Xcode 26.2, Swift 6.2.3, macOS SDK 26.2, and an arm64 Mac running macOS 26.6:

- 71 of 71 macOS application tests passed, with no failures or skips.
- 6 of 6 version-tool tests passed.
- `update_version.py --check` confirmed repository/Xcode version consistency.
- The built application reported version 1.2.0, build 2, bundle identifier `com.mirmir.app`, and minimum macOS 15.4.

This is a dated verification record, not a promise that every device, source, codec combination, or future SDK produces the same result. Follow [Testing and Verification](Testing-and-Verification) for a reproducible check on your machine.

---

**Next:** begin with [Getting Started](Getting-Started), or open [User Workflow and Interface](User-Workflow-and-Interface) for a visual tour.
