# Testing and Verification

This page records the project’s verification surface and the meaning of its current green test snapshot. It distinguishes reproducible checks in the repository from broader qualification claims that the suite does not make.

## Verified snapshot

**Snapshot date: 2026-08-02**

| Item | Verified value |
| --- | --- |
| Mirmir application tests | **71 passed / 71 executed** |
| Version-tool tests | **6 passed / 6 executed** |
| Xcode | **26.2** (build 17C52) |
| Swift | **6.2.3** |
| macOS SDK | **26.2** |
| Host macOS | **26.6** |
| Architecture | **arm64** |
| Application version | **1.2.0** |
| Application build number | **2** |

This is a dated evidence point, not a perpetual badge. Source, test data, OS frameworks, GPU drivers, hardware, and signing configuration can all change after the snapshot.

## Reproducing the main suite

From the repository root:

~~~bash
xcodebuild \
  -project Mirmir.xcodeproj \
  -scheme Mirmir \
  -configuration Debug \
  -destination 'platform=macOS' \
  test
~~~

Version logic is intentionally testable without Xcode:

~~~bash
python3 script/update_version.py --check
python3 script/test_update_version.py
~~~

The first Python command checks repository synchronization. The second executes six unit tests for parsing, increments, exact updates, and drift detection.

For a clean verification record, capture:

- the exact commit;
- working-tree status;
- Xcode and Swift versions;
- SDK and host macOS versions;
- machine architecture and GPU model;
- the full xcodebuild result bundle or log;
- any skipped/unavailable backend messages.

## Application-test organization

The 71 XCTest methods are spread across focused suites:

| Suite | Primary responsibility |
| --- | --- |
| <code>MirmirTests</code> | View-model initial state, source selection/clear behavior, invalid non-file URL handling, presentation edge cases |
| <code>MirmirDashboardTelemetryTests</code> | First-sample behavior, CPU and disk delta math, multicore CPU scale, independent counter regression, live sampler smoke test |
| <code>BackendCatalogTests</code> | Stable backend IDs, fixed automatic policy, explicit selection retention, actionable unavailability, HDR rejection, target adjustments |
| <code>DeterministicCPUBackendTests</code> | Exact route availability, repeated byte identity, explicit chroma-location failure |
| <code>DeterministicMetalBackendTests</code> | P05 development LUT shape, backend identity/lifecycle, repeated real-GPU output, CPU comparison diagnostics |
| <code>VImageScalerTests</code> | Mode identity, geometry/range validation, plane processing, padding, attachment propagation, injected failures, cancellation, resource reuse |
| <code>VideoProbeTests</code> | Landscape, portrait transform, silent media, audio-only rejection |
| <code>VideoProcessingSessionTests</code> | End-to-end backends, codecs, timing, audio, orientation, cancellation, existing destination, atomic readable output |
| <code>SecurityScopedAccessTests</code> | Exactly-once security-scope release and failed-start behavior |

Support code creates synthetic NV12 pixel buffers with controlled geometry, stride, ranges, attachments, and visible bytes. End-to-end media tests create short local fixtures rather than relying on remote assets.

## Deterministic CPU verification

The CPU route tests define a narrow, concrete contract:

- exact 2× is available;
- exact 3:2 is available;
- an arbitrary requested geometry is unavailable with the expected reason;
- repeated processing through independently prepared adapters produces byte-identical visible Y and CbCr bytes;
- both video-range and full-range NV12 are exercised;
- a missing progressive chroma location fails under the selected CPU backend;
- a short clip completes without Apple fallback.

This supports repeatability for the tested inputs. The tests do not activate temporal history: the CPU reference currently passes both history and temporal evidence as nil.

## Deterministic Metal verification

Metal tests run against a real default Metal device when the backend is available. They verify:

- the generated preview LUT carries P05 parameter values;
- release-lock metadata is absent from reserved runtime areas;
- the implementation identifies itself as <code>ash-p05-metal-v3-preview</code>;
- <code>finish()</code> is idempotent;
- processing after finish fails;
- repeated jobs are byte-identical for the same visible input;
- exact 2× and 3:2 are exercised;
- video-range and full-range NV12 are exercised;
- constant, ramp, impulse, and directional-edge patterns are exercised;
- compact GPU summaries report actual dispatch/operator work and no tested fatal fault.

The tests also compare Metal bytes with CPU-reference bytes and print:

- total sample count;
- differing-sample count;
- maximum absolute code-value difference.

Those numbers are observability, not an equality assertion. There is no test requiring CPU/Metal bit parity, and the documentation must not imply one.

## Apple-native backend verification

Availability of VideoToolbox and MetalFX features varies by OS, hardware, source geometry, and Apple-managed model state. Tests follow one of two legitimate paths:

1. execute the backend and validate a readable result when the API is available; or
2. require a precise, documented unavailable/model-required result.

This is not the same as silently skipping a failed backend. The suite verifies backend identity and expected capability boundaries.

The end-to-end session tests cover:

- conventional Apple scalers when available;
- MetalFX Spatial with the explicit BT.709 bridge;
- VideoToolbox super-resolution availability/model contracts;
- VideoToolbox interpolation cadence;
- vImage high-quality output;
- deterministic CPU and Metal short clips.

## Media-integrity verification

The media-session tests cover behaviors users can observe:

- readable QuickTime output;
- expected encoded dimensions;
- HEVC, H.264, and ProRes 422 paths;
- source portrait transform/display dimensions;
- variable-frame-rate presentation timestamps without forcing constant cadence;
- silent input behavior;
- one compatible audio track preservation or explicit transcode result;
- cancellation cleanup and the ability to start a later job;
- refusal to truncate an existing destination without confirmation.

The production validator separately checks nonzero file size, readability/playability, positive duration, a video track, expected dimensions, required audio, and readable boundary samples before atomic publication.

## Telemetry verification

Dashboard tests use synthetic counters to isolate the math:

- the first sample publishes memory and cumulative I/O but no rates;
- user and system CPU deltas are summed over monotonic elapsed time;
- read and write rates use independent counter deltas;
- CPU percentage is allowed to exceed 100%;
- a regressing read counter invalidates only the read rate;
- the live process sampler returns nonzero timestamp, footprint, and resident values.

The suite does not claim that the Dashboard measures GPU utilization. GPU Route is a state mapping tested through code review and product behavior, not a percentage counter.

## vImage depth

The vImage suite is intentionally broad because plane layout and buffer ownership are common sources of media corruption. It verifies:

- stable backend identities and documented flags;
- constant and nonconstant content;
- padded row strides;
- full visible-byte preservation for identity geometry;
- destination dimension and format validation;
- malformed plane count/geometry/stride rejection;
- SDR-only runtime checks and HDR metadata rejection;
- clean-aperture and non-square-pixel boundaries;
- in-place or shared-backing rejection;
- injected luma/chroma processing errors with contextual wrapping;
- temporary-storage query errors;
- cancellation before work and between planes;
- unlock behavior after failure/cancellation;
- temporary-storage reuse;
- idempotent finish and processing-after-finish rejection.

## Version-tool verification

The six Python tests verify:

- release, feature-release, patch/hotfix, and none increments;
- rejection of malformed versions;
- rejection of unknown increment names;
- updating every Xcode <code>MARKETING_VERSION</code>;
- detection of project/version drift;
- rejection of literal bundle versions where Xcode setting references are required.

GitHub Actions runs these checks on pushes to <code>main</code> and on pull requests. See [Versioning and Release Workflow](Versioning-and-Release-Workflow).

## How to interpret “71/71”

“71/71 passed” means every XCTest method discovered in that run completed successfully. It does not by itself prove:

- performance targets on every Mac;
- compatibility with every codec/profile/container;
- correctness for untested HDR, P010, interlaced, malformed, or adversarial media;
- CPU/Metal parity;
- P06 release qualification;
- accessibility conformance;
- signing/notarization success;
- absence of security vulnerabilities;
- correctness on a future macOS/SDK/driver;
- legal authorization to use or distribute ASH material.

The suite is strongest when its claims remain aligned with its exact cases.

## Adding or changing tests

When a behavior changes:

1. state the intended user-visible or backend contract;
2. add the smallest deterministic unit test that captures it;
3. add an integration/media test when framework or resource ownership is involved;
4. keep explicit-backend failures explicit;
5. record platform-dependent unavailability rather than masking it;
6. avoid time-based sleeps when an awaitable task or injected dependency can establish completion;
7. compare visible plane bytes rather than padding unless padding is the behavior under test;
8. clean up temporary inputs and outputs;
9. update the dated snapshot only after a complete rerun.

For Metal changes, preserve the distinction between **repeatability** and **CPU parity**. For telemetry changes, preserve the distinction between **process measurements**, **route state**, and **system utilization**.

## Source map

- [MirmirTests directory](https://github.com/flynn33/Mirmir/tree/e4beb6a4325de0577f301581e19709b2c88f9c7e/MirmirTests)
- [MirmirTests/Support/SyntheticNV12PixelBuffer.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/MirmirTests/Support/SyntheticNV12PixelBuffer.swift)
- [script/test_update_version.py](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/script/test_update_version.py)
- [script/update_version.py](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/script/update_version.py)
- [.github/workflows/version-check.yml](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/.github/workflows/version-check.yml)
- [Mirmir/MediaIO/OutputMediaValidator.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/OutputMediaValidator.swift)

See [Deterministic ASH CPU Reference](Deterministic-ASH-CPU-Reference), [Deterministic ASH Metal Preview](Deterministic-ASH-Metal-Preview), and [Dashboard Telemetry](Dashboard-Telemetry) for the contracts behind the tests.
