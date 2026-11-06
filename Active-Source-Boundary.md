# Active Source Boundary

Latest candidate **1.7.2 (20)** binds compiled source `fdf6e01d` and runtime `37d8db73`. Reuse authenticated runtime metadata while checking trust, filesystem inventory, size bounds and artifact hashes on every load; all 12 engine payloads remain unchanged. Normal Debug/universal Release builds and the default Xcode Archive pass with **zero warnings/errors**. Affected development Xcode tests: **180 passed, zero failed, 11 opt-ins skipped**, zero runtime warnings. The optimized diagnostic reduces aggregate export time from 516.406 to 462.785 ms with exact preceding-current pixels, but its P05 ratio **0.8184** (95% upper **0.8378**) still fails the unchanged **≤0.80** requirement. Strict performance and shipment qualification remain open. [Repair, profiles and evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/runtime-metadata-cache-fdf-51/REPORT.md).

A fresh GitHub download of `0392042d` verifies all **14,586 files/modes** and builds default universal Release **1.7.2 (20)** with **zero warnings/errors**. All compiled inputs and five FFmpeg libraries are repository/build/SDK-contained; development flags/test payloads are excluded. Strict performance and shipment acceptance remain open. [Exact build and cleanup evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/fresh-download-metadata-fdf-52/REPORT.md).

## Earlier recorded qualification

The running product is defined by `Mirmir.xcodeproj`, its `Mirmir` target,
the resources copied into that target, and the code reached by the shared
`Mirmir` scheme. A tracked file is not product evidence unless the project
includes it or a compiled source reaches it.

## Journal replay candidate

The current **1.7.2 (20)** default Release passes four actual process-death recoveries across CPU and Metal. All eight movies (576 frames) preserve authored timing, PCM audio, dates and recovered/reference pixels under complete native and independent readback. All 169 prior jobs and 3,400 job files remain unchanged. [Recovery evidence](https://github.com/flynn33/Mirmir/blob/hrafen/journal-replay-repair/docs/stabilization/evidence/journal-recovery-06/REPORT.md). A fresh GitHub download of `e2d11afb4` builds universal Release without warnings/errors, with contained dependencies and excluded development instrumentation. [Build evidence](https://github.com/flynn33/Mirmir/blob/hrafen/journal-replay-repair/docs/stabilization/evidence/fresh-download-journal-repair-01/REPORT.md).

The journal repair passes 100 selected component tests and reduces native startup with 169 jobs from 205.2 to 5.2 seconds on the same guest. [Startup evidence](https://github.com/flynn33/Mirmir/blob/hrafen/journal-replay-repair/docs/stabilization/evidence/journal-replay-cache-01/REPORT.md). Full-suite admission remains unsuccessful; physical hosted attempts and the guest's unknown volume property are preserved. [Setup evidence](https://github.com/flynn33/Mirmir/blob/hrafen/journal-replay-repair/docs/stabilization/evidence/hosted-admission-02/REPORT.md). Broader current-source format/recovery, opt-in/platform/feature-length acceptance and historical customer error 11 remain open. **Shipment is not yet qualified.** Earlier results below retain their recorded source boundaries.

Version **1.7.2 (20)** on `hrafen/journal-replay-repair` binds production source `194ff3414ef3fb86a40b30447970a4fac2ccead575b61b0bd8d3705e3b1ea4a7` and runtime `8973b94410cdac5f69c09dc91e5239014de0cf87e66e1e840fc111773160e09a`. The only production behavior change is exact-byte journal replay reuse. All twelve deterministic runtime payloads remain identical; universal builds and 100 selected component tests pass. [Native startup comparison and exact scope](https://github.com/flynn33/Mirmir/blob/hrafen/journal-replay-repair/docs/stabilization/evidence/journal-replay-cache-01/REPORT.md). Shipment acceptance remains open.

## November 4 working source

The compiler file lists for the default Release on source `46cb5c25…` contain 165 Swift files for arm64 and 165 for x86_64. Each list contains 164 repository Swift sources, including `MediaWorkingDirectoryV4.swift`, and one Xcode-generated asset-symbol source. The target also includes three C and two Metal files. The source authentication manifest covers 621 inputs, including the Xcode project, library and source inputs beyond the Swift compile phase. All 12 deterministic runtime payloads match the preceding build.

## Retained local candidate — November 3, 2026

**Mirmir 1.7.2 (20)** remains under stabilization. Internal attempt 29 is not a
new product build. The app Sources phase currently contains **163 Swift, three C
and two Metal files**; the app directory contains 422 Swift files. The verified
Debug build adds generated `GeneratedAssetSymbols.swift`, yielding 164 Swift
compiler inputs (163 repository sources plus one generated source). The production
identity closes over 620 inputs. Historical files outside that compiled graph
must not be described as active behavior merely because they are in the repository.

| Candidate identity | Value |
| --- | --- |
| Production source revision | `361dc3118cfd09466ec0571d89f92a072236b0571ecadee8bff8b9d6131c6f5a` |
| Runtime manifest | `2040b25f1df6f896ea238ec663d47e38e193bacd0568162dd9e0a236ae3e3cf2` |
| Production manifest file SHA256 | `02a14f45f2a079dd43505ba06c43b06258cc525c1dec8d366720926bb72c1cbf` |
| Default unsigned Release executable SHA256 | `c2424895c05accbb1913724502d58bcf379956b89dab38674e8c6f5524b86c78` |

The target links and embeds universal FFmpeg 8.1.3 libraries and matching
repository-contained headers for ordinary software decoding. The shared decoded
contract separates original file/track/timeline facts from decoder transport and
working pixels. Native/AVI/software admission, backend preparation, writer,
preview and recovery consume that identity. The twelve protected deterministic
payloads and frozen ASH/fixed-point/Metal mathematics remain unchanged.

Default Debug and universal Release build without warnings/errors; the complete
optimized hosted suite reports 1,133 passes and 19 skips. All 81 development
markers are excluded from both Release architectures with positive controls in
Debug/instrumented hosts. Those build/test checks are separate from application
runtime acceptance and distribution signing. [Testing and Verification](Testing-and-Verification)
records the unfinished UHD, physical Intel, historical error-11 attribution and
final publication/fresh-download boundaries. Candidate source/wiki publication
is still pending.

## Version 1.7.2 source boundary

The active project includes the v4 application bootstrap, deterministic CPU
and Metal engine, P06 runtime loader and bundled assets, media/track planning,
AVFoundation migration and assembly, durable queue and recovery workflow,
semantic output verification, separate Upscale and Compare surfaces,
persistent diagnostic and application-log export, selectable durable-cache
storage, inactive-job deletion, owned cache cleanup, and supporting
Apple-native adapters. The app and test targets also include the processing
activity owner and its lifecycle tests. Both deterministic routes share bounded
parallel motion matching with fixed-order assembly and parallel spatial
conditioning with disjoint row stripes and immutable boundaries. Frame and
checkpoint history retain their sequential ownership.

Important current settings are:

- canonical `VERSION` 1.7.2 and `BUILD_NUMBER` 20, synchronized with the Xcode
  marketing and current-project versions;
- macOS deployment target 15.4;
- application bundle identifier `com.mirmir.app`;
- App Sandbox and Hardened Runtime;
- user-selected file read/write access;
- Debug and Release configurations for the app and `MirmirTests`; the shared
  `Mirmir` scheme covers the app and unit-test target. There is no separate UI
  test target in the current project.

## Main-window correction in the active project

The app scene retains a process-owned view model and uses a value-identified
`WindowGroup`. **Window > Show Main Window** (**Command-0**) opens the matching
workspace value, allowing the user to reopen a closed window or focus the
existing one. The workspace's automatic initialization skips queue relaunch
after a successful launch, and permits retry after an initial failure.
Native menu lifecycle and development-signed universal Release build
verification passed; see
[Window Lifecycle](Window-Lifecycle).

## Historical finish-stage repair in the active project

The app target includes the repaired `AVFoundationSegmentAssemblerV4`,
`AVFoundationTrackGraphAdapterV4` and `AVFoundationTrackMigrationExecutorV4`.
Durable video assembly verifies exact decode cadence, chapter clocks compare
as reduced rationals, omitted uniform audio DTS is reconstructed only from
validated declared timing, and equivalent AC3 wrappers are admitted only after
complete encoded-stream and descriptor-inventory equality. Typed MOV track
names preserve exact source UTF-8 audio labels with reopened metadata checks.

Production finalization of all 148,176 saved GPU frames, both audio tracks and
14 chapters passed. Native Debug passed 658 tests with zero failures and 12
explicit opt-in skips; the signed universal 1.7.0 (17) repair was installed and
launched on October 7. The original plan, runtime binding and historical queue
record remain
unchanged. See [Deterministic Finalization Repair](Deterministic-Finalization-Repair).

## Evidence order

When documentation disagrees, evaluate it in this order:

1. active Xcode build phases, build settings, and bundled resources;
2. compiled source and tests;
3. the current `PRODUCT_SUPPORT.md`, `README.md`, `CHANGELOG.md`, `VERSION`,
   and `BUILD_NUMBER`;
4. observed runtime behavior and candidate-bound evidence;
5. planning or historical material.

The v4 roadmap marks M0–M7 complete. M7 was closed by the sealed
headless XCTest frame-simulator five-candidate comparison for source commit
`ce780af87107d90142d860f328dca4a72fea3047`, which selected `candidate_v4`.
That result is bounded to the simulator contract and must not be expanded into
a physical-device, notarization, shipping, distribution, or public-release
claim.

Version 1.7.0 build 17 adds bounded parallel spatial conditioning on both
deterministic routes. Native forced-worker tests retain exact reference pixels
and controls. The measured 8.91× improvement at 3840×1632 is spatial-stage only.
The historical default Debug and Release suites passed; the earlier strict
decoded H.264 parity incident was unexplained at that checkpoint. The runtime source-identity
gate was open at that checkpoint and now passes after the October 24 rebuild.
Historical seals retain their original identities. See
[Deterministic Spatial Parallelism](Deterministic-Spatial-Parallelism) and
[Testing and Verification](Testing-and-Verification).

Historical version 1.6.0 build 16 added bounded parallel motion search and scoped App Nap
protection. It also recognizes rounded short-track NTSC planning metadata
while retaining strict decoded cadence validation and preserves PCM samples
and planned edits during final migration. Final native Debug and Release
suites passed with zero failures; the universal Release app passed for
`arm64 x86_64` with zero compiler warnings and errors. The corrected native
production workflow completed a synthetic 66-frame 1080p-to-4K MOV with 35/35
independent output checks; optimized motion benchmarks retained identical
fields. Source was published on `main` at [817f1f2](https://github.com/flynn33/Mirmir/commit/817f1f2f56f5b59a5d36818505c368e12069bf48). See
[Deterministic Motion Parallelism](Deterministic-Motion-Parallelism) and
[Testing and Verification](Testing-and-Verification).

Historical version 1.5.0 build 15 added validated diagnostic-history reuse, sparse useful
collection, corrected Mach CPU units, cheaper NV12/P010 input validation, and
source hashing without per-chunk copies. Full-source authentication still runs
at every segment boundary. Fresh clean Debug verification passed 594 tests
with zero failures and four existing opt-in skips; the clean universal Release
build passed. Both logs contain zero warnings and errors. The signed source is
published at [`cc0f9b2e47e212d9a98c7b28dad906ed2ec0e0ea`](https://github.com/flynn33/Mirmir/commit/cc0f9b2e47e212d9a98c7b28dad906ed2ec0e0ea).
The historical replay and pre-existing P06 source-provenance gate remain open;
no assets or evidence were resealed.

The historical 1.4.5 build 14 source was published at commit
[`3a1b3481a19106d895306c2f20b0833d27fabc9e`](https://github.com/flynn33/Mirmir/commit/3a1b3481a19106d895306c2f20b0833d27fabc9e).
[Versioning and Release Workflow](Versioning-and-Release-Workflow) records the
version authorities and source identity. Its source and test corrections are
newer than the sealed M7 evidence commit, but do not alter that evidence's
candidate ranking or measured thresholds. Version 1.4.1
added shared exact/admitted source-clock conversion. Historical Ferris evidence
recorded 148,140 committed frames and a 36-frame terminal remainder before
the owner-authorized October 1 cache clear. It is not completion evidence.
Version 1.4.2 repaired cache-confirmation actions without changing that engine
or its qualified simulator selection. Version 1.4.3 makes the shared clock
policy return every exactly representable rational directly; only an
incommensurate rational consults an independently admitted adjacent floor or
ceiling tick. The durable coordinator separately inventories encoded primary
video samples and requires the terminal decoded ordinal to account for the
entire inventory.

The historical 1.4.3 P06 identity is bound by semantic runtime-manifest SHA-256
`b58b8e53d083b0f15d9a3027c2f043f07f1657a029cbd6303484a25e4d1789c5`,
production-source revision
`3f0ef7491ee543409a32d3f5d38c5d67180bebb871e1affd32943b4412faf720`, and
builder-source SHA-256
`a7ff1bba43dd090b04a39d9098a69a11843a19cc58dc5e7ac7b48a1941d975de`.

For historical source `379cfc2` (1.4.3 build 12), the named site-057 regression passed 1 of 1, the
full Debug scheme completed 590 tests with 586 passed, zero failed, and four
explicit opt-in skips, and repository Python contracts passed 388 of 388 tests
across 27 of 27 commands. Universal `arm64 x86_64` Release analysis succeeded.
The production short-source workflow and independent postvalidation passed 66
of 66 checks with 241 video frames and 470 audio packets in both source and
output. Preparing the owner's distribution build, application signing, and
distribution remain owner actions.

## Current source references

- [Xcode project](https://github.com/flynn33/Mirmir/blob/main/Mirmir.xcodeproj/project.pbxproj)
- [Application source](https://github.com/flynn33/Mirmir/tree/main/Mirmir)
- [Tests](https://github.com/flynn33/Mirmir/tree/main/MirmirTests)
- [Qualification contracts](https://github.com/flynn33/Mirmir/tree/main/docs/v4)
- [Completed M7 evidence](https://github.com/flynn33/Mirmir/tree/ced723ef7f2304083356d41e14b3cd58d89f55d9/docs/v4/evidence/m7-simulation-selection-2026-09-21)
