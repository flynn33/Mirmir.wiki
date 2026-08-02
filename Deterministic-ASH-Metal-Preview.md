# Deterministic ASH Metal Preview

The **Mirmir Deterministic Metal** backend is a GPU-accelerated development preview of the P05 ASH spatial route. It runs a fixed sequence of Metal compute kernels over progressive 8-bit NV12 frames and preserves its explicit backend identity from availability checking through output publication.

> **Boundary statement:** this is <code>ash-p05-metal-v3-preview</code>. It builds its serialized GPU ABI and lookup data **in memory** from checked-in P05 definitions. It is **not** the absent P06 release-lock package, it is not represented as release-locked, and the project makes **no CPU/Metal bit-parity claim**.

## Contract at a glance

| Property | Current contract |
| --- | --- |
| Backend ID | <code>mirmirDeterministicMetal</code> |
| Implementation version | <code>ash-p05-metal-v3-preview</code> |
| Execution route | Explicit Metal compute |
| Input/output | Progressive 8-bit NV12, video or full range |
| Scale routes | Exact 2× and exact 3:2 |
| Required device | A system Metal device |
| Required library symbols | Six <code>ash_v3_*</code> compute functions |
| Runtime package | In-memory P05 development LUT and decoder ABI |
| Release lock | None; P06 release-lock artifacts are not claimed |
| Determinism evidence | Repeated Metal jobs are compared for identical output |
| CPU relationship | Differences are measured and reported; equality is not assumed |
| Product GPU reporting | Route state only, never fabricated utilization percentage |

## Pipeline

~~~mermaid
flowchart LR
    A["Progressive NV12 CVPixelBuffer"] --> B["Validate route, range,<br/>plane geometry, and chroma siting"]
    B --> C["Create zero-copy Metal textures<br/>Y: r8Unorm · CbCr: rg8Unorm"]
    D["Checked-in P05 mapping,<br/>operator parameters, and hashes"] --> E["Build serialized development LUT<br/>in memory"]
    E --> F["Immutable LUT + decoder buffers"]
    C --> G["Acquire reusable frame-resource slot"]
    F --> H["Encode one command buffer"]
    G --> H
    H --> I["ash_v3_analyze_luma"]
    I --> J["ash_v3_analyze_chroma_and_pack_state"]
    J --> K["ash_v3_decode_dispatch"]
    K --> L["ash_v3_reconstruct_luma"]
    K --> M["ash_v3_reconstruct_chroma"]
    L --> N["ash_v3_finalize_reduction"]
    M --> N
    N --> O["Await GPU completion<br/>and validate summary"]
    O --> P["Release reusable ring lease"]
    P --> Q["Return completed destination buffer<br/>for later writer append"]
~~~

## Availability gate

The Metal backend first applies the same media and scale validation used by the CPU reference:

- progressive scan only;
- compatible 8-bit NV12 source and destination;
- exact 2× or exact 3:2 geometry;
- supported range and explicit progressive chroma siting.

It then requires:

1. <code>MTLCreateSystemDefaultDevice()</code> to return a device;
2. Mirmir’s default Metal library to load on that device;
3. all required functions to be present:
   - <code>ash_v3_analyze_luma</code>
   - <code>ash_v3_analyze_chroma_and_pack_state</code>
   - <code>ash_v3_decode_dispatch</code>
   - <code>ash_v3_reconstruct_luma</code>
   - <code>ash_v3_reconstruct_chroma</code>
   - <code>ash_v3_finalize_reduction</code>

Missing hardware, library, or function availability produces an actionable unavailable reason. An explicit Metal selection is never silently replaced by the CPU reference or an Apple-native scaler.

## In-memory P05 development runtime

<code>ASHMetalDevelopmentRuntimeFactoryV3</code> translates the checked-in P05 development definitions into the binary layout expected by the Metal kernels. The process is deterministic for the same route and source configuration:

- it reads <code>ASHSpatialRuntimeConfigurationV2.developmentP05</code>;
- it quantizes development operator parameters into the GPU ABI;
- it enumerates plane roles, route phases, valid ASH states, and contexts;
- it compiles candidate and dispatch entries;
- it serializes a development LUT with the P05 mapping and operator-bank hashes;
- it constructs a runtime mapping for the active NV12 code range and chroma siting.

The serialized bytes are created in memory during preparation. Tests explicitly verify the P05 source values and the absence of release-lock metadata in reserved areas. This provides a development closure for the preview; it does not manufacture provenance that the source does not have.

The phrases “immutable buffer” and “immutable bytes” refer to how the prepared runtime data is used by a job. They do **not** mean “P06 release-locked artifact.”

## GPU execution stages

One frame command buffer contains a stable ordered sequence:

1. **Clear reduction buffers.** A blit encoder zeros the telemetry-reduction and compact-summary storage.
2. **Analyze luma.** A two-dimensional dispatch reads the source luma texture and writes state-sample data.
3. **Analyze chroma and pack state.** A second two-dimensional dispatch reads the interleaved chroma texture, completes the state representation, and updates reduction counters.
4. **Decode dispatch.** A one-dimensional kernel combines state, route phase, the in-memory LUT, and the immutable decoder table into per-output dispatch records.
5. **Reconstruct luma.** A two-dimensional dispatch writes the destination luma texture.
6. **Reconstruct chroma.** A two-dimensional dispatch writes the destination <code>rg8Unorm</code> chroma texture.
7. **Finalize reduction.** A compact one-dimensional dispatch reduces internal counters into a small frame summary.

The production adapter does not read a full-frame GPU state image back to the CPU. Internal test evidence is taken from the compact reduction summary, which includes dispatch and operator-invocation counts and fault/fallback signals.

## Resources, ownership, and completion

<code>PreparedDeterministicMetalUpscaler</code> is an actor. It serializes access to the prepared route, runtime, range and chroma-siting lock, last summary, and finished state.

The first frame creates an <code>ASHMetalSpatialRuntimeV3</code> for the observed NV12 range and chroma siting. Later frames must match those values. A mid-stream range or siting change is rejected because silently rebuilding the processing interpretation would weaken repeatability.

Frame resources are leased from a bounded ring:

- capacity is limited to three slots;
- each slot reuses state, dispatch, reduction, summary, and uniform buffers when large enough;
- acquisition is cancellation-aware;
- a generation token prevents an old or duplicate release from returning the wrong lease;
- GPU command completion is awaited before the processing call returns;
- the current product adapter calls `finishAfterAppend()` immediately after reading the frame summary, so the reusable ring lease is released before control returns to the media session;
- the destination `CVPixelBuffer` remains the media session's output value and is appended afterward, but the ring scratch-resource lifetime is not currently coupled to that append.

Calling <code>finish()</code> releases the runtime, stops the Metal rendering service, and marks the adapter finished. The method is idempotent. A later processing request is rejected explicitly.

## What “deterministic preview” means

The Metal tests exercise real GPU jobs for both supported routes, both NV12 ranges, and several synthetic patterns: constant, ramp, impulse, and directional edges. For each case they:

- process the same visible source content twice through the same prepared Metal adapter;
- require the two Metal outputs to be byte-identical;
- require the backend identity to remain Metal;
- require nonzero dispatch and operator-invocation counts;
- require zero fatal faults and zero affine fallbacks in the tested summary;
- compare the Metal output with the CPU reference and print difference statistics.

The CPU comparison records the number of differing samples and the maximum absolute code-value difference. It is diagnostic evidence, not a parity assertion. The correct claim is:

> For the tested patterns and configuration, repeated Metal execution is stable, and CPU/Metal differences are measured explicitly.

The project does not claim that CPU and Metal are bit-identical, visually identical for every source, or interchangeable under a release qualification.

## Relationship to dashboard telemetry

The Dashboard’s **GPU Route** card reports whether an explicit Metal backend is ready, selected, preparing, processing video, or idle after the video pass. It uses the actual backend ID reported by progress whenever available.

The card is deliberately not a GPU meter:

- it does not query system-wide GPU utilization;
- it does not estimate GPU percentage from CPU time or command-buffer duration;
- it does not treat the existence of a Metal device as proof that a job is using it;
- non-Metal backends are reported as not using an explicit Metal route.

See [Dashboard Telemetry](Dashboard-Telemetry) for the exact state mapping.

## Failure and cancellation behavior

Preparation failures become backend-unavailable reasons tied to <code>mirmirDeterministicMetal</code>. Frame failures are wrapped with the same backend identity and frame index. Swift task cancellation is preserved as cancellation, allowing the media session to cancel its reader/writer, drain or stop the prepared backend, and remove its partial output.

There is no automatic CPU retry. A user who wants the CPU reference must select it explicitly.

## Current limitations

- P05 development preview only; no P06 release-lock package is present.
- Exact 2× and 3:2 only.
- Progressive 8-bit NV12 only.
- No HDR/P010 preservation or deinterlacing.
- No CPU/Metal bit-parity guarantee.
- No system GPU-utilization measurement.
- Hardware and driver behavior remain part of the execution environment.
- Test repeatability does not substitute for release qualification across all devices, media, and OS versions.

## Source map

- [Mirmir/Upscaling/Deterministic/DeterministicMetalBackend.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/Deterministic/DeterministicMetalBackend.swift)
- [Mirmir/Modules/UpscalerEngine/ASH/ASHMetalDevelopmentRuntimeV3.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Modules/UpscalerEngine/ASH/ASHMetalDevelopmentRuntimeV3.swift)
- [Mirmir/Modules/UpscalerEngine/ASH/ASHMetalSpatialRuntimePreparationV3.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Modules/UpscalerEngine/ASH/ASHMetalSpatialRuntimePreparationV3.swift)
- [Mirmir/Modules/UpscalerEngine/ASH/ASHMetalSpatialRuntimeV3.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Modules/UpscalerEngine/ASH/ASHMetalSpatialRuntimeV3.swift)
- [Mirmir/Modules/UpscalerEngine/ASH/ASHMetalSpatialFrameEncoderV3.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Modules/UpscalerEngine/ASH/ASHMetalSpatialFrameEncoderV3.swift)
- [Mirmir/Modules/UpscalerEngine/ASH/ASHMetalFrameResourceRingV3.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Modules/UpscalerEngine/ASH/ASHMetalFrameResourceRingV3.swift)
- [Mirmir/Modules/UpscalerEngine/ASH/ASHMetalSpatialKernelsV3.metal](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Modules/UpscalerEngine/ASH/ASHMetalSpatialKernelsV3.metal)
- [MirmirTests/DeterministicMetalBackendTests.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/MirmirTests/DeterministicMetalBackendTests.swift)

See also [Deterministic ASH CPU Reference](Deterministic-ASH-CPU-Reference), [Testing and Verification](Testing-and-Verification), and the [Glossary](Glossary).
