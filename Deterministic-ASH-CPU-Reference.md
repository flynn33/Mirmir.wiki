# Deterministic ASH CPU Reference

The CPU route is the readable P06 implementation of Mirmir's canonical
fixed-point spatial and temporal contract. It is an explicit product route,
not a P05 preview and not an Automatic fallback.

## Runtime admission

Preparation verifies the bundled P06 manifest and every authenticated runtime
artifact: measurement contract, branch program, operator controls, kernel,
Metal library identity, algebra certificate, quality/benchmark corpus IDs,
builder provenance, and production source revision. A stale, missing, or
modified asset fails closed.

## Processing contract

- Independent rational horizontal and vertical scale factors target arbitrary
  integral dimensions up to 32,768 samples per axis.
- Opaque input supports 8-bit NV12 and 10-bit P010 in declared video/full range.
- HDR stays 10-bit with typed static and dynamic metadata; there is no implicit
  tone map.
- Progressive and declared TFF/BFF interlaced input are admitted. Field
  normalization produces deterministic progressive samples.
- Straight and premultiplied packed alpha use a typed straight working domain
  and alpha-capable ProRes output.
- Rational sample aspect, clean aperture, transform, and scale are composed
  exactly or rejected.

## Spatial and temporal state

State-conditioned spatial reconstruction runs before block-matched temporal
reconstruction from one retained output frame. The measurement window and one
prior source-luma frame are bounded. Scene cuts, seeks, discontinuities,
format/color changes, cadence changes, and dynamic HDR changes invoke the
declared reset or spatial-fallback behavior.

## Qualification status

Implementation and source-level conformance are landed in 1.3.0. The final
frozen-candidate 5% quality result, 20% processing-time result, candidate-bound
CPU/Metal parity matrix, and aggregate M7 decision remain open.

Source: [P06 engine files](https://github.com/flynn33/Mirmir/tree/f02dd2266ce6819316619d6f49737103c053cad1/Mirmir/Modules/UpscalerEngine/ASH).
