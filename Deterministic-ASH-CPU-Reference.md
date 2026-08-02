# Deterministic ASH CPU Reference

The **Mirmir Deterministic CPU** backend is the application’s auditable CPU reference path for ASH-guided spatial video upscaling. It operates locally on progressive, 8-bit NV12 frames, preserves the backend identity chosen by the user, and exposes only the two scale routes implemented by the checked-in P05 spatial reference: **exact 2×** and **exact 3:2**.

> **Status:** development/reference implementation. The product identifier is <code>mirmirDeterministicCPU</code>, and the public implementation version is <code>ash-p05-cpu-reference-preview</code>. “Reference” means that this is the readable behavioral baseline for the current P05 spatial design; it is not a claim that every broader ASH research subsystem is active in the shipping adapter.

## Contract at a glance

| Property | Current contract |
| --- | --- |
| Backend ID | <code>mirmirDeterministicCPU</code> |
| Execution device | CPU |
| Input and output layout | 8-bit bi-planar 4:2:0 NV12 |
| Supported code ranges | Video range and full range |
| Supported scale routes | Exact 2× and exact 3:2 |
| Scan type | Progressive only; no deinterlace stage |
| Chroma siting | An explicit supported Core Video progressive chroma location is required |
| ASH configuration | Development P05 mapping and operator-bank definitions |
| State input | Enabled |
| Temporal inputs | **Not active:** history and temporal evidence are currently passed as <code>nil</code> |
| Fallback behavior | No silent substitution to another backend |
| Instrumentation in product adapter | Local no-op ASH recorder |

## Processing pipeline

~~~mermaid
flowchart LR
    A["Decoded source CVPixelBuffer<br/>progressive 8-bit NV12"] --> B["Validate geometry, range,<br/>planes, and chroma location"]
    B --> C["Copy color and media attachments"]
    C --> D["Extract Y, Cb, and Cr code planes"]
    D --> E["Analyze luma source sites"]
    E --> F["Analyze chroma at luma-aligned sites"]
    F --> G["Pack and integrity-check ASH state<br/>history = nil<br/>temporalEvidence = nil"]
    G --> H["Decode spatial dispatches<br/>by route, phase, plane, and state"]
    H --> I["Reconstruct luma"]
    H --> J["Reconstruct Cb"]
    H --> K["Reconstruct Cr"]
    I --> L["Quantize and write destination NV12"]
    J --> L
    K --> L
    L --> M["Append frame to AVAssetWriter"]
~~~

The adapter wraps <code>ASHDeterministicUpscaleBackend</code>, which extracts the source planes with <code>ASHNV12FrameCodec</code>, calls <code>ASHSpatialReferencePipelineV2</code>, and writes the reconstructed planes back into the destination pixel buffer. The media pipeline appends that destination only after the frame completion object is finished.

## Availability and validation

The backend advertises itself as available only when all of the following are true:

- The source is progressive. A reported field count other than one, or any interlaced field-detail attachment, is rejected because the backend has no deinterlacing stage.
- The decoded source and requested destination satisfy the shared NV12 scaler contract.
- The source uses a supported 8-bit NV12 range and compatible 4:2:0 plane geometry.
- The requested target dimensions match a real <code>ASHSpatialRouteV2</code> result in both axes. Arbitrary dimensions are not rounded into a supported route.
- At frame-processing time, the source supplies an explicit progressive chroma location represented by the ASH reference.

The supported Core Video chroma-location values include center, left, top-left, top, bottom-left, and bottom. Missing or unknown metadata is an explicit processing error rather than an invitation to guess.

For an input extent \(W × H\):

- direct 2× produces \(2W × 2H\);
- direct 3:2 produces \((3W/2) × (3H/2)\), subject to the route’s exact integer geometry requirements.

The UI and backend catalog retain an explicitly selected unavailable method so the user can inspect the reason. Preparation fails with the same backend identity; it does not fall through to vImage, Metal, VideoToolbox, or another route.

## P05 configuration and provenance

The CPU adapter constructs the spatial engine with:

- <code>ASHSpatialRuntimeConfigurationV2.developmentP05</code>;
- <code>ASHSpatialDevelopmentParametersV2.p05DevelopmentOnly</code>;
- source-site analysis;
- source-aligned rational coordinates;
- mirror-reflect-101 boundaries;
- the checked-in P05 mapping and operator-bank schema identifiers and hashes;
- state input enabled.

The configuration describes itself as <code>development_only_not_release_locked</code>. That wording is important: these values make the preview reproducible against its checked-in sources, but they do not convert the P05 material into a later release-lock package.

The active product adapter intentionally uses a narrow, no-op <code>ASHTelemetryRecording</code> implementation. This avoids importing the older evidence, persistence, and release-admission telemetry system into the product path. Internal summaries can still describe state and operator histograms, parity recomputations, numerical fallbacks, source-aligned preservation, and sample counts, but the dashboard does not publish those ASH-internal details.

## Spatial state, not active temporal history

The P05 analyzer has types capable of accepting history and validated temporal evidence. The active CPU reference pipeline does **not** provide either input:

- luma analysis creates <code>ASHVideoAnalyzerV2Input</code> with <code>history: nil</code> and <code>validationTemporalEvidence: nil</code>;
- state packing calls <code>makeResult</code> with <code>history: nil</code> and <code>temporalEvidence: nil</code>;
- its analysis telemetry explicitly records <code>temporal_history_used = false</code>.

Therefore, current CPU behavior should be described as **deterministic ASH-guided spatial processing on each frame**, not as motion-compensated or history-driven temporal enhancement. A state bit or data structure named “temporal” does not establish that temporal evidence was supplied.

## Reconstruction behavior

The reference processes source sites in deterministic row-major loops, checks cancellation periodically, and validates ASH state integrity before dispatch construction. For each supported route it derives the finite set of spatial phases, constructs luma and chroma dispatch caches, and evaluates the selected spatial operators for the destination coordinates.

Luma and chroma are handled separately:

- luma analysis is performed at every luma source site;
- chroma measurements use the declared chroma siting to map luma coordinates into the subsampled Cb/Cr planes;
- Cb and Cr share dispatch geometry but are reconstructed as separate planes;
- range normalization and output quantization preserve the declared NV12 video/full-range contract;
- source attachments are copied to the destination pixel buffer before output publication.

Numerical fallback paths exist inside the reference implementation, but a backend failure is not converted into another product backend. Errors are wrapped as a contextual <code>MirmirError.backendProcessingFailed</code> with the frame index when available.

## Determinism and evidence

The test suite checks repeatability by preparing independent CPU adapters, running identical synthetic frames through each, and comparing the visible bytes of both NV12 planes. The matrix covers both video-range and full-range NV12. Tests also verify:

- direct 2× and direct 3:2 are available;
- an arbitrary target geometry is rejected with the documented scale-factor reason;
- a missing progressive chroma-location attachment fails explicitly;
- a short end-to-end clip completes using the deterministic CPU backend without Apple fallback.

These checks support a precise claim: **the tested CPU reference produces byte-identical output for repeated identical inputs under the same tested configuration**. They do not prove equivalence with the Metal preview or with future ASH configurations.

## Lifecycle and cancellation

The prepared CPU adapter owns a single ASH engine instance and resets its debug summary during initialization. Each frame:

1. checks Swift task cancellation;
2. validates source and destination buffers;
3. validates progressive chroma metadata;
4. copies attachments;
5. processes and writes the frame;
6. returns an immediate completion token.

The adapter’s <code>finish()</code> performs a final cancellation check but has no GPU resources to drain. The surrounding media session owns reader/writer cancellation, temporary-file cleanup, final output validation, and atomic publication.

## Current limitations

- Only progressive 8-bit NV12 is represented.
- HDR/P010 preservation and implicit tone mapping are not available.
- Only exact 2× and 3:2 routes are exposed.
- No deinterlacing is performed.
- Temporal history and temporal-evidence inputs are currently nil.
- The P05 configuration is development-only and not release-locked.
- The CPU reference can be significantly slower than accelerated routes.
- Repeatability evidence is scoped to the tested inputs, configuration, platform, and code revision.

## Source map

The implementation is centered in:

- [Mirmir/Upscaling/Deterministic/DeterministicCPUBackend.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/Deterministic/DeterministicCPUBackend.swift)
- [Mirmir/Upscaling/Deterministic/DeterministicReferenceSupport.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/Deterministic/DeterministicReferenceSupport.swift)
- [Mirmir/Modules/UpscalerEngine/ASH/ASHDeterministicUpscaleBackend.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Modules/UpscalerEngine/ASH/ASHDeterministicUpscaleBackend.swift)
- [Mirmir/Modules/UpscalerEngine/ASH/ASHSpatialReferencePipelineV2.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Modules/UpscalerEngine/ASH/ASHSpatialReferencePipelineV2.swift)
- [Mirmir/Modules/UpscalerEngine/ASH/ASHSpatialRuntimeConfigurationV2.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Modules/UpscalerEngine/ASH/ASHSpatialRuntimeConfigurationV2.swift)
- [MirmirTests/DeterministicCPUBackendTests.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/MirmirTests/DeterministicCPUBackendTests.swift)

See also [Deterministic ASH Metal Preview](Deterministic-ASH-Metal-Preview), [Testing and Verification](Testing-and-Verification), and the [Glossary](Glossary).
