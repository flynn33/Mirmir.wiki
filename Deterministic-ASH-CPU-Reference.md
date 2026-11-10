# Deterministic ASH CPU Reference

The CPU route is the readable P06 implementation of Mirmir's canonical
fixed-point spatial and temporal contract. It is an explicit product route,
not a P05 preview and not an Automatic fallback.

```mermaid
flowchart LR
  ASH["ASH-Model semantics"] --> P06["Authenticated P06 bundle"]
  P06 --> CPU["CPU Reference executor"]
  CPU --> OUT["Deterministic planes + controls"]
```

This route is the production-facing **CPU reference** that mirrors the ASH
integration order: measure → hysteresis → parity → branch → operators → score →
prune, under one hashed execution plan. Background: [ASH Model](ASH-Model) ·
[ASH and Mirmir](ASH-and-Mirmir) ·
[integration contract](https://github.com/flynn33/ASH-Model/blob/main/docs/mirmir-integration.md).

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

Version 1.6.0 partitions independent motion blocks into bounded parallel
batches, then combines vectors and integer evidence in fixed row-major order.
Both source-luma and reconstructed-output matching retain their existing
candidate tie rules. Frames and history updates remain sequential. Scoped
user-initiated activities protect active work from App Nap and allow display
sleep. See [Deterministic Motion Parallelism](Deterministic-Motion-Parallelism).

Version 1.7.0 adds bounded CPU spatial-conditioning stripes on both routes.
Immutable boundary rows and disjoint output ranges retain exact serial pixels
and controls; frames and temporal publication remain ordered. The observed
8.91× result at 3840×1632 measures this stage only. Fresh Debug and Release
suites pass; the earlier decoded H.264 parity incident remains unexplained,
and runtime source-identity qualification remains open. See
[Deterministic Spatial Parallelism](Deterministic-Spatial-Parallelism) and
[Testing and Verification](Testing-and-Verification).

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

Deterministic resource allocation is a post-first-release target. The active
CPU route retains the fixed P06 plan, coefficients, ordering, and output
contract.

Source: [P06 engine files](https://github.com/flynn33/Mirmir/tree/main/Mirmir/Modules/UpscalerEngine/ASH).
