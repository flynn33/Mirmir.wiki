# Backend Catalog and Selection

Latest candidate: **1.7.2 (20)** on `hrafen/export-readiness`. Share the writer and planner codec constraints with Start/queue preflight, preserving the deterministic engine and selected source/backend. The real CPU/Metal replay and 53 affected tests pass; complete independent HEVC readback matches the baseline. Standard Debug/universal Release build without warnings/errors; all 89 development markers remain excluded. Full shipment qualification is unfinished. [Bound source and evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/export-readiness-01/REPORT.md). A fresh GitHub download of `966b9fa69` now matches all 12,675 files/modes and builds universal Release with zero warnings/errors, contained dependencies and excluded development instrumentation. [Fresh-build evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/export-readiness-fresh-download-01/REPORT.md). Earlier results below retain their own source identities.

Mirmir describes each backend by identity, operation class, exact availability,
and whether it participates in Automatic selection. Availability is recomputed
for the selected source, target, OS, API, device, pixel format, color state,
and model state.

## Catalog

| Group | Backends | Contract summary |
| --- | --- | --- |
| Mirmir | Deterministic — CPU Reference; Deterministic — Metal Accelerated | Explicit P06 fixed-point spatial/temporal routes; no Apple or CPU/Metal substitution. |
| Apple Super Resolution | VideoToolbox Quality; Low Latency | macOS 26+ machine-learning routes with API-reported dimension, factor, format, model, and native source/destination pixel-buffer constraints. |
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

For opaque sources, Automatic tries the first available method in this fixed
order:

1. VideoToolbox Super Resolution — Quality
2. VideoToolbox Super Resolution — Low Latency
3. MetalFX Spatial
4. MPS Lanczos
5. Core Image Lanczos
6. Accelerate/vImage High Quality
7. VideoToolbox Pixel Transfer

For alpha-bearing sources, Automatic uses a separate alpha-preserving order:

1. Deterministic — Metal Accelerated
2. Deterministic — CPU Reference

Smooth Motion remains explicit-only and is never selected by Automatic. A
model-download state is not Available. Once Automatic has resolved a route,
preparation or processing failure does not continue down either list.

## Availability is not a quality ranking

Compatibility does not imply equivalent quality, precision, color behavior,
timing, or determinism. Consult [Media Format Support](Media-Format-Support)
before selecting a method.

## Scheduling boundary

Apple-native framework scheduling remains framework-managed. Mirmir does not
claim that a user-facing label changes those processors' internal scheduling.
Deterministic resource allocation is a post-first-release target.

Source: [backend descriptors](https://github.com/flynn33/Mirmir/blob/main/Mirmir/Domain/BackendDescriptor.swift).
