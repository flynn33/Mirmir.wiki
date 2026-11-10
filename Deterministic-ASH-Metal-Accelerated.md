# Deterministic ASH Metal Accelerated

The current Metal route is the P06 accelerated executor. Version 1.3.0 removed
the P05 preview product contract.

```mermaid
flowchart LR
  PLAN["Same ASHExecutionPlan"] --> MTL["Metal Accelerated executor"]
  PLAN --> CPU["CPU Reference"]
  MTL --> EQ["Visible-plane parity gate"]
  CPU --> EQ
```

Metal accelerates ASH semantics; it does not redefine them. Device, library, or
execution failure does **not** authorize silent CPU substitution. Background:
[ASH Model](ASH-Model) · [ASH and Mirmir](ASH-and-Mirmir) ·
[CPU Reference](Deterministic-ASH-CPU-Reference).

## Shared semantics

CPU and Metal consume one immutable execution plan, coefficient set, fixed-point
kernel semantics, rounding policy, clamps, temporal policy, and verification
contract. The Metal route does not silently run the CPU implementation when
device, library, or execution validation fails.

The implementation conformance suite requires byte equality for visible planes
across the admitted NV12, P010, arbitrary-geometry, temporal, interlaced, and
alpha matrix, including repeated and cross-process runs. Semantic, checkpoint,
and resume artifacts are separately sealed and compared.

## Runtime safety

Preparation verifies the P06 manifest, Metal library, compiler/build identity,
resources, plan, and device requirements. Reusable buffers and tiled schedules
are bounded by the plan. Reductions and temporal state transitions remain
ordering-independent and deterministic.

Version 1.6.0 parallelizes the CPU motion searches shared by both deterministic
routes. The spatial executor remains Metal; the change does not move motion
search onto the GPU. Bounded workers share immutable frames and merge vectors
in fixed row-major order before temporal reconstruction. Frame history stays
sequential. Scoped user-initiated processing activities allow display sleep
while protecting active work from App Nap. See
[Deterministic Motion Parallelism](Deterministic-Motion-Parallelism).

Version 1.7.0 adds bounded CPU spatial-conditioning stripes on both routes.
Immutable boundary rows and disjoint output ranges retain exact serial pixels
and controls; frames and temporal publication remain ordered. The observed
8.91× result at 3840×1632 measures this stage only. Fresh Debug and Release
suites pass; the earlier decoded H.264 parity incident remains unexplained,
and runtime source-identity qualification remains open. See
[Deterministic Spatial Parallelism](Deterministic-Spatial-Parallelism) and
[Testing and Verification](Testing-and-Verification).

Deterministic resource allocation is a post-first-release target. The active
Metal route executes the same canonical fixed-point plan without silently
switching to another backend.

## Finish-stage repair

The 1.7.0 (17) signed repair was installed and launched on October 7. Normal
production
finalization of the complete saved Metal cache passed for 148,176 video
frames, both audio tracks and 14 chapters; independent encoded-packet, exact
timing, metadata and complete decoded-audio checks passed. Original source,
plan, runtime binding, cache and historical queue state are preserved. A fresh
full GPU render was not repeated. See
[Deterministic Finalization Repair](Deterministic-Finalization-Repair).

## Qualification status

The implementation and qualification tooling are present. The completed
simulator-only M7 run for source commit
`ce780af87107d90142d860f328dca4a72fea3047` selected `candidate_v4` and passed
the quality and processing-time gates. Its sealed evidence does not claim a
physical-device Metal result, notarization, shipping, or distribution.

A signed universal Developer ID archive for commit `36b749d` remains separate
historical release-tooling evidence. Any future physical-device parity or
shipping evaluation would need its own contemporaneous evidence and is not an
M7 requirement.

Source: [fixed-point Metal executor](https://github.com/flynn33/Mirmir/blob/main/Mirmir/Modules/UpscalerEngine/FixedPointMetalExecutorV4.swift).
