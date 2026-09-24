# Deterministic ASH Metal Accelerated

The current Metal route is the P06 accelerated executor. Version 1.3.0 removed
the P05 preview product contract.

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

Version 1.4.0 resolves each new job's resource level into a real Metal
in-flight limit plus CPU preparation lanes, decoder depth, pool prewarming, and
memory limits. Diagnostics records the requested/effective levels, clamp
reasons, submissions, and observed in-flight high water. A higher label alone
is not evidence; final timing and identical-output qualification is
`PENDING_FINAL_EVIDENCE_RESOURCE_BENCHMARK`.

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
