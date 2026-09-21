# Backend Catalog and Selection

Mirmir describes each backend by identity, operation class, exact availability,
and whether it participates in Automatic selection. Availability is recomputed
for the selected source, target, OS, API, device, pixel format, color state,
and model state.

## Catalog

| Group | Backends | Contract summary |
| --- | --- | --- |
| Mirmir | Deterministic — CPU Reference; Deterministic — Metal Accelerated | Explicit P06 fixed-point spatial/temporal routes; no Apple or CPU/Metal substitution. |
| Apple Super Resolution | VideoToolbox Quality; Low Latency | macOS 26+ machine-learning routes with API-reported dimension, factor, format, and model constraints. |
| Smooth Motion + Upscale | VideoToolbox Smooth Motion + Spatial Upscale | Explicit-only 2× spatial and 2× cadence route with normal playback duration retained. |
| Apple GPU and Filter Scaling | MetalFX Spatial; MPS Lanczos/Bilinear; Core Image Lanczos/Bicubic | Progressive SDR NV12 routes with method-specific range/color constraints. |
| Apple CPU and System Scaling | vImage High Quality/Standard; VideoToolbox Pixel Transfer | Progressive SDR NV12 CPU/system routes. |
| Policy | Automatic | Fixed, transparent selection among eligible available spatial routes. |

## Availability states

- **Available:** the exact source/target/runtime may prepare.
- **Model download required:** a compatible Apple route exists, but its
  system-managed model is not ready.
- **Unavailable:** a typed reason names the incompatible fact.

An explicit selection resolves to itself even when unavailable. Preparation
must report the same actual backend identity; mismatch or later failure stops
the job.

## Automatic

For its ordinary spatial policy, Automatic tries the first available method in
this fixed order:

1. VideoToolbox Super Resolution — Quality
2. VideoToolbox Super Resolution — Low Latency
3. MetalFX Spatial
4. MPS Lanczos
5. Core Image Lanczos
6. Accelerate/vImage High Quality
7. VideoToolbox Pixel Transfer

Smooth Motion and the deterministic routes are explicit product choices, not
silent fallbacks. A model-download state is not Available. Once Automatic has
resolved a route, preparation or processing failure does not continue down the
list.

## Availability is not a quality ranking

Compatibility does not imply equivalent quality, precision, color behavior,
timing, or determinism. Consult [Media Format Support](Media-Format-Support)
before selecting a method.

Source: [backend descriptors](https://github.com/flynn33/Mirmir/blob/b5a5261d4b1b30b383cb7733f6d1fe2ffa7e5315/Mirmir/Domain/BackendDescriptor.swift).
