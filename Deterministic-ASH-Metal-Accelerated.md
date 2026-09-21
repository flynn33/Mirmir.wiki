# Deterministic ASH Metal Accelerated

The current Metal route is the P06 accelerated executor. Version 1.3.0 removed
the P05 preview product contract.

## Shared semantics

CPU and Metal consume one immutable execution plan, coefficient set, fixed-point
kernel semantics, rounding policy, clamps, temporal policy, and verification
contract. The Metal route does not silently run the CPU implementation when
device, library, or execution validation fails.

The release parity lane requires byte equality for visible planes across the
admitted NV12, P010, arbitrary-geometry, temporal, interlaced, and alpha matrix,
including repeated and cross-process runs. Semantic, checkpoint, and resume
artifacts are separately sealed and compared.

## Runtime safety

Preparation verifies the P06 manifest, Metal library, compiler/build identity,
resources, plan, and device requirements. Reusable buffers and tiled schedules
are bounded by the plan. Reductions and temporal state transitions remain
ordering-independent and deterministic.

## Qualification status

The implementation and qualification tooling are present. A signed universal
Developer ID archive for commit `36b749d` is prepared and audited, but the final
archived-executable parity lane has not yet been assembled with the other seven
M7 lanes. No final quality, speed, notarization, or release claim follows from
the route being available.

Source: [fixed-point Metal executor](https://github.com/flynn33/Mirmir/blob/b5a5261d4b1b30b383cb7733f6d1fe2ffa7e5315/Mirmir/Modules/UpscalerEngine/FixedPointMetalExecutorV4.swift).
