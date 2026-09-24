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

Implementation and source-level conformance are landed in 1.3.0. M7 is complete
under its simulator-only scope: the run at source commit
`ce780af87107d90142d860f328dca4a72fea3047` selected `candidate_v4`, with a
quality index of 122.792052, a paired 95% lower bound of 122.312761, and
total/median/p95 processing-time ratios of 0.025213/0.026859/0.030117. The
total processing-time reduction was 97.478689%, and the evidence manifest
seals 1,372 artifacts.

Those measurements satisfy the M7 quality and processing-time targets in the
simulator. They do not claim physical CPU/Metal behavior, notarization,
shipping, or distribution.

Version 1.3.2 retains legal video-range footroom and headroom through spatial
reconstruction while clamping only the bounded analysis inputs required by the
ASH contract. Malformed P010 storage with nonzero low packing bits remains a
hard failure.

Version 1.4.0 adds real per-job resource budgets. Higher requested levels can
increase CPU worker count and deterministic spatial-lane parallelism, decoder
prefetch, pixel-buffer-pool prewarming, and the memory ceiling. Each job retains
its requested level and resolves one fixed execution budget at run start;
processor, memory, and thermal safety may clamp it. The budget does not change
the fixed-point plan, coefficients, ordering, or output.
Final counterbalanced performance evidence:
`PENDING_FINAL_EVIDENCE_RESOURCE_BENCHMARK`.

Source: [P06 engine files](https://github.com/flynn33/Mirmir/tree/main/Mirmir/Modules/UpscalerEngine/ASH).
