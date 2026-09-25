# Apple-Native Backends

Apple-native routes are explicit alternatives to Mirmir Deterministic. They
retain their own narrower media contracts and do not inherit P06 HDR, alpha,
deinterlacing, temporal-history, or fixed-point-parity guarantees.

| Backend | Requirements and behavior |
| --- | --- |
| VideoToolbox Super Resolution — Quality | macOS 26+, dimensions/factors reported by the current API, and system model ready. |
| VideoToolbox Super Resolution — Low Latency | macOS 26+ and only dimensions, factors, and formats accepted by the API. |
| VideoToolbox Smooth Motion + Spatial Upscale | macOS 26+, 2× spatial scale, API-supported midpoint phase, and source geometry admitted by `VTLowLatencyFrameInterpolationConfiguration` for the Mac. The reported source-frame limits are independent of display resolution. The route produces 2× cadence without changing normal playback duration; the first reference uses a disclosed pixel-transfer boundary scale. |
| MetalFX Spatial | MetalFX-capable GPU, video-range 8-bit NV12, explicit BT.709 primaries/transfer/matrix, and the audited NV12 to linear RGBA16Float bridge. |
| MPS Lanczos / Bilinear | Progressive SDR 8-bit NV12 with explicit range. |
| Core Image Lanczos / Bicubic | Progressive SDR 8-bit NV12 with explicit range; this is conversion/resampling, not code-value preservation. |
| Accelerate/vImage High Quality / Standard | Progressive SDR 8-bit NV12 with explicit video/full range. |
| VideoToolbox Pixel Transfer | Progressive SDR 8-bit NV12 with explicit range. |

## Model acquisition

When VideoToolbox reports that its Quality model is required, Mirmir exposes
that state. It does not treat the route as Available or start a download as a
side effect of Automatic selection.

## Failure behavior

Every explicit Apple route remains under its own identity. A preparation,
pixel-buffer, API, writer, or verification failure stops that job; Mirmir does
not silently rerun it through a deterministic or different Apple backend.

See [Backend Catalog and Selection](Backend-Catalog-and-Selection) and
[Media Format Support](Media-Format-Support).
