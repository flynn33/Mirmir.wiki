# Apple-Native Backends

Mirmir includes eleven concrete processing choices implemented with Apple frameworks. They are independent peer backends behind Mirmir's catalog and media-session contracts. They are not ASH stages, do not use ASH policy to determine their pixels, and do not become “deterministic” merely because the surrounding job lifecycle is controlled.

For catalog-wide identity, selection, and no-fallback behavior, begin with [Backend Catalog and Selection](Backend-Catalog-and-Selection).

## Support matrix

| Method | Framework/path | Operation | Key active constraints | Automatic |
| --- | --- | --- | --- | :---: |
| VideoToolbox Super Resolution — Quality | VideoToolbox high-quality processor | ML spatial super resolution | macOS 26+, Apple-reported support, source at most 1920 × 1080, supported integer uniform factor, model may require explicit download | Yes |
| VideoToolbox Super Resolution — Low Latency | VideoToolbox low-latency processor | Lightweight ML spatial super resolution | macOS 26+, API-reported factors, dimensions, destination format, and configuration | Yes |
| VideoToolbox Smooth Motion + Spatial Upscale | VideoToolbox interpolation and spatial processing | 2× cadence plus 2× spatial scale | macOS 26+, exact 2× route, supported midpoint phase; first boundary uses disclosed pixel-transfer scale | No |
| MetalFX Spatial | MetalFX | GPU spatial texture scaling | MetalFX-capable device, `420v`, explicit BT.709 primaries/transfer/matrix, audited NV12 ↔ linear RGBA16Float bridge | Yes |
| MPS Lanczos | Metal Performance Shaders | Per-plane GPU Lanczos resampling | Progressive SDR 8-bit NV12 with explicit range and compatible Metal device | Yes |
| MPS Bilinear | Metal Performance Shaders | Per-plane GPU bilinear resampling | Same baseline as MPS Lanczos | No |
| Core Image Lanczos | Core Image | Filter/conversion resampling | Progressive SDR 8-bit NV12 with explicit range; not a code-value-preserving claim | Yes |
| Core Image Bicubic | Core Image | Filter/conversion resampling | Same baseline as Core Image Lanczos | No |
| Accelerate/vImage High Quality | Accelerate/vImage | CPU plane resampling with high-quality flag | Progressive SDR 8-bit NV12, explicit full/video range | Yes |
| Accelerate/vImage Standard | Accelerate/vImage | CPU plane resampling without high-quality flag | Same baseline as vImage High Quality | No |
| VideoToolbox Pixel Transfer | VideoToolbox pixel-transfer session | System pixel conversion and scaling | Progressive SDR 8-bit NV12 with explicit range and supported session configuration | Yes |

Availability is evaluated for the exact source and requested target. The table summarizes the active contracts; it is not a promise that every factor or dimension is supported.

## Shared NV12 and media constraints

The Apple adapters receive video through the same job-level AVFoundation reader/writer pipeline, but their pixel algorithms differ. Most begin with the common NV12 validation layer:

- Source and target dimensions must be positive and integral.
- 4:2:0 destination width and height must be even.
- Source must be progressive.
- Current paths require 8-bit SDR; P010/10-bit HDR is unavailable and is not silently tone-mapped.
- Source dynamic range and full/video range must be known.
- Explicit clean-aperture rescaling is unavailable.
- Pixel aspect ratio must be square.
- Supported source buffers are full-range `420f` or video-range `420v`, subject to narrower method restrictions.

Supported color metadata is copied to destination-buffer attachments where present: color primaries, transfer function, YCbCr matrix, top/bottom chroma location, gamma, ICC/CG color-space information, and pixel aspect ratio. The writer settings separately specify primaries, transfer function, and YCbCr matrix. That propagation does not make two processing algorithms colorimetrically identical.

## VideoToolbox Super Resolution — Quality

The quality route is Apple's machine-learning super-resolution path. Its active availability probe requires macOS 26 or later and asks the current VideoToolbox API whether the source, target, factors, revision/configuration, and model state are supported. The active probe enforces a maximum source raster of 1920 × 1080 and requires one integer, uniform scale factor included in the runtime's reported supported set.

Availability can return `modelDownloadRequired(progress:)`. In that state:

- The route remains visible and selectable.
- Processing remains disabled because the route is not yet runnable.
- Mirmir exposes an explicit model-download action.
- Progress is reported when Apple supplies it.
- Completion triggers a fresh catalog evaluation.
- Automatic skips the route until it reports `available`.

The download is performed through Apple's backend API; Mirmir does not host or select a substitute model. Download failure leaves the method unavailable and does not fall back to a lower method.

During preparation, the adapter creates the high-quality VideoToolbox processor/session and destination pool needed by that job. The runtime maintains sequential previous-source/previous-output state as required by the Apple API. That framework-owned behavior should not be described as ASH temporal analysis.

## VideoToolbox Super Resolution — Low Latency

The low-latency route is a separate Apple machine-learning adapter, not a quality-mode switch on the high-quality prepared backend. It requires macOS 26 or later and validates the factors, source/destination dimensions, supported pixel formats, and current processor configuration exposed by the SDK/runtime.

It is eligible for Automatic immediately after the quality route. It has no right to impersonate the quality route: its descriptor, operation, availability reason, preparation, and progress identity remain `videoToolboxSuperResolutionLowLatency`.

As a concrete but non-universal example, the verified macOS 26.6 host reported Quality at 4× only and Low Latency at 2× and 4× for the validated 320 × 180 SDR/NV12 case. Mirmir's normal 2× target therefore made Low Latency available while Quality required an explicit, warned target change to 4×; Quality could then require Apple's model download. Runtime-reported factors remain authoritative on every Mac.

## VideoToolbox Smooth Motion + Spatial Upscale

Smooth Motion is a combined temporal and spatial effect:

- Exact 2× spatial scaling.
- Two output positions per normal source-frame interval: a synthesized midpoint and the current source position.
- Normal playback duration and audio timing retained.
- A disclosed VideoToolbox pixel-transfer boundary scale for the initial reference frame, where no prior frame exists.

The temporal prepared-backend protocol can produce multiple output pixel buffers with presentation timestamps for one source sample. The first source frame establishes the boundary output. Subsequent pairs produce midpoint and current outputs. Every output is returned by `processTemporal`; the current `finish()` contract only releases retained temporal/session resources and cannot append a tail frame.

Because this changes cadence and motion rendering, Smooth Motion is explicit-only and excluded from Automatic. It should not be presented as a generally interchangeable spatial scaler.

## MetalFX Spatial

MetalFX Spatial bridges video buffers to Apple's spatial texture scaler. It has the narrowest color contract among the general Apple spatial methods:

- A MetalFX-capable device.
- Video-range `420v` input.
- Explicit BT.709 primaries.
- Explicit BT.709 transfer function.
- Explicit BT.709 YCbCr matrix.

The adapter uses an audited NV12-to-linear-RGBA16Float conversion, runs MetalFX in linear texture space, and converts back to destination NV12. This is not a direct Y/Cb/Cr code-value scaler. The conversion bridge and required color facts are part of its disclosed behavior.

MetalFX availability also verifies that the device and texture configuration support the requested operation. If any requirement is absent, it reports an exact unavailability reason rather than routing to MPS or pixel transfer.

## Metal Performance Shaders

MPS Lanczos and MPS Bilinear are separate descriptors backed by a shared implementation with distinct resampling modes. The active path:

- Creates Metal textures over the source and destination pixel-buffer planes.
- Treats luma as `R8Unorm` and interleaved chroma as `RG8Unorm`.
- Applies the chosen MPS scaling operation per plane.
- Uses the job's Metal command queue and texture cache.
- Preserves the selected backend ID through completion and errors.

Lanczos is Automatic-eligible; Bilinear is explicit-only. Automatic choosing Lanczos does not authorize a switch to Bilinear if Lanczos preparation or command execution fails.

Per-plane scaling avoids an RGB filter conversion, but it should still be documented as Apple MPS resampling rather than deterministic ASH reconstruction.

## Core Image

Core Image Lanczos and Bicubic are separate filter paths over the supported NV12 contract. They use Core Image conversion/filter machinery for resampling and write the processed planes/buffers into the job's destination format.

The important product disclosure is that Core Image is a filter conversion/resampling route, **not a code-value-preservation guarantee**. Color-management and filter behavior are governed by the active Core Image implementation and supplied color context.

Lanczos is Automatic-eligible; Bicubic is explicit-only. A filter failure remains a Core Image backend failure.

## Accelerate/vImage

The vImage adapters perform CPU resampling under explicit full- or video-range NV12 contracts. High Quality enables vImage's high-quality resampling flag; Standard omits it. They are otherwise separate catalog identities built by the same backend family.

vImage High Quality is the final CPU resampling preference in Automatic before VideoToolbox Pixel Transfer. Standard is explicit-only. These paths can be valuable when GPU or newer VideoToolbox choices are unavailable, but their availability still requires supported progressive SDR 8-bit input and valid geometry.

## VideoToolbox Pixel Transfer

The pixel-transfer backend creates and configures a `VTPixelTransferSession` for supported scaling and conversion. It is the last method in Automatic's fixed order and is also directly selectable.

This route is a disclosed system pixel-transfer operation. It is not the high-quality or low-latency ML super-resolution processor, even though all three live under VideoToolbox. Likewise, its use as the first-frame boundary operation inside Smooth Motion does not turn a Smooth Motion job into a pixel-transfer job.

## Apple methods and Automatic

Automatic considers exactly seven Apple spatial methods, in order:

1. VideoToolbox Super Resolution — Quality
2. VideoToolbox Super Resolution — Low Latency
3. MetalFX Spatial
4. MPS Lanczos
5. Core Image Lanczos
6. Accelerate/vImage High Quality
7. VideoToolbox Pixel Transfer

Only `available` entries qualify. Automatic does not download models, choose Smooth Motion, choose either deterministic preview, or select the Bilinear/Bicubic/Standard variants. Once it resolves one backend, any later preparation or processing failure stops the job rather than advancing to the next choice.

## Choosing a method

Use these distinctions rather than treating the list as a simple quality ladder:

- Choose **Quality Super Resolution** for a compatible Apple ML route when its model and runtime support are available.
- Choose **Low Latency Super Resolution** when its separate API contract better matches the source/target or operational goal.
- Choose **Smooth Motion** only when increased cadence plus exact 2× spatial scaling is intended.
- Choose **MetalFX** for its GPU spatial texture algorithm when the strict BT.709/video-range bridge contract is satisfied.
- Choose **MPS** for direct Apple GPU resampling modes.
- Choose **Core Image** when filter/conversion resampling is acceptable.
- Choose **vImage** for explicit CPU resampling.
- Choose **Pixel Transfer** for the system pixel-transfer scaler.

For an auditable ASH route with fixed supported geometry, consult [Deterministic ASH CPU Reference](Deterministic-ASH-CPU-Reference) and [Deterministic ASH Metal Preview](Deterministic-ASH-Metal-Preview).

## Source map

- [PRODUCT_SUPPORT.md](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/PRODUCT_SUPPORT.md), lines 5–37.
- [Mirmir/Domain/BackendDescriptor.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Domain/BackendDescriptor.swift), lines 23–146.
- [Mirmir/Platform/RuntimeEnvironment.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Platform/RuntimeEnvironment.swift), lines 45–427.
- [Mirmir/Upscaling/Backends/NV12ScalerSupport.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/Backends/NV12ScalerSupport.swift), lines 17–159.
- [Mirmir/Upscaling/Backends/VTHighQualitySuperResolutionScaler.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/Backends/VTHighQualitySuperResolutionScaler.swift), lines 6–194.
- [Mirmir/Upscaling/Backends/VTLowLatencySuperResolutionScaler.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/Backends/VTLowLatencySuperResolutionScaler.swift), lines 6–128.
- [Mirmir/Upscaling/Backends/VTInterpolationSpatialScaler.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/Backends/VTInterpolationSpatialScaler.swift), lines 6–195.
- [Mirmir/Upscaling/Backends/MetalFXScaler.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/Backends/MetalFXScaler.swift), lines 36–211.
- [Mirmir/Upscaling/Backends/MPSScaler.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/Backends/MPSScaler.swift), lines 6–150.
- [Mirmir/Upscaling/Backends/CoreImageScaler.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/Backends/CoreImageScaler.swift), lines 6–150.
- [Mirmir/Upscaling/Backends/VImageScaler.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/Backends/VImageScaler.swift).
- [Mirmir/Upscaling/Backends/VTPixelTransferScaler.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/Backends/VTPixelTransferScaler.swift), lines 5–98.
- [Mirmir/Upscaling/AutomaticBackendSelector.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/AutomaticBackendSelector.swift), lines 1–18.

Next: [Backend Catalog and Selection](Backend-Catalog-and-Selection) · [Media Format Support](Media-Format-Support) · [AVFoundation Media Pipeline](AVFoundation-Media-Pipeline)
