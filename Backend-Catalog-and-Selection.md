# Backend Catalog and Selection

Mirmir exposes processing methods as explicit, inspectable backend choices. The catalog answers three separate questions:

1. Which methods were compiled into this build?
2. Can each method process this exact source and target on this Mac?
3. Which exact prepared adapter will run the job?

The answers are never inferred from a broad label such as “GPU” or “best.” Availability is recomputed from the selected video, requested raster, operating system, SDK/API support, device capabilities, pixel format, dynamic range, and model state.

## Catalog model

`BackendDescriptor.all` declares 14 user-visible entries: 13 concrete backends and the Automatic selection policy. Each descriptor carries a stable ID, title, summary, group, operation class, and Automatic-eligibility flag.

| Group | Method | Operation class | Automatic eligible |
| --- | --- | --- | :---: |
| Mirmir | Mirmir Deterministic — CPU Reference (Preview) | Deterministic reference | No |
| Mirmir | Mirmir Deterministic — Metal Accelerated (Preview) | Deterministic GPU | No |
| Apple Super Resolution | VideoToolbox Super Resolution — Quality | Machine-learning super resolution | Yes |
| Apple Super Resolution | VideoToolbox Super Resolution — Low Latency | Machine-learning super resolution | Yes |
| Smooth Motion + Upscale | VideoToolbox Smooth Motion + Spatial Upscale | Combined temporal and spatial effect | No |
| Apple GPU and Filter Scaling | MetalFX Spatial | GPU spatial scaling | Yes |
| Apple GPU and Filter Scaling | MPS Lanczos | GPU resampling | Yes |
| Apple GPU and Filter Scaling | MPS Bilinear | GPU resampling | No |
| Apple GPU and Filter Scaling | Core Image Lanczos | Image-filter resampling | Yes |
| Apple GPU and Filter Scaling | Core Image Bicubic | Image-filter resampling | No |
| Apple CPU and System Scaling | Accelerate/vImage High Quality | CPU resampling | Yes |
| Apple CPU and System Scaling | Accelerate/vImage Standard | CPU resampling | No |
| Apple CPU and System Scaling | VideoToolbox Pixel Transfer | System pixel transfer | Yes |
| Automatic | Automatic | Selection policy | Not applicable |

These are distinct algorithms and framework paths. An Apple method is not an ASH mode, and ASH is not a preprocessing or postprocessing stage around Apple scaling. The common catalog and media pipeline normalize lifecycle and disclosure—not algorithmic behavior.

## Availability states

Every descriptor is shown with one of three states:

| State | Selectable | Runnable | Meaning |
| --- | :---: | :---: | --- |
| `available` | Yes | Yes | The adapter reports that the exact source, target, and current runtime are supported. |
| `modelDownloadRequired(progress:)` | Yes | No | Apple reports a required model is not ready. The user may explicitly start the supported model-download action. |
| `unavailable(reason:)` | Yes, for inspection or explicit intent | No | A typed reason explains why this combination cannot run. Method rows remain selectable unless a job is processing. |

Unavailable reasons cover:

- Operating system too old.
- Required SDK adapter or symbol not compiled.
- Apple API reports the configuration unsupported.
- No compatible Metal device.
- Unsupported source or target dimensions.
- Unsupported scale factor.
- Unsupported pixel format or bit depth.
- HDR preservation unavailable.
- Apple model unavailable.
- Deterministic assets incomplete.
- Processing adapter not implemented.
- No compatible Automatic backend.

The UI presents the reason's user-facing description. Unavailability is not treated as permission to try a different implementation under the same method name.

## Snapshot construction

`UpscaleBackendCatalog` is an actor. Its live initializer maps each concrete descriptor to an adapter factory in this order:

- vImage
- MPS
- Core Image
- VideoToolbox pixel transfer
- MetalFX
- VideoToolbox high-quality super resolution
- VideoToolbox low-latency super resolution
- VideoToolbox interpolation with spatial scaling
- Deterministic CPU
- Deterministic Metal

The factory order is only adapter registration; it is not Automatic's preference order. If no active adapter recognizes a descriptor, `PlannedBackend` makes that entry unavailable even when a native capability probe appears promising. It never pretends an unimplemented processing adapter can run.

For a source and target, `snapshot` probes concrete backends concurrently with a task group, preserves descriptor display order in the resulting entries, and separately computes Automatic's proposal. A snapshot is contextual. Changing source, target, or relevant runtime state requires a new snapshot.

## Resolution and preparation

```mermaid
flowchart TD
  I["Source facts + exact target + runtime"] --> S["Catalog snapshot<br/>probe 13 concrete backends"]
  S --> Q{"Requested Automatic?"}
  Q -->|Yes| O["Fixed seven-backend order<br/>first Available only"]
  O --> N{"Candidate found?"}
  N -->|No| U["Unavailable:<br/>no compatible automatic backend"]
  N -->|Yes| A["Resolved actual backend"]
  Q -->|No| X["Keep exact requested backend ID"]
  X --> V{"Availability"}
  V -->|Available| A
  V -->|"Model download required"| D["Offer explicit Apple model download<br/>do not process yet"]
  V -->|Unavailable| R["Show exact reason<br/>do not substitute"]
  A --> P["Prepare per-job adapter"]
  P --> G{"Prepared ID matches<br/>resolved ID?"}
  G -->|Yes| M["Run media session"]
  G -->|No| F["Fail job; no fallback"]
```

An explicit request resolves to its own ID even when unavailable. This is important: resolution does not silently rewrite an explicit choice. The coordinator then requires the availability to be exactly `available` before preparation.

Preparation is job-specific. It can allocate a pixel-buffer pool, VideoToolbox session, Metal device/queue/cache, Metal pipelines, LUT buffers, or other state needed by one job. When preparation completes, the coordinator compares `prepared.actualBackendID` with the resolved ID. A mismatch causes the adapter to be finished and the job to fail with a disclosure that processing stopped instead of falling back.

## Automatic policy

Automatic is a fixed, transparent spatial-only policy. It selects the first backend whose availability is exactly `available` in this order:

1. VideoToolbox Super Resolution — Quality
2. VideoToolbox Super Resolution — Low Latency
3. MetalFX Spatial
4. MPS Lanczos
5. Core Image Lanczos
6. Accelerate/vImage High Quality
7. VideoToolbox Pixel Transfer

Automatic excludes:

- Both Mirmir Deterministic previews, because they are explicit supported-route choices rather than general fallback scalers.
- VideoToolbox Smooth Motion + Spatial Upscale, because it changes cadence and is a distinct temporal effect.
- MPS Bilinear, Core Image Bicubic, and vImage Standard, because the policy intentionally prefers the corresponding higher-quality choices.

`modelDownloadRequired` is not equivalent to `available`, so Automatic skips a quality route whose model is not ready. It does not initiate a download without user action. If none of the seven candidates is available, Automatic itself is unavailable with “No implemented spatial backend can process this source and target.”

Automatic selection ends before backend preparation. If the selected adapter later fails to prepare or process, the job fails; Automatic does not continue down the list mid-job. This preserves truthful progress reporting and reproducibility.

## Common input contract

Most active spatial adapters use the common NV12 support layer. Its baseline checks include:

- Positive integral source and target raster dimensions.
- Positive even target dimensions for 4:2:0 output.
- Progressive video.
- SDR rather than HDR or unknown dynamic range.
- 8-bit input when bit depth is reported.
- No explicit clean-aperture rescaling requirement.
- Square pixel aspect ratio.
- Known and compatible full/video range.
- Supported 8-bit NV12 pixel formats: `420f` or `420v`, with adapter-specific restrictions.

The support layer also builds pixel-buffer attributes and propagates supported attachments, including primaries, transfer function, YCbCr matrix, chroma location, gamma/ICC/color-space information, and pixel aspect ratio. A method may impose narrower constraints after the common checks; MetalFX, for example, requires video-range NV12 and explicit BT.709 color facts.

## Exact-method contract

For an explicit method selection, the following are invariants:

- Requested ID remains visible in settings and errors.
- Actual ID is disclosed in preparation and progress.
- Model download, if applicable, is an explicit pre-processing action.
- Preparation must return the same ID.
- Processing failure is attributed to that ID.
- Neither CPU nor pixel-transfer scaling is used as an undisclosed substitute.
- Cancellation or failure discards the temporary movie rather than publishing a partial result.

Some implementations legitimately use framework operations at a documented boundary. The Smooth Motion method, for example, uses VideoToolbox pixel transfer to create its first reference boundary frame. That operation is part of the disclosed Smooth Motion adapter and does not change its backend identity.

## Availability is not quality ranking

The catalog's availability result states compatibility, not a universal quality score. Methods differ materially:

- Machine-learning super resolution versus deterministic reconstruction.
- Temporal interpolation versus spatial-only scaling.
- Linear-light RGB texture scaling versus per-plane YCbCr resampling.
- GPU versus CPU execution.
- Filter conversion versus code-value-oriented paths.
- Fixed ASH routes versus broader framework-defined geometry.

Users should choose based on operation class and constraints, not assume that every available method is interchangeable. See [Apple-Native Backends](Apple-Native-Backends), [Deterministic ASH CPU Reference](Deterministic-ASH-CPU-Reference), and [Deterministic ASH Metal Preview](Deterministic-ASH-Metal-Preview).

## Source map

- [Mirmir/Domain/UpscaleBackendID.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Domain/UpscaleBackendID.swift), lines 1–15.
- [Mirmir/Domain/BackendDescriptor.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Domain/BackendDescriptor.swift), lines 1–146.
- [Mirmir/Domain/BackendAvailability.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Domain/BackendAvailability.swift), lines 3–84.
- [Mirmir/Upscaling/AutomaticBackendSelector.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/AutomaticBackendSelector.swift), lines 1–18.
- [Mirmir/Upscaling/UpscaleBackendCatalog.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/UpscaleBackendCatalog.swift), lines 14–253.
- [Mirmir/Upscaling/UpscaleCoordinator.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/UpscaleCoordinator.swift), lines 45–158.
- [Mirmir/Upscaling/FrameUpscaler.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/FrameUpscaler.swift), lines 40–117.
- [Mirmir/Upscaling/Backends/NV12ScalerSupport.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/Backends/NV12ScalerSupport.swift), lines 17–159.
- [PRODUCT_SUPPORT.md](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/PRODUCT_SUPPORT.md), lines 3–37.

Next: [Apple-Native Backends](Apple-Native-Backends) · [Architecture Overview](Architecture-Overview) · [Media Format Support](Media-Format-Support)
