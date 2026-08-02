# Glossary

This glossary defines terms as they are used by the active Mirmir product and this wiki. A familiar industry term may have a deliberately narrower meaning here.

**Jump to:** [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [R](#r) · [S](#s) · [T](#t) · [V](#v) · [W](#w)

## A

### Actual backend ID

The concrete <code>UpscaleBackendID</code> reported by preparation, progress, and the final result. It is the authoritative route identity during processing. For an explicit selection it must match the requested backend. For Automatic, it identifies the concrete method resolved by policy.

### Affine state

An ASH state transformed according to a decoded message/candidate relationship for spatial operator selection. The P05 reference can record parity recomputation or fallback information associated with this transformation.

### Apple-managed model

A configuration model required by some VideoToolbox quality-super-resolution configurations. Mirmir can request acquisition after an explicit user action, but macOS/VideoToolbox manages the actual download and status. It is not an ASH asset bundled by Mirmir.

### Apple-native backend

A selectable backend implemented through an Apple framework, such as VideoToolbox, MetalFX, Metal Performance Shaders, Core Image, Accelerate/vImage, or pixel transfer. These are explicit alternatives alongside Mirmir’s ASH CPU and Metal routes; they are not secretly governed by the ASH reference backend.

### App Sandbox

The macOS process restriction enabled for Mirmir. The active entitlements allow user-selected read/write file access, not unrestricted filesystem access.

### ASH

**Adinkra-Stabilized Hypercube Model**, the finite-state mathematical and computational framework used by Mirmir’s deterministic CPU reference and Metal preview routes. Legal use of the bundled ASH material is controlled by <code>ASH-Model-LICENSE.txt</code>.

### ASH state

A compact integrity-checked state produced from analyzed media measurements and used to select spatial dispatch behavior. State input is enabled in current deterministic routes. This must not be confused with active temporal history: the CPU reference currently passes history and temporal evidence as nil.

### Atomic output

A result written first to a hidden temporary sibling file, validated, and only then moved or replaced at the final destination. Unpublished partial files are discarded on failure or cancellation.

### Automatic

A user-selectable routing policy that resolves to the first available concrete backend in a fixed order. Automatic is the only selection intended to choose another backend; explicit backend selections never silently fall back.

## B

### Backend

An implementation of Mirmir’s frame-upscaling contract with a stable ID, availability check, preparation step, frame processor, and finish lifecycle.

### Backend availability

The current result of checking a method against source facts, target geometry, OS/hardware capabilities, and model status. States include available, model download required, and unavailable with an actionable reason.

### Backend catalog

The actor that registers concrete backend implementations, probes their availability, applies Automatic policy, and prepares the selected adapter.

### Bit parity

Exact byte-for-byte equality between two outputs. CPU repeatability and Metal repeatability are tested separately. Mirmir does **not** claim CPU/Metal bit parity.

### Build number

The bundle’s <code>CFBundleVersion</code>, sourced from Xcode <code>CURRENT_PROJECT_VERSION</code>. At the 2026-08-02 snapshot it is **2**. It is distinct from marketing version 1.2.0.

## C

### Chroma

Color-difference information. NV12 stores interleaved Cb and Cr samples in its second plane at 4:2:0 subsampling.

### Chroma siting

The declared spatial location of chroma samples relative to luma samples. Deterministic routes require an explicit supported progressive Core Video chroma-location attachment and preserve one interpretation through a prepared job.

### Clean aperture

Metadata identifying a visible sub-rectangle inside an encoded raster. Current Mirmir adapters do not perform explicit clean-aperture rescaling, so a source that requires it is unavailable rather than silently cropped or reinterpreted.

### Codec

The compressed video representation inside a media container. Input codec acceptance depends on AVFoundation decoding on the current Mac; output choices are HEVC, H.264, and Apple ProRes 422.

### Code range

The numeric interpretation of 8-bit NV12 values: video range or full range. A prepared deterministic Metal runtime locks to the first observed range and rejects a mid-stream change.

### Command buffer

A Metal submission containing ordered GPU work. The P05 Metal preview encodes analysis, state packing, dispatch decode, reconstruction, and compact reduction stages into a frame command buffer.

### Container

The file structure carrying video, audio, timing, and metadata. Mirmir writes QuickTime Movie (`.mov`) output; the container name alone does not establish that an embedded input codec or profile is decodable.

### Core Video attachment

Metadata associated with a <code>CVPixelBuffer</code>, such as color primaries, transfer function, YCbCr matrix, and chroma location. Mirmir copies supported attachments from source to destination.

### CPU reference

The readable P05 deterministic spatial implementation identified as <code>mirmirDeterministicCPU</code>. It is a behavioral reference for the current configuration, not a statement that temporal history is active or that Metal must match every byte.

## D

### Display size

The presentation bounds after pixel aspect ratio, clean aperture, and the preferred transform are considered. It can differ from encoded raster dimensions and is used to describe visible orientation rather than to define backend target geometry.

### Dashboard telemetry

Live process-scoped CPU, memory, and disk-I/O measurements plus application job/route state. It is not analytics and is not a system-wide performance monitor.

### Deterministic

Repeatable under the same tested implementation, configuration, input, and relevant execution environment. The word does not imply release lock, legal permission, temporal processing, or cross-backend bit parity.

### Direct 2×

An ASH spatial route producing exactly twice the source extent in both axes.

### Direct 3:2

An ASH spatial route producing exactly three halves of the source extent in both axes, where the route geometry is exactly representable.

### Disk I/O rate

The delta of Mirmir’s cumulative process read or write byte counter divided by the elapsed monotonic sample interval. It is not media bitrate or whole-device throughput.

### Dispatch

The spatial operator decision associated with an ASH state, plane role, route phase, and context. CPU constructs dispatch caches; Metal decodes dispatch records from state and the in-memory LUT.

## E

### Encoded raster

The stored video pixel width and height reported by the format description. Target dimensions and backend geometry are based on this raster; the preferred transform is retained separately so portrait presentation remains correct.

### Explicit backend

A concrete method chosen by the user. If it is unavailable or fails, the job reports that condition under the same backend identity rather than substituting another route.

### Explicit Metal route

One of the backends whose frame-processing implementation intentionally uses Metal: Mirmir Deterministic Metal, MetalFX Spatial, MPS Lanczos, or MPS Bilinear. The Dashboard reports this route state without claiming a GPU-utilization percentage.

## F

### Fallback

Substitution of one processing method for another. Explicit Mirmir selections prohibit silent fallback. Automatic is a visible policy choice and reports its concrete resolution.

### Frame completion

An ASH Metal runtime object that contains the compact frame summary and a reusable-resource-ring lease after GPU completion. In the current product adapter, `finishAfterAppend()` is called before the processing method returns, so the lease is released before AVFoundation appends the destination frame; the method name must not be read as proof of an append-coupled lifetime.

### Full range

An NV12 code-range interpretation using the full representable range for luma/chroma codes, as distinct from video range. Both ranges are covered by current deterministic repeatability tests.

## G

### GPU Route

A Dashboard status card describing explicit Metal method state: unavailable, ready, idle, preparing, active, or selected during concurrent audio. It is intentionally **not** GPU utilization.

### GPU utilization

A measurement of GPU workload/occupancy over time. Mirmir’s current Dashboard does not measure or display it.

## H

### Hardened Runtime

A macOS code-signing/runtime security feature enabled in Mirmir’s application build settings. Its presence in settings does not prove that an arbitrary distributed artifact was signed and notarized correctly.

### History

Prior-frame analyzer state that an ASH analyzer type can accept. The active CPU spatial reference currently provides <code>history: nil</code>; documentation must not infer temporal history from the existence of the type.

### HDR

High dynamic range media. The current product has no end-to-end HDR/P010 preservation path and rejects unsupported routes rather than silently tone-mapping.

## I

### Immutable LUT buffer

A prepared Metal buffer containing serialized development lookup data that kernels read but do not mutate. “Immutable” describes runtime usage; it does not mean P06 release-locked.

### In-memory runtime

The Metal preview’s process of generating its P05 serialized LUT/ABI during preparation from checked-in definitions, rather than loading a claimed P06 release artifact.

### Interlaced

Video represented with fields rather than progressive frames. Mirmir’s deterministic routes have no deinterlacing stage and reject interlaced field metadata.

## J

### Job

One source-to-output upscale request. The current product supports one active job and no background queue of multiple waiting jobs.

## L

### Luma

The Y (brightness) plane of NV12. The deterministic pipelines analyze source luma sites and reconstruct a destination luma plane separately from chroma.

### LUT

Lookup table. In the Metal preview, the LUT maps route/phase, plane role, context, and valid state information into serialized candidates, weights, and operator parameters used by GPU dispatch decode and reconstruction.

## M

### Marketing version

The user-facing three-component version, currently **1.2.0**, stored canonically in <code>VERSION</code> and synchronized with every Xcode <code>MARKETING_VERSION</code>.

### Metal preview

The explicit <code>mirmirDeterministicMetal</code> P05 development route, implementation version <code>ash-p05-metal-v3-preview</code>. It is accelerated and repeatability-tested but not P06 release-locked and not claimed bit-identical to CPU.

### Metal resource ring

A bounded pool of up to three reusable per-frame buffer slots used by the deterministic Metal runtime. Leasing and release are cancellation-aware and generation-checked.

### Mirmir CPU

The Dashboard’s percentage of Mirmir process CPU time over the last sample interval. It follows the Activity Monitor style and may exceed 100% on multicore work.

## N

### No-op telemetry recorder

The narrow <code>ASHTelemetryRecording</code> implementation used by active deterministic product adapters. Its methods intentionally do nothing, avoiding import of legacy evidence/persistence systems into this path.

### Notarization

Apple’s service for scanning and issuing a ticket for signed software. Mirmir’s release workflow leaves notarization manual; a passing test or synchronized version is not notarization.

### NV12

An 8-bit bi-planar YCbCr 4:2:0 pixel format: full-resolution luma in plane 0 and interleaved, subsampled CbCr in plane 1. Current deterministic CPU and Metal routes operate on video-range and full-range NV12.

## O

### Operator

A spatial reconstruction behavior selected from ASH state and phase. The P05 pipeline can choose primary and secondary candidates with weights and limiter/detail parameters.

### Output validation

The post-write checks that require a nonempty readable/playable movie, positive duration, expected video dimensions, required audio, and readable boundary samples before publication.

## P

### P05

The current development configuration used by the deterministic CPU reference and Metal preview. Its runtime status is explicitly development-only/not release-locked.

### P06

The later release-lock package/status referenced by project boundaries. It is not present or claimed by the active P05 Metal preview. An in-memory serialized P05 ABI is not P06.

### Physical footprint

The Darwin process-accounting memory value <code>ri_phys_footprint</code>. It is the primary Dashboard memory figure and differs from resident size.

### Pixel buffer

A <code>CVPixelBuffer</code> carrying decoded or reconstructed frame planes and attachments.

### Pixel aspect ratio

The horizontal-to-vertical spacing relationship of encoded pixels. Current supported processing requires square pixels; Mirmir does not silently rescale non-square-pixel sources.

### Prepared backend

A job-specific adapter created after availability resolution. It owns configuration and resources, processes frames, reports its actual identity, and is finished at job termination.

### Presentation timestamp (PTS)

The media-timeline time assigned to a frame or sample. Spatial processing preserves source PTS values; Smooth Motion inserts midpoint PTS values, and all emitted output timestamps must remain strictly increasing.

### Process telemetry

Measurements scoped to the Mirmir process via <code>proc_pid_rusage</code>. It excludes system-wide totals.

### Progressive

Frame-based scan representation with one field and no interlaced field detail. Required by current deterministic routes.

## R

### Release lock

A qualified technical artifact/configuration state with controlled provenance and admission evidence. The current P05 deterministic routes must not be described as P06 release-locked.

### Resident memory

The current <code>ri_resident_size</code> reported for Mirmir. It is shown as secondary context beside physical footprint and is not total installed memory.

### Route

The exact scale/execution path selected for processing. Spatial routes define geometry (2× or 3:2); backend routes define implementations (CPU, Metal, VideoToolbox, and so on).

## S

### Security-scoped access

The macOS mechanism used by a sandboxed app to access a user-selected URL. Mirmir starts access when required and stops a successful access exactly once.

### Silent fallback

Changing a user’s explicit method without disclosure. Mirmir prohibits this; unavailable or failed explicit methods remain explicit.

### Spatial processing

Enhancement based on pixels and state within the current frame. The active CPU P05 reference is accurately described as spatial because its history and temporal-evidence inputs are nil.

### Source-aligned rational coordinates

The current P05 coordinate policy used to map exact output phases back to source locations while preserving source-aligned samples where defined.

## T

### Temporal evidence

Validated motion/temporal information an analyzer can consume. The active CPU reference currently provides <code>temporalEvidence: nil</code>.

### Temporary output

The hidden <code>.mirmir-&lt;UUID&gt;.partial.mov</code> file written beside the final destination. It is validated before atomic move/replace and deleted if unpublished.

### Telemetry baseline

The previous successful process-counter sample required to calculate rates. After startup, sampling failure, or counter reset, a new baseline is established before CPU and I/O rates appear.

## V

### Video range

The standard limited-range interpretation of 8-bit YCbCr codes. Current deterministic tests cover it alongside full range.

### VideoToolbox Super Resolution

An Apple-native explicit backend family. Quality mode may require a system-managed model download; low-latency mode has a separate availability contract.

### Variable frame rate (VFR)

Video whose frame intervals are not all equal. Mirmir preserves source presentation timestamps for spatial processing rather than rebuilding them from a nominal frame rate.

### Version label

One of <code>release</code>, <code>feature-release</code>, or <code>patch/hotfix</code> applied to a same-repository pull request to calculate its target marketing version.

## W

### Wiki snapshot

A dated documentation statement tied to observed source and verification evidence. The test snapshot in this wiki is dated 2026-08-02 and should be updated after substantive reruns.

## Related pages

- [Deterministic ASH CPU Reference](Deterministic-ASH-CPU-Reference)
- [Deterministic ASH Metal Preview](Deterministic-ASH-Metal-Preview)
- [Dashboard Telemetry](Dashboard-Telemetry)
- [Security and Privacy](Security-and-Privacy)
- [Testing and Verification](Testing-and-Verification)
- [Versioning and Release Workflow](Versioning-and-Release-Workflow)
- [Legal, Licensing, and Notices](Legal-Licensing-and-Notices)
