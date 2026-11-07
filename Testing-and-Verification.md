# Testing and Verification

Mirmir is a native macOS video upscaler for Macs with **Apple silicon**.
The current candidate is **1.7.2 (21)**. Debug and Release target **arm64 only**;
Intel and Rosetta are outside the supported product scope by the owner's
November 6, 2026 instruction. Earlier universal results remain historical.

The complete current Debug non-UI target finished with **1,199 passed, three failed, 22 skipped and zero recorded runtime warnings**. Four original opt-ins and the physical CPU 8K allocation case pass separately; the original full-run failures/skips remain. The exact default Release also passes a 13-value native ownership control and one untimed backend call, with all copies freed and its app payload unchanged. Strict Release performance and shipment acceptance remain unfinished. [Completed target and opt-ins](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-build21-full-target-optins-98/REPORT.md) · [Release native capture](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-release-native-capture-94/REPORT.md).

Default Debug build-for-testing, Release build and Release Archive pass with
zero compiler warnings/errors. All three arm64 application signatures verify
strictly; the Archive has no debugger entitlement. The authenticated binding
preserves all twelve deterministic engine payloads byte for byte. Current
archive/support checks pass. Current release consumers now use explicit arm64
policy, with historical contracts retained; remaining processing, scale,
platform and incident work stays open.

Earlier evidence below retains its original source/build/platform scope.

Build 21 completes the selected macOS15.4 CPU/Metal JPEG, interlaced ProRes and
software-ASF matrix: six normal exports,576 output frames, complete native and
independent media/preservation reads, and native copied-document authentication.
All124 raw captured store files remain unchanged. Current release tooling also
passes204 current and120 historical tests across the recorded cohorts. These
results do not close the full application suite, required opt-ins, current UHD,
strict shipping-performance or customer-incident requirements. [Minimum-OS evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/minimum-arm64-build21-82/REPORT.md) · [Tool evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/arm64-release-consumers-81/REPORT.md).

Removed one redundant extracted test store after verifying all 14,264 files against its retained archive manifest: **81.4 GB logical bytes**. DockCase reports about **273.5 GiB free** afterward. The authenticated archive, original jobs, failures and replay results remain; application inputs and version/build are unchanged. [Cleanup evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/verified-duplicate-cleanup-84/REPORT.md).

The current default Release has started the full **129,600-frame UHD job** through normal source selection and Start. Its latest frozen raw checkpoint records **25,260 video frames / 421 segments**; native and independent final-movie checks and closed-store authentication remain pending. The phased storage workflow preserves the original job and avoids three full copies. [Running job](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-uhd-build21-running-85/REPORT.md) · [Latest raw checkpoint](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-build21-full-target-optins-98/current-uhd-progress.json).

Compacted nine detached historical test images from 4.83 GB into a byte-verified 21.36 MB archive and removed 35.77 GB logical disposable VM download-cache files. DockCase reports about 251 GiB free afterward; APFS sharing and concurrent jobs prevent equating logical removals with physical reclamation. Original failure bytes, source, saved jobs, current builds and running qualifications remain intact. [Cleanup evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/detached-image-and-cache-cleanup-89/REPORT.md).

Current build 21 physical checks now include four 8K/parity/reset/checkpoint passes and three native AVI/Apple methods with retained capability attachments. All three Apple configurations report Available, so the original processing branches check eleven Apple output frames; native AVI checks 72 frames. These are Debug component results. The full guest target retains separate native AVI/Apple failures, and current UHD, remaining opt-ins, strict default Release performance and customer-incident acceptance stay open. [Engine checks](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/physical-current-build21-engine-88/REPORT.md) · [Actual Apple branches](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-build21-apple-capabilities-91/REPORT.md).

## Prior qualification


**1.7.2 (20)** passes the fresh-download universal Release build and default Xcode Archive action with **zero warnings/errors** and all 89 audited development markers excluded. The complete updated non-UI target finishes with **1,195 passed, 3 failed, 21 skipped and zero runtime warnings**, with both checkers loaded. The current full-length Release movie/recovery and other required acceptance remain open. [Completed-target evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/updated-full-target-a7-08/REPORT.md).

The complete test-readback repair removes the eight previously recorded runtime warnings. All three native-media/Apple-processing failures, 21 skips and separate physical fixture failures remain explicit. Build, archive, runtime, performance and shipment evidence retain their own boundaries.

The current default Release restart comparison also passes: temporal state is byte-identical after frames 360 and 600; native and independent readers match pixels/timing at all 120 checked frame positions around the real fresh-process resume. This bounded result leaves complete current-movie and shipment acceptance open. [Evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-restart-equivalence-a7-09/REPORT.md).

The [external capture feasibility follow-up](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/debugger-capture-feasibility-a7-10/REPORT.md) passes an isolated Swift ownership control but accepts zero actual application copies/timing samples. The precise optimized-out-local failure, private expression crash and nine unmeasured priming frames are retained. Strict performance, original thresholds and shipment requirements remain open; shipping inputs are unchanged.

A fresh GitHub `2147e71fc` copy verifies all 13,538 files/modes and builds default universal Release **1.7.2 (20)** with zero warnings/errors, contained dependencies and all 89 development markers excluded. The local candidate project is `/Volumes/DockCase/Codex/worktrees/mirmir-export-readiness/Mirmir.xcodeproj`; the older dirty primary checkout remains preserved. [Exact build and scope](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-download-build-a7-11/REPORT.md).

The three unchanged native AVI, Apple interpolation and supported-geometry super-resolution tests now also pass against current `a7eb1a55` on the physical M4 Pro: 3 passed, zero failures/exceptions/skips, all available processing branches exercised. The original current-source one-frame CPU 8K allocation gate also passes with all eleven assertions and DEBUG diagnostics. [8K evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/physical-8k-current-a7-16/REPORT.md). The complete guest target retains its 3 failures/21 skips; this component result is separate from integrated/default Release and shipment acceptance. [Current physical evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/physical-native-current-a7-12/REPORT.md).

The configured native closed-store verifier now passes six retained completed a7 jobs and nine negative controls, with zero compile warnings/errors and original capture files unchanged. The still-running full job is rejected before authentication; its final movie/store remain unqualified. [Verifier evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/closed-store-verifier-current-a7-14/REPORT.md).

Earlier native value-witness ownership controls pass standalone and with current Mirmir request/timing types in an external component. Those controls alone certify no default Release app capture or timing sample; the later single-request application result retains its separate boundary. [Control evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/value-witness-copy-control-a7-18/REPORT.md).

The native ownership follow-up now validates four real values after ordinary Release completion and successfully prepares/finishes the retained Metal backend. Both readers verify four tiny outputs (12 frames). Exact guards still reject the debugger’s unusable async timing projection; frame capture/process, strict performance and shipment acceptance remain open. Shipping inputs and the original full export are unchanged. [Exact failure and scope](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/native-preparation-ownership-a7-32/REPORT.md).

The exact Release-module compiler check identifies scalar source/array arguments and indirect timing. Native component ownership passes with three exact buffer lifetimes and 12 negative controls. This supports a new entry-capture contract; live Release capture/process, strict performance and shipment acceptance remain open. Shipping inputs are unchanged. [Evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/native-entry-abi-a7-40/REPORT.md).

The current full job now has guarded closing verification prepared: 16 readback rejection controls, actual unfinished-run rejection and APFS clone isolation pass. Its live worker waits for both full readers before normal closure and native authentication of a copied store. Full movie/store and shipment acceptance remain pending. [Evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-closed-store-preparation-a7-39/REPORT.md).

## Earlier source-bound snapshots

[Complete UHD movie readback](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/uhd-movie-readback-closure-01/REPORT.md): 129,600 frames and 259,200,000 valid audio samples pass native and independent readers with preserved declarations. Closed-store native authentication and current-source acceptance remain open. Original physical source2958 has persisted all 213,617 frames and is in checkpoint verification.

The [current remaining-gap review](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/release-gap-research-source67-02/REPORT.md) binds historical geometry source, test-side reader warnings, optimized development correctness and the independent older-source UHD pass. Required native/authentication, current-source suite/platform/model/performance and customer-binary attribution remain unfinished. Version remains 1.7.2 (20); shipping inputs are unchanged.

The older-source UHD app reports completed processing and has published a 9.78 GB movie at 129,600 frames, with matching guest/host copy hashes. Both full movie readers now pass; native closed-store authentication remains pending. Waiting-verifier sanitization, guarded handoff and model-driver preparation controls are retained separately from actual model/minimumOS tests. [Evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/verification-handoff-controls-67-01/REPORT.md).

Prepare the repaired source67/runtime401 minimum-OS and fresh-model gates:55 exact Release files,621 source inputs and447 model payload files verify; the loader/containment control and 11 simulated route fault controls pass. No guest/model/minimumOS case has run. Remove only236,008,375 logical bytes of completed compiler caches, preserving executable identities and original live jobs. [Preparation evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-gates-preparation-67-01/REPORT.md).

Latest candidate: **1.7.2 (20)** on `hrafen/export-readiness`. Share the writer and planner codec constraints with Start/queue preflight, preserving the deterministic engine and selected source/backend. The real CPU/Metal replay and 53 affected tests pass; complete independent HEVC readback matches the baseline. Standard Debug/universal Release build without warnings/errors; all 89 development markers remain excluded. Full shipment qualification is unfinished. [Bound source and evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/export-readiness-01/REPORT.md). A fresh GitHub download of `966b9fa69` now matches all 12,675 files/modes and builds universal Release with zero warnings/errors, contained dependencies and excluded development instrumentation. [Fresh-build evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/export-readiness-fresh-download-01/REPORT.md). Earlier results below retain their own source identities.

The two original Apple model lifecycle gates now have a compiled runner, verified staged payload, stopped fresh-guest clones and slot guards. Neither model test has run. About 1.01GB of completed helper compiler caches was removed with retained binary identities and live-job checks. [Evidence](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/fresh-model-preparation-07/REPORT.md).

Current Debug internal audio-only migration passes two complete AAC/AC-3 fixture cases with native and independent preservation checks. The original checker failure and missing historical exact-fixture boundary remain documented. Version stays **1.7.2 (20)**; shipment acceptance is unfinished. [Evidence](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-audio-only-07/REPORT.md).

Three original current Debug opt-ins pass complete four-track migration, compressed-audio and track-metadata preservation, with full native/independent readback of 213,617 frames per movie, both audio streams, chapters, timing and dates. This is pass-through component evidence; Release upscaling/recovery and broader shipment acceptance remain open. Version stays **1.7.2 (20)**. [Evidence](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-incident-migration-07/REPORT.md).

The [current minimum-macOS package](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-minimum-os-preparation-07/REPORT.md) is prepared offline with exact app/source identities and a compiled native reader. Both running macOS guests are preserved; no new minimum-OS runtime pass is claimed. Version remains 1.7.2 (20).

[Working-copy preparation controls](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-working-capture-controls-07/REPORT.md) pass on host and guest without changing the running app. Full long-run authentication and final readback remain pending; 1.7.2 (20) and shipping inputs are unchanged.

The latest checkpoint preserves [capture controls and external resource observations](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-capture-resource-controls-07/REPORT.md). Small clone controls and identity rejection pass; complete long-run captures, final movies and recovery remain pending. These helpers remain outside the shipping target. Version stays **1.7.2 (20)**.

The current **1.7.2 (20)** default Release passes authored 10-bit VFR process-death recovery on CPU/video range and Metal/full range. Both jobs resume their original 60-frame checkpoints in fresh processes and complete all 72 frames. Complete native and independent readback verifies four reference/recovered movies (288 frames), exact authored intervals and the 2.694-second endpoint. All 231 prior jobs remain unchanged; the store now contains 235 completed jobs. The earlier observer failure remains recorded. Broader shipment acceptance is unfinished. [VFR recovery evidence](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-variable-recovery-07/REPORT.md).

Full-source 4× preparation now has a verified external-backed APFS volume, a native copy-on-write independence probe, and warning/error-free compilation of the current-linked authentication and complete-movie observers. An isolated development-signed app copy has byte-identical executable code after signature removal. Its subsequent private-container launch failed sandbox integrity checks; the later whole-home setup admitted the default Release and its full-source run remains in progress. For the earlier preparation snapshot, application storage routing and complete-job capacity remain unqualified. The earlier 70.5 GB figure belongs to the guest external data volume; the active application container has about 8 GB free on the separate guest system-data volume. [Preparation evidence](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-incident-preparation-07/REPORT.md).

The first current long-VFR recovery observer selected jobs by a reused output basename and failed before sending SIGKILL. The application completed its movie; no recovery is claimed. The retry excludes pre-existing jobs and verifies source/backend/runtime, while retaining the original frame-60 and lease requirements. The corrected retry passes the readback described above. [Original observer failure](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-variable-recovery-attempt-07/REPORT.md).

The current **1.7.2 (20)** default Release passes OpenDML MJPEG/PCM process-death recovery on both CPU and Metal. Each job resumed its original 60-frame checkpoint in a fresh process and completed all 72 frames. All four reference/recovered movies (288 frames) pass complete native and independent readback; all 227 prior jobs remain unchanged, and the final store contains 229 completed jobs. Existing destinations, checkpoint history and runtime bindings remain intact. Long-VFR recovery and broader shipment acceptance remain unfinished. [OpenDML recovery evidence](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-opendml-recovery-07/REPORT.md).

The current **1.7.2 (20)** default Release passes two indexed two-RIFF OpenDML exports (144 frames) and seven authored VP9 variable-cadence exports (63 frames). Complete native and independent readback verifies original clocks, OpenDML PCM audio, VFR endpoints and 8/10-bit color declarations. All prior jobs remain unchanged; the final store contains 227 completed jobs. Recovery and broader shipment requirements remain open. [OpenDML](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-opendml-matrix-07/REPORT.md) · [VFR](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-variable-matrix-07/REPORT.md).

The current **1.7.2 (20)** default Release passes eight CPU/Metal exports covering JPEG 4:2:2/4:4:4 and both PAL DV field orders. Complete native and independent readback verifies 312 output frames; every luma sample in 24 PAL field presentations matches independently confirmed source levels and order. All 211 prior jobs remain unchanged. Broader acceptance remains unfinished. [JPEG/PAL evidence](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-component-matrix-07/REPORT.md).

The current **1.7.2 (20)** default Release passes four actual process-death recoveries for native JPEG and software-decoded H.264/MKV on CPU and Metal. All eight reference/recovered movies (576 frames) pass complete native and independent readback; all 207 prior jobs remain unchanged. Existing destinations survive interruption, and recovery preserves checkpoint history and runtime bindings. These four cases do not close broader recovery or shipment acceptance. [JPEG/MKV recovery evidence](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-input-recovery-07/REPORT.md).

The current default Release passes twelve CPU/Metal exports across six software-decoded formats: MKV/H.264, WebM/VP9, ASF/WMV, MPEG-2 transport stream, MPEG-4 ASP AVI and legacy MJPEG AVI. Complete native and independent checks verify 864 output frames, copied audio payloads, selected transcoded-audio edits and original A/V offsets. All 195 prior jobs remain unchanged. Version remains **1.7.2 (20)**; shipment qualification is unfinished. [Current software matrix](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-software-matrix-07/REPORT.md).

The fully signed physical development host still fails before XCTest connects; no test body executes. The sample is blocked in cache-directory creation and the matching TCC record contains an unresolved removable-volume authorization request. [Original setup failure](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/physical-hosted-admission-04/REPORT.md).

The current default Release also passes ten native-input CPU/Metal exports: VFR H.264, JPEG and progressive/interlaced ProRes. Complete native and independent readers verify all 1,344 output frames, original presentation intervals, copied audio and structural dates. All 185 prior jobs remain unchanged. Version stays **1.7.2 (20)**; full shipment qualification remains open. [Current native matrix](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-native-matrix-07/REPORT.md).

The current **1.7.2 (20)** default Release now passes four actual process-death recoveries for stored and edit-only terminal holds on CPU and Metal. All eight reference/recovered movies (576 frames) pass complete native and independent checks for pixels, timing, PCM audio, structural dates and terminal playback. All 177 prior jobs and 3,568 prior job files remain unchanged; the final store contains 185 completed jobs. These are bounded recovery results; shipment qualification remains unfinished. [Current recovery evidence](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-release-recovery-07/REPORT.md).

Two additional current-source opt-ins pass separately: 2,160 checkpoint commits with exact archive reconstruction/retry, and the physical CPU 4096×2160→8192×4320 allocation gate with all Debug assertions enabled. The checkpoint run preserves all 177 prior jobs. These results do not replace complete-movie qualification or rewrite the failed full-suite result. [Scale controls](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-scale-controls-01/REPORT.md).

Mirmir **1.7.2 (20)** on `hrafen/development-storage-binding` builds in Debug and universal Release with zero warnings/errors. A fresh GitHub download of `d17ae3080` matches all 9,507 files/modes, builds successfully with contained dependencies, and excludes all 89 audited development markers from both Release architectures. [Fresh build](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/fresh-download-storage-binding-01/REPORT.md).

Current hosted storage admission passes 55 tests. The full guest target records **1,185 passed, 4 failed, 21 skipped**, plus eight runtime warnings. The missing-source setup failure passes a separate corrected-input follow-up; the three native cases pass separately on the physical Mac. Two required physical Apple quality opt-ins also pass, with all 483 output frames and audio verified by native and independent readers. All 177 prior jobs remain unchanged. [Hosted results](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/hosted-storage-regression-03/REPORT.md) · [Physical results](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/physical-current-media-04/REPORT.md). **Shipment qualification remains unfinished.**

The preceding journal checkpoint’s **1.7.2 (20)** default Release passes four actual process-death recoveries across CPU and Metal. All eight movies (576 frames) preserve authored timing, PCM audio, dates and recovered/reference pixels under complete native and independent readback. All 169 prior jobs and 3,400 job files remain unchanged. [Recovery evidence](https://github.com/flynn33/Mirmir/blob/hrafen/journal-replay-repair/docs/stabilization/evidence/journal-recovery-06/REPORT.md). A fresh GitHub download of `e2d11afb4` builds universal Release without warnings/errors, with contained dependencies and excluded development instrumentation. [Build evidence](https://github.com/flynn33/Mirmir/blob/hrafen/journal-replay-repair/docs/stabilization/evidence/fresh-download-journal-repair-01/REPORT.md).

The journal repair passes 100 selected component tests and reduces native startup with 169 jobs from 205.2 to 5.2 seconds on the same guest. [Startup evidence](https://github.com/flynn33/Mirmir/blob/hrafen/journal-replay-repair/docs/stabilization/evidence/journal-replay-cache-01/REPORT.md). Full-suite admission remains unsuccessful; physical hosted attempts and the guest's unknown volume property are preserved. [Setup evidence](https://github.com/flynn33/Mirmir/blob/hrafen/journal-replay-repair/docs/stabilization/evidence/hosted-admission-02/REPORT.md). Broader current-source format/recovery, opt-in/platform/feature-length acceptance and historical customer error 11 remain open. **Shipment is not yet qualified.** Earlier results below retain their recorded source boundaries.

The preceding direct-edit repair's default Release passes twelve CPU/Metal exports with both audio policies: **864 frames**, complete native/independent readback, correct stored-versus-edited terminal timing, native held-image playback, and all 157 prior jobs unchanged. Version remains **1.7.2 (20)**. Current-source fresh-process recovery, full-suite qualification, startup scaling and shipment acceptance remain open. [Current Release evidence](https://github.com/flynn33/Mirmir/blob/hrafen/direct-timing-repair/docs/stabilization/evidence/default-release-direct-edit-05/REPORT.md).

A fresh GitHub download of `663e493d8` builds universal **Release 1.7.2 (20)** with zero warnings/errors: all 8,719 files and executable modes match Git, dependency inputs are contained, and development instrumentation is excluded. The preceding terminal-duration Release also passes four actual process-death recoveries with eight fully verified movies (576 frames) and 149 prior jobs unchanged. Those recovery results qualify their recorded predecessor, not the later direct-edit repair. Shipment acceptance remains open. [Fresh build](https://github.com/flynn33/Mirmir/blob/hrafen/direct-timing-repair/docs/stabilization/evidence/fresh-download-direct-edit-01/REPORT.md) · [Predecessor recovery](https://github.com/flynn33/Mirmir/blob/hrafen/direct-timing-repair/docs/stabilization/evidence/terminal-recovery-repair-04/REPORT.md).

The direct-export edit restoration checkpoint is on `hrafen/direct-timing-repair`, version **1.7.2 (20)**. Fifteen original media tests pass; complete native and independent readback preserves the 13-second authored hold, all 72 stored frames and original PCM. Universal Debug and Release build without warnings or errors. Component tests do not establish new-source default Release runtime or shipment acceptance. [Report and preserved evidence](https://github.com/flynn33/Mirmir/blob/hrafen/direct-timing-repair/docs/stabilization/evidence/direct-edit-restoration-01/REPORT.md).

The repair checkpoint retains **26 passing journal component tests** and isolated authenticated snapshot measurements, with original logs and observer sources. No production behavior or version changed: **1.7.2 (20)** remains a stabilization candidate. These Debug component results do not establish Release recovery or shipment acceptance. [Journal evidence](https://github.com/flynn33/Mirmir/blob/hrafen/terminal-duration-repair/docs/stabilization/evidence/journal-components-01/REPORT.md).

A fresh GitHub ZIP of repair checkpoint `fdc116a78` builds universal Release **1.7.2 (20)** with zero warnings/errors. All 8,554 files and modes match Git; dependency inputs are repository-contained, and both Release architectures exclude the audited development markers. [Fresh-download evidence](https://github.com/flynn33/Mirmir/blob/hrafen/terminal-duration-repair/docs/stabilization/evidence/fresh-download-terminal-repair-01/REPORT.md). Full shipment acceptance remains open.

Version **1.7.2 (20)** has a terminal-duration repair checkpoint on `hrafen/terminal-duration-repair`. Twelve default Release CPU/Metal/audio-policy exports (864 frames) pass complete native and independent verification; universal Debug and Release build without warnings or errors. The original failure evidence remains intact. Recovery, broader regression coverage and shipment acceptance remain open. [Repair report](https://github.com/flynn33/Mirmir/blob/hrafen/terminal-duration-repair/docs/stabilization/evidence/terminal-duration-repair-01/REPORT.md). Earlier results below refer to the frozen predecessor where identified.

The terminal-hold matrix found a preservation failure in the unchanged 1.7.2 (20) Release: all four CPU/Metal exports of the stored-hold fixture shorten its media duration from 13 to 3 seconds while retaining a 13-second edit. Original inputs, all twelve completed exports, and a portable failing check are preserved. This is the retained baseline failure; the repair checkpoint above records the subsequent result. Shipment acceptance remains open. [Failure evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-terminal-holds-03/REPORT.md).

The unchanged default Release completed 36 selected-primary edit exports across CPU/Metal and both audio policies. All 72 stored primary frames per movie, retained video/audio/text, raw dates and edits, and native edited pixel order/timing pass verification. All 89 prior jobs remain unchanged. FFmpeg edited playback still disagrees for gaps/scaling; long terminal holds and shipment acceptance remain open. [Edit verification](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-primary-edits-03/observation.json).

The unchanged default Release passes fresh-process VFR recovery across the normal 60-frame boundary on CPU/video range and Metal/full range. All four 10-bit HEVC movies (288 frames) retain every authored interval, the exact 2.694-second endpoint and recovered/reference pixels under complete native and independent readback. All 85 prior jobs remain unchanged. Full shipment acceptance remains open. [VFR recovery evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-variable-recovery-03/observation.json).

The unchanged default Release passes CPU/Metal exports from a genuine indexed two-RIFF OpenDML AVI and Metal recovery after process termination at frame 60, beyond the AVIX boundary. All four final movies (288 frames) pass complete native and independent decoding, matching pixels/timing and preservation of all 144,000 original PCM samples per movie. Prior jobs remain unchanged. Large-file offsets and full shipment acceptance remain open. [Exports](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-opendml-03/observation.json) · [Recovery](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-opendml-recovery-03/observation.json).

The unchanged default Release passes actual process-death recovery for JPEG 4:2:2 on CPU and JPEG 4:4:4 on Metal. All four final movies (288 frames) pass complete native and independent decoding, recovered/reference pixel equality, original timing and all 144,000 PCM samples per movie. The 77 prior jobs remain unchanged. Full shipment acceptance remains open. [JPEG recovery evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-jpeg-recovery-03/observation.json).

The earlier legacy MJPEG AVI matrices do not establish multiple-RIFF OpenDML indexing. The new fixture has independent index/media verification and now passes CPU/Metal application export; Metal process-death recovery also passes, while large-file offsets remain separate. [Container evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/opendml-container-03/REPORT.md).

The unchanged default Release now passes PAL DV process-death recovery on CPU/top-field-first and Metal/bottom-field-first. Both resume the original 60-input-frame checkpoint and finish 152 output frames. All four reference/recovered movies (608 frames) pass complete native and independent decoding, exact field presentation, timing, aspect and structural dates; recovered pixels match their references. All 73 prior jobs remain unchanged. Broader recovery and shipment acceptance remain open. [PAL recovery evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-pal-recovery-03/observation.json).

Eight additional default Release CPU/Metal exports passed for JPEG 4:2:2/4:4:4 and both PAL DV field orders (312 frames). Every luma sample in the 24 PAL field presentations matches independently confirmed source levels. Two invalid-input controls reject admission without changing existing destinations or the 73 retained jobs. Probe diagnostics identify the wrapper error and operation, but do not retain lower error codes; historical customer error 11 remains open. [Component-format evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-components-03/observation.json) · [Rejection and diagnostic evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-rejections-03/observation.json).

The unchanged default Release completed ten native-input CPU/Metal exports (1,344 frames), covering VFR H.264, JPEG and progressive/interlaced ProRes. Seven additional authored VP9 variable-cadence exports (63 frames) passed exact timestamps and terminal duration in 8-bit video range and 10-bit video/full range, including the 8-bit vImage route. Native and independent output readers completed; CPU/Metal pairs matched. These bounded results leave full shipment acceptance open. [Native/VFR evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-native-03/observation.json) · [Authored variable-clock evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-variable-03/observation.json).

The same default Release now also passes twelve short CPU/Metal exports across six software formats (864 frames), plus actual process-death recovery for JPEG/CPU and MKV/Metal. Complete native and independent checks retain exact paired pixels/timing and the verified audio payloads or edit schedules. Existing jobs remain intact; observer failures are recorded. [Format matrix](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-formats-03/observation.json) · [Default Release recovery](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-recovery-03/observation.json).

## Export-boundary checkpoint — November 4, 2026

The original physical 8K allocation opt-in passed against the current Debug library: one CPU frame from 4096×2160 to 8192×4320 with all DEBUG allocation assertions intact. This does not qualify 8K movie processing or performance. [Result](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/current-platforms-03/physical-8k.json).

The additional hosted ProRes/Metal process-death replay passed with 144 frames and 144,000 PCM samples matching the uninterrupted reference under native and independent readers. The unchanged retained two-hour source also passes exact fractional-geometry admission and native delivery against the current Debug library. Its complete current 4× export and historical incident attribution remain open. [Recovery](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/recovery-audio-05/observation.json) · [Retained-source admission](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/current-incident-admission-01/observation.json).

Mirmir **1.7.2 (build 20)** remains a stabilization candidate. Source `ac9aebf1…` builds in default universal Debug and Release without warnings or errors. Both Release architectures exclude all 86 audited development markers. The twelve deterministic engine payloads retain their established hashes.

The frozen production source also completed six default Release exports on macOS 15.4 (576 frames) and two physical Apple quality opt-ins (three final movies, 483 frames), with native and independent readback. A hosted CPU fresh-process recovery replay passed after actual termination; all 72 video frames, 142 AAC packets and 144,000 presented samples matched. The test-only AAC comparison correction retains native non-AAC checks, and the mixed-track and mutation tests both pass. Remaining recovery cases and broader acceptance remain open. [Platform evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/current-platforms-03/observation.json) · [Recovery evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/recovery-audio-05/observation.json).

A fresh GitHub download of source checkpoint `8d93d8e74` built the default universal Release in 303 seconds with zero warnings/errors and package resolution/updates disabled. All 7,804 files and modes matched the commit; strict signature and both-architecture development-exclusion checks passed. This is a build checkpoint, not completed shipment acceptance. [Build receipt](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/export-boundaries-02/github-download-build.json).

The full macOS 26 guest suite executed 1,197 cases: **1,170 passed, five failed, 22 skipped**. Two tests encoded older completion/locking behavior; their corrected assertions passed with six adjacent cases against the unchanged application. The other three native test bodies passed on the physical Mac. The full physical hosted suite has not run; its separate Foundation preflight stopped at removable-volume consent. These scoped results do not turn the original guest run into a full pass.

Direct deterministic export now validates the authenticated processed track before replacing the destination. Verified QuickTime text and MP4 tx3g exports retain terminal subtitle samples. Automatic 4× has a narrowly tested fallback for reproduced Apple startup/first-frame refusals; explicit selections retain their failures.

The 2,160-boundary metadata opt-in passed. Guest external-artifact admission remains failed because Foundation did not identify the volume as external. The exact default Release full UHD run is underway with no final movie verified. Required recovery/platform coverage and historical customer error 11 remain open. **Shipment acceptance is unfinished.**

[Detailed results and retained failures](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/export-boundaries-02/observation.json). Earlier entries below retain their original source identities.

## Apple source buffers — November 4, 2026

Mirmir 1.7.2 (20), source `c8507eaa…`, built in default Debug and universal Release without warnings or errors. On a physical M4 Pro, explicit low-latency super resolution and Automatic completed the previously failing 640×360 movie. On the macOS 26.0 guest, Automatic completed the two whole-asset export cases through MetalFX Spatial after the low-latency processor rejected the first frame. On source `f64a77f4…`, Smooth Motion reported the padded 640×360 geometry as unsupported on this M4 Pro. Five supported sizes produced 55 correctly timed frames. Explicit guest native processing and retention of a terminal subtitle sample remain open. The local candidate’s detailed results are in `docs/stabilization/STATUS.md`.

## Foreground and queued cancellation — November 4, 2026

Source `cacd02cf…` and runtime `d1aae1f0…` prevent a cancelled admission from publishing a job while another worker waits to claim it. Twelve focused tests passed, including cancellation during bookmark registration, a queue journal lock, and independent worker claims. The default Debug and universal Release builds compiled without warnings or errors. All 86 checked development markers are absent from both Release architectures.

The macOS 26.0 guest suite reported 1,146 passes, 13 failures and 22 skips. Apple processing, native JPEG reading and AAC comparisons remain under investigation. A source-inspection test passed on rerun after installation of the checkout used to compile it. The physical Apple M4 Pro with macOS 27.0.1 completed the same low-latency conversion through the current Debug build’s production coordinator.

## Active media storage and JPEG export — November 4, 2026

The **1.7.2 (20)** candidate uses source `46cb5c25…` and canonical runtime `9afe8dea…`. Twenty-nine focused application tests passed without skips. The default Debug and universal Release builds compiled without warnings or errors. The 86 development-marker checks passed on both Release architectures.

On macOS 26.0, both retained JPEG inputs completed deterministic CPU and Metal export and recovery in separate processes. Fifty independent media commands verified the eight outputs. Each preserved 72 frames at 24 fps, all 144,000 PCM samples at 48 kHz, both original language fields and the creation dates. An earlier Metal recovery on the same source stopped with `ENOSPC` during checkpoint publication. Fresh GitHub-download, feature-length UHD and physical Intel acceptance remain open.

## Retained stabilization checkpoint — November 3, 2026

The local candidate remains **1.7.2 (20)**. Internal build-attempt label 29 does
not change the product build number. **Release acceptance is unfinished.**

| Current check | Recorded result and boundary |
| --- | --- |
| Optimized hosted non-UI suite | **1,133 passed, zero failures, 19 opt-in skips**; both real Apple quality-processing/export gates passed. This is the instrumented test host, separate from the default Release executable. |
| Default Debug and universal Release | arm64 and x86_64; **zero compiler warnings/errors**. Signing was disabled for these build checks; they do not establish distribution signing or runtime acceptance. |
| Release development exclusion | All **81** markers absent from both architectures; 76 default Debug and five instrumented-host positive controls; no bundled tests or XCTest. Normal product diagnostics remain separate. |
| Verification tools | **71 passed**, zero failures/errors/skips, including current source/runtime and authenticated tool contracts. |
| Heartbeat classification regression | The original path failed one test with four assertions; two controls passed. After repair, 39 focused tests passed, including explicit user cancellation and preservation of an unrelated engine error. |
| Deterministic engine | Twelve protected engine payloads and the frozen mathematics remain unchanged; historical quality/performance thresholds and locks are retained. |

The production source revision is
`361dc3118cfd09466ec0571d89f92a072236b0571ecadee8bff8b9d6131c6f5a`,
runtime manifest identity
`2040b25f1df6f896ea238ec663d47e38e193bacd0568162dd9e0a236ae3e3cf2`,
and default unsigned Release executable SHA256
`c2424895c05accbb1913724502d58bcf379956b89dab38674e8c6f5524b86c78`.
[Active Source Boundary](Active-Source-Boundary) identifies the compiled graph.

The 19 skips include historical baseline/benchmark captures, explicit fresh-model
and allocation gates, external setup/process phases and saved-artifact replays.
They are not 19 passing tests. Several have separate retained executions;
those records keep their original source/executable and narrower scope.

Retained production software/native format matrices, complete feature movies,
short UHD fresh-process recovery, current full-source component readback and a
bounded macOS 15.4 CPU/Metal publication check remain useful distinct evidence.
Native and independent readers are both used; disagreements and original failed
assertions remain visible. See repository reports for
[format routing](https://github.com/flynn33/Mirmir/blob/main/docs/stabilization/RELEASE_FORMAT_MATRIX.md),
[native formats](https://github.com/flynn33/Mirmir/blob/main/docs/stabilization/RELEASE_NATIVE_MATRIX.md),
[full-source component readback](https://github.com/flynn33/Mirmir/blob/main/docs/stabilization/FULL_SOURCE_COMPONENT_READBACK.md),
and [minimum-OS publication](https://github.com/flynn33/Mirmir/blob/main/docs/stabilization/RELEASE_MINIMUM_OS_PUBLICATION.md).

### Remaining acceptance

The latest full UHD attempt stopped at 1,200 frames after a debugger stop
consistent with lease expiry and produced no qualified full movie. The repaired
replacement attempt is pending. Complete feature-length UHD export and final
movie/resource checks, physical Intel runtime qualification, exact historical
customer error-11 attribution, final source/wiki synchronization and the fresh
GitHub download offline build remain open. A universal build or Rosetta run does
not establish physical Intel GPU qualification. Notarization and Store operations
remain Jim's responsibility.

[Current repository status](https://github.com/flynn33/Mirmir/blob/main/docs/stabilization/STATUS.md)
and the [requirements ledger](https://github.com/flynn33/Mirmir/blob/main/docs/stabilization/requirements.json)
retain the full findings. These wiki updates have not yet been published.

## Historical verification checkpoints

The dated sections below preserve earlier investigations, failures and results.
Their present-tense statements describe those checkpoints, not the current
candidate. In particular, the private-only decoder integration and earlier format
failures are superseded by the production routing and bounded matrices above.

## October 25 continuation

Release remains blocked; every non-UI feature remains in the QA goal. The
frozen runtime8 native baseline passes 745 native Release, 750 Debug, 745 Rosetta
and 745 macOS 15.4 tests, zero failures and 13 opt-in skips each. All 404 Python
checks, reproduced source bindings and local universal archive checks pass.
Exact selections
include all 59 diagnostics/activity tests and exclude the two UI tests. The
minimum-OS HDR repair retains strict metadata checks. Earlier runtime6 failures
remain retained as before-repair evidence.

The fresh 90-minute production export passes full independent decoding:
129600 original picture ordinals in order at exact 24 fps and259200000 PCM16
frames byte-for-byte. The PCM size table is 20 bytes. A separate one-frame 8K
allocation check passes; neither test establishes feature-length 4K throughput.

This baseline includes native iTunes freeform, single-audio AAC gapless
translation, H.264 wrapper and queue receipt repairs. Additional independent
oracles expose Center calibration failure, physical Left chroma misalignment
and H.264 TopLeft native metadata misinterpretation. Their fixes remain private
and under test. A private broad-format importer passes additional workflows but
still needs coherent production packaging, depth/alpha/odd-raster/richer-track
work. Fresh Apple model network acquisition passed on a separate macOS 26 VM;
native session creation then failed with -19730 and zero processed frames.
Physical macOS 26 processing remains unverified. The error-11
incident has no verified causal repair. Source `docs/QA_FOLLOWUP_2026-10-25.md`
lists findings, repairs and specific unverified features. No screen/UI testing,
publication or release is part of this work.

## Later October 25 targeted checks

The real Apple model clear/retry test fails with three assertions before repair
and passes on a separate fresh macOS 26.6.2 factory clone after the backend joins
an existing download instead of restarting it. A separate fresh-VM network
failure returns to DownloadRequired; restoring only that VM's default route
allows retry on the same view model/backend to reach Ready/100%. The final
selected catalog/probe XCTest result is 31 pass,0 fail,2 explicit fresh-model skips,
with no compiler or runtime warnings. These are separate from native quality
startSession -19730 and Store-installed acquisition, which remain unverified.

Terminal UTI queries show MKV/ASF/VOB are excluded by the old movie filter;
OGV is also excluded on 15.4. Selection now uses content probing. No panel or
screen was opened. A private phase-aware progressive candidate completes 24
actual workflows each on host and 15.4, covering all six sites on CPU/Metal.
The strict importer completes 23 full workflows, but odd preview transport,
physical 4:2:2 input conversion, alpha/HDR and richer tracks still need repairs.
Six audio transcodes retain an open unbounded-FFmpeg padding boundary.

New actual-adapter controls show Left chroma shifts in vImage and MPS; Center
controls pass. MPS also changes a constant 110 luma signal at image borders.
Private transform/clamp repairs and expanded independent controls are running.
The original universal Release archive separately passes two-process
prepare/recovery smoke on host, Rosetta and 15.4 (12 frames at 96×72/0.4 seconds).
Its Store-exported counterpart passes signing/profile/payload audit but direct
execution is rejected by AMFI -413. Actual Store-installed execution is not
claimed. A full relocated strict-scalar FFmpeg rebuild succeeds for both
architectures. These checks do not confer current coherent release acceptance.

## Current repair pass: release remains blocked

The shared AVI importer now verifies original packet payloads, corrected H264
presentation order, exact track ends and PCM before exposing a native decode
asset. A new independent 72-picture XCTest fails against the earlier importer
and passes after the clock repair. Both FMP4 and H264 AVI complete CPU and Metal
production upscales, including independent displayed-picture and rational-clock
checks. Atomic private-root creation and namespace/lease locking repair
reproduced concurrent import/clear races. Full runtime6 suites pass 714 Release,
719 Debug and 714 Rosetta tests, with zero failures and 13 existing opt-in skips
each. All 121 affected hash/migration tests also pass in each configuration.
The universal archive passes signature/sandbox/architecture/dSYM checks with
zero compiler warnings/errors. A subsequent queue rerun passes 54 tests and one capture skip in all three
configurations, including AVI pause/resume after deleting the derived input.
The complete format gate passes 16 of 28 workflows, with six inputs failing
both backends. All 397 Python tests have passing results.

CPU loading still authenticates all runtime artifact bytes and provenance but
no longer requires an executable Metal library or device. Durable audio
finalization forwards the prepared transcode hooks and reports actual audio
plan actions. Real durable tests retain the original missing-hook and falsely
Preserved failures plus the repaired exports. Missing-file error boundaries,
source comparison/thumbnail readiness, cache location/lifecycle and malformed
bitstream regressions are included in the functional checks.

The fresh 90-minute H264 AVI workflow is being exercised with a frame-counter
pattern: independent full input decoding proves all 129600 unique frame
ordinals and exact PCM. All video processing finished; finalization exposed
excessive per-PCM-frame SHA hexadecimal formatting. The exact-byte repair
replaces Foundation formatting and batches each canonical record into one
bounded hash update. The suite/archive counts above include this repair;
the October 25 continuation above supersedes that pending-run status. The
slow original run and the runtime6 result are terminal and retained intact. This is a small-raster
duration/finalization check, not feature-length 4K throughput.

Common MKV/WebM/ASF, MJPEG 4:2:2/4:4:4 and MPEG2 transport-stream inputs still
require production repairs. MPEG4 ASP B-frame native decoder creation fails;
broader AVI POC/field/track metadata configurations also remain open. Software
decode feasibility is separate from product integration. The reported code-11
incident has no verified causal repair. The source report
`docs/FINAL_QA_2026-10-24.md` records current results and earlier checkpoints.
Every non-UI feature remains in the active QA goal. No screen/UI testing,
publication or release is part of this work.

## Earlier resumed audit checkpoint

The updated 1.7.2 (20) native Release suite passes 679 tests, with zero failures
and 13 opt-in skips. The repeatable format gate runs fourteen inputs on CPU and
Metal: 12 exports pass independent full decoding, frame/timeline checks and
byte-identical audio; 16 fail across eight inputs. Passing cases on both routes
are H.264 MP4/M4V, MPEG-4 MOV/MP4 and Motion JPEG 4:2:0 MOV/AVI. Header parsing,
PCM/OpenDML wrapper verification and AVI language migration have focused
regressions, including mutation rejection.

Eight inputs still fail: H.264 MKV; MPEG-4 and H.264 AVI; Motion JPEG 4:2:2 and
4:4:4 MOV; MPEG-2 transport stream; VP9 WebM; and WMV ASF. Transport-stream
compressed and decoded inventories also disagree. These are open implementation
defects and release blockers. The reported error-11 incident remains open;
improved diagnostics are not a causal fix. The earlier passing suites did not
exercise these inputs and are not release certification.

Updated Debug passes 684 tests and Rosetta passes 679, each with zero failures
and 13 opt-in skips. A fresh 90-minute production workflow also passes: 129,600 frames, 2,160
segments and 1,036,800,000 identical decoded audio bytes. Its small raster
does not qualify 4K throughput. The source report `docs/FINAL_QA_2026-10-24.md` records exact evidence
and current status. All work remains local; UI testing is excluded by the owner.

## Earlier 1.7.2 QA checkpoint

The local candidate is **1.7.2 build 20**. Native Debug passed 675 tests,
final native Release passed 674, and verified x86-64 Release passed 673. Each
suite has zero failures and 13 opt-in skips. Final affected-area reruns pass
51 tests each in Debug and x86-64 Release. All 389 distinct Python tests have
passing results after binding rechecks. Final multitrack H.264, HEVC and ProRes
workflows retain all 72 video frames, both audio streams and two chapters, with
independent complete decoding and exact audio comparisons. The 66-, 156-, and 157-frame
strict CPU/Metal movie cases pass in all three suites after the writer repair.
Five further x86-64 repetitions, including both backend repeats, verify 20
completed movies with identical decoded frames. Release
clearance remains on hold for remaining acceptance checks. The October 24
x86-64 reproduction exposed arrival-sensitive H.264 B-frame decisions; a
writer-only control and failing-before/passing-after pacing regression support
the fixed deterministic H.264 ordering policy. The current
runtime source closure passes after two byte-identical builds. New export
regressions exercise untagged H.264 plus H.264/HEVC/ProRes 422 input on both
deterministic routes. Native UI testing reproduced a deleted-snapshot failure
in completed-job Compare; the view-model handoff is repaired and regression
tested. Full candidate results and acceptance gaps are recorded in
`docs/FINAL_QA_2026-10-24.md` in the local source checkout. Historical results
below retain their original identities and do not qualify this candidate.

The follow-up audit includes every non-UI feature through terminal/Xcode tests.
The owner excluded screen, desktop-control, and manual UI checks. The earlier
native automation failure is no longer an audit blocker.

Additional regressions reproduce and repair raw MP4 chapter-list loss during
MOV finalization and missing backend cleanup on preparation cancellation and
early output rejection. Canonical metadata equality remains strict. Terminal
workflow self-tests now use the real Xcode dependency graph with their original
assertions intact. Supported-geometry VideoToolbox tests distinguish actual
exports from exact unavailable-method responses.

Physical Intel, minimum macOS 15.4, feature-length throughput, and Store
installation/distribution are separate unverified environments or evidence.
The reported code-11 incident remains open. Source diagnostics support the
continuing investigation; no causal fix has been established. A local universal development archive is structurally audited and
has not been exported or uploaded. See the source report for final counts,
found/fixed/not-fixed outcomes, and evidence paths.

## Historical 1.7.1 main-window correction

The October 16 source identity was **1.7.1 build 19**. Native menu lifecycle, version
alignment, and the development-signed universal Release build passed. Full
native Debug passed 661 tests with zero failures and 13 skips; Release passed
656 tests with zero failures and 13 skips. Both xcresults reported no runtime
warnings, and both build/test logs contain zero compiler warnings/errors.
The historical engine results below retain their
original artifact identities. See
[Window Lifecycle](Window-Lifecycle) for the manual verification procedure.

## Historical 1.7.0 finish-stage repair verification

The October 7 source and repaired installed app were **1.7.0 build 17**. The
repair verification is:

| Check | Observed result |
| --- | --- |
| Full native My Mac Debug suite | 658 passed, 0 failed, 12 explicit opt-in skips |
| Fresh full native My Mac Release suite | 653 passed, 0 failed, 13 opt-in skips; 666 total; no runtime warnings; 176.671 seconds |
| Complete migration suite | 102 passed, 0 failed, 0 skipped |
| Universal signed Release app | arm64 and x86_64; warnings treated as errors; zero compiler warnings/errors; strict signature verified |
| Actual repository Xcode build | Any Mac (arm64, x86_64) Build Succeeded at 5:55 PM on October 7; unfiltered Issue Navigator shows No Issues |
| Full saved-job production finalization | Original plan/runtime binding accepted unchanged; all 2,470 segments and 148,176 frames finalized and published in 266.697 seconds |
| Independent published-movie checks | All 148,176 video, 289,696 AAC and 193,130 AC3 packets, exact timing/edits, both audio names, and 14 chapters preserved |
| Complete decoded audio | Both tracks match the source PCM byte for byte |
| Native playback checks | Beginning, middle and end seek/decode at 3840×1632; QuickTime opened and displayed a decoded scene after seeking |
| Installed app readback | Exact signed executable identity; native About 1.7.0 / Build 17; idle ready Metal route |

The fresh Release suite used the current project settings with persistent
warnings as errors and an isolated, separately identified signed sandbox test
host. It does not identify or repair the earlier retained decoded-H.264 parity
incident.

The original source, checkpoint and request hashes are unchanged. App and cache
backups remain preserved, and the historical queue record remains contained.
Recovery used the completed GPU cache. A fresh full GPU render, matched
whole-movie throughput, continuous playback, and audible speaker playback were
not repeated. The separate retained Release decoded-parity incident, runtime
source-identity gate and frozen P06 capture-tool source-pin mismatch remained
open. The capture-pin mismatch was also reproduced at the pre-repair HEAD;
qualification contracts were not changed. See
[Deterministic Finalization Repair](Deterministic-Finalization-Repair) and
[portable evidence](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/end-finalization-repair-2026-10-07).

## Earlier 1.7.0 spatial verification — October 7, 2026

Spatial-candidate receipts preceded version alignment; the earlier publication
build receipts are separate from the finish-stage repair above. The retained
evidence is:

Fresh 1.7.0 (17) native Debug/Release test builds and the universal production
Release build succeeded with zero compiler warnings or errors. The signed app
reports 1.7.0 (17), keeps `com.mirmir.app`, contains arm64 and x86_64, and passes
strict/deep signature verification. The actual repository project built in
Xcode for **Any Mac (arm64, x86_64)** at 2:04 PM on October 7; the unfiltered
Issue Navigator was empty. These build results are separate from the retained
strict parity failure and runtime source-identity issue.

At that earlier October 7 spatial-publication check, **1.6.0 (16)** was still
installed and its full-length job remained active. The separate validation
build did not replace it then. The later finish-stage repair installed and
launched **1.7.0 (17)** as recorded above.

The fresh default **1.7.0 (17)** Debug suite passed **635 tests, zero failures,
six skips** (641 total). Fresh default Release passed **630 tests, zero failures,
six skips** (636 total). Both report no runtime warnings. These passing runs do
not identify or repair the earlier decoded H.264 parity incident. A separate explicit
4096×2160 → 8192×4320 one-frame CPU allocation gate passed **1/1**, with no
failures, skips, or reported runtime warnings. This is an allocation check on
the CPU path; it does not qualify 8K Metal or movie throughput. See the
[publication receipt](https://github.com/flynn33/Mirmir/blob/main/docs/v4/evidence/spatial-parallelism-2026-10-07/publication-verification.json).

Independent actual pre-change/current optimized binaries confirmed the spatial
stage improvement across ten alternating pairs after five warmups:
99.776 → 12.518 ms (**7.971×**) at 3840×1632 and 21.922 → 3.175 ms (**6.905×**)
at 1920×816, with equal pixels, controls, and cross-binary output digests.
Ferris remained active with no build/test overlap. The original five-pair 8.91×
observation is retained separately; neither measurement guarantees movie
speedup. See
[independent validation](https://github.com/flynn33/Mirmir/blob/main/docs/v4/evidence/spatial-parallelism-2026-10-07/INDEPENDENT_VALIDATION.md)
and [raw receipt](https://github.com/flynn33/Mirmir/blob/main/docs/v4/evidence/spatial-parallelism-2026-10-07/independent-validation.json).

| Retained pre-version candidate check | Observed result |
| --- | --- |
| Full native Debug | 635 passed, 0 failed, 6 opt-in skips |
| Full native Release | 630 passed, 1 strict decoded H.264 parity failure, 5 opt-in skips |
| Failure trace | All 156 pre-encoder frames match; decoded ordinals 125–148 and 154 differ; four traced repeats match; cause unknown |
| Spatial conditioning | 3840×1632 median 91.325 ms serial / 10.248 ms with 14 workers, 8.91×, five alternating pairs after warmup; exact pixels and controls |
| Forced spatial reference coverage | All 256 ASH states, uneven stripes, boundary impulses, extrema/ties, degenerate dimensions, invalid inputs/cancellation, reused and concurrently copied workspace, native movie planes |
| Development-unsealed quality capture | 840/840 baseline candidate/ablation artifacts identical; same quality evaluation; 64×48 planes remain serial |
| Runtime source identity | Exit 2; current source closure remains unbound |
| Runtime-production attempt | Stale frozen capture-observer source/size locks; 16 of 17 checks passed; assets/trust constants unchanged |

The strict parity assertion remains in place. Fresh Debug and Release suites
passed as recorded above; the earlier failed run remains unexplained. No new
sealed M7 selection, feature-length stability, or whole-movie speedup is claimed. The unmodified quality evaluator retains
`releaseQualityGatePass=false`; this development replay lacks packaged/natural
eligibility and uses historical P05 timing inputs. It does not exercise the
parallel path, whose native forced-worker tests provide separate exact parity
coverage. Historical seals and the adopted M7 scope remain intact.

See [Deterministic Spatial Parallelism](Deterministic-Spatial-Parallelism),
[portable receipts](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/spatial-parallelism-2026-10-07),
and [current qualification status](https://github.com/flynn33/Mirmir/blob/main/docs/v4/CURRENT_QUALIFICATION_STATUS.md).

## Historical 1.6.0 verification — October 6, 2026

The historical source target was **1.6.0 build 16**. Final native Debug and Release
suites passed on macOS 27.0.1, `arm64`, **My Mac**. The universal Release app
build passed for `arm64 x86_64`. Both test-build logs and the universal build
log contain zero compiler warnings and errors; warnings were treated as errors.
Source was published on `main` at
[817f1f2](https://github.com/flynn33/Mirmir/commit/817f1f2f56f5b59a5d36818505c368e12069bf48)
through [PR #50](https://github.com/flynn33/Mirmir/pull/50), which contains signed
implementation [ebde383](https://github.com/flynn33/Mirmir/commit/ebde38364a2582b6a601c00830c6faac4d3ae07e).
Attribution and roadmap checks passed, and Jim Daley merged without an admin
bypass. These results document source publication; binary distribution remains
separate. The verified scope includes:

- warning-free macOS **My Mac** Debug tests and universal Release build;
- exact serial/parallel matching, worker limits, candidate ties, scene cuts,
  repeatability, checkpoint/resume, and sequential frame history;
- narrow short-NTSC metadata recognition while preserving rejection of
  nonadjacent decoded timestamps, contradictory rates, and coarse clocks;
- preserved pass-through PCM sample clocks, exact planned edit boundaries,
  fractional-rate native clocks, unchanged non-PCM clock selection, and checked
  movie-clock overflow;
- real finalized deterministic CPU/Metal jobs with independent decoded-frame,
  exact timing, dimensions, and preserved-audio checks; and
- processing activity ownership through planning, processing, finalization,
  resume, and recovery, with release on success, pause, cancel, and failure.

The installed `/Applications/Mirmir.app` was verified on October 6 as
**1.5.0 (15)**. The historical **1.6.0 (16)** validation bundle was separate and does
not replace that installation.

Mirmir is a macOS target; iOS Simulator destinations are incompatible. The M7
headless frame simulator remains a separate qualification harness. See
[Deterministic Motion Parallelism](Deterministic-Motion-Parallelism).

Native controls reproduced the 66-frame PCM completion failure independently
of motion matching: a 22,500-tick movie clock exposed 132,131 of 132,132 PCM
samples and the exact failing sample-stream digest. A 720,000-tick clock plus
planned PCM edit reapplication preserved all samples, the source digest, and
the declared movie end. These controls establish the mechanism. The corrected
native production workflow then passed its 1080p-to-4K completion test. See
[Media Clock Conversion Policy](Media-Clock-Conversion-Policy).

| Historical October 6 check | Observed result |
| --- | --- |
| Native production durable workflow | 1 passed, 0 failures in 22.0 seconds; synthetic 66-frame 1920×1080 source to 3840×2160 MOV using deterministic Metal, two committed segments, 66 output encoded/decoded frames, one audio track reported preserved |
| Independent production output | 35/35 ffprobe/ffmpeg checks passed: 66 decoded frames, 4K geometry, NTSC ordinal timing, BT.709 metadata, and all 132,132 PCM samples with identical decoded bytes |
| Optimized motion analysis | Five paired measurements per geometry with 14 workers; serial/parallel median ratios 6.456580× at 1920×816 and 6.477273× at 3840×1632; complete fields identical |
| Final full Debug suite | 633 total: 628 passed, 0 failed, 5 opt-in skips |
| Final full Release suite | 628 total: 623 passed, 0 failed, 5 opt-in skips |
| Universal Release application | Build succeeded; 1.6.0 (16), `arm64 x86_64`, signature verified, no embedded XCTest bundle |
| Build diagnostics | Warning-as-error builds; zero compiler warnings and errors in both test-build logs and universal build log |
| October 6 Xcode Issue Navigator | Visual status unverified; no current **No Issues** display is claimed |

The production check uses a short generated NTSC/PCM fixture and does not
establish full-movie throughput or a restored one-hour completion time. The
motion ratios cover only motion analysis. Raw timings and scope are in the
[benchmark receipt](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/motion-parallelism-2026-10-06).
The [native production receipt](https://github.com/flynn33/Mirmir/blob/main/docs/v4/evidence/motion-parallelism-2026-10-06/PRODUCTION_JOB.md)
links the retained independent validation. Raw source/output video timestamps
match at 62 of 66 ordinals; four differ by one 90 kHz tick while each remains
the immediate floor or ceiling of the same exact NTSC ordinal. The report
retains those differences and admits no general timestamp tolerance.

An earlier untraced Release run of the 157-frame job produced a decoded H.264
mismatch whose cause remains unexplained. Later traced CPU/Metal runs and
repeats decoded identically. Strict checks were retained, and the final full
Debug and Release suites passed. This remains a qualification boundary; these
results do not establish completion or throughput for the unfinished full movie.

## Historical 1.5.0 verification

The historical source target **1.5.0 build 15** was published at signed source commit
[`cc0f9b2e47e212d9a98c7b28dad906ed2ec0e0ea`](https://github.com/flynn33/Mirmir/commit/cc0f9b2e47e212d9a98c7b28dad906ed2ec0e0ea).
Fresh verification on October 4, 2026:

| Historical 1.5.0 check | Observed result |
| --- | --- |
| Clean full macOS Debug scheme | 598 total: 594 passed, 0 failed, 4 existing opt-in skips |
| Clean universal Release build | Passed for `arm64 x86_64` |
| Build diagnostics | Debug and Release logs each contain 0 errors and 0 warnings |
| Xcode project UI | Correct GitHub project showed **Build Succeeded** and **No Issues** at 13:09 |
| Version tests | 9/9 passed |
| Roadmap tests | 5/5 passed |
| Source attribution workflow | [Run 37224011299](https://github.com/flynn33/Mirmir/actions/runs/37224011299) passed for `cc0f9b2` |
| Source roadmap workflow | [Run 37224011347](https://github.com/flynn33/Mirmir/actions/runs/37224011347) passed for `cc0f9b2` |

The project omits unused App Intents metadata-extraction tasks. These are
source/build checks; no 1.5.0 archive or replacement of the installed app was
performed.

The update covers validated journal-history reuse and revision fences, sparse
active-work telemetry and progress, Mach CPU conversion, cumulative segment
phase fields, and NV12/P010 invalid-input validation with CPU/Metal parity.
Full-source hashing still occurs at each segment boundary. No matched
full-length throughput run or official DV4-002 performance receipt is claimed.
The historical hot-path benchmark replay remains 12 of 13 passing with an
engine-source manifest mismatch. Separately,
`repository_identity_v4.verify_runtime_bundle` rejects both this tree and the
unchanged 1.4.5 commit with `runtime source revision does not match production
source closure`. This was unresolved at that checkpoint; the October 24 source-identity rebuild is recorded above.
Runtime assets and historical benchmark evidence were not resealed.

The isolated optimized append harness used 7,999 exported records in a
14,485,728-byte journal and measured three durable appends per version.
Mean append wall time fell from 5.23475 seconds to 5.23086 milliseconds. The
paired 1920×816 → 2880×1224 NV12 scaler medians changed from 20.137 to
17.516 milliseconds for CPU and from 15.761 to 12.563 milliseconds for Metal.
The append harness verified byte-identical journals and counters; the scaler
harness verified equal visible output, including CPU/Metal equality. These are
isolated operation measurements, not full-engine or full-movie throughput.
Commands, source bindings, and local result paths are recorded in
[current qualification status](https://github.com/flynn33/Mirmir/blob/cc0f9b2e47e212d9a98c7b28dad906ed2ec0e0ea/docs/v4/CURRENT_QUALIFICATION_STATUS.md).

The tables below retain their historical 1.4.3 scope. The 1.4.5 source checkpoint
was `3a1b3481a19106d895306c2f20b0833d27fabc9e`; the 1.4.1 documentation
checkpoint was `bccf212974d1fab8149978b648674b7051d80de0`; the earlier
clock-policy repair checkpoint is
`888085816b22bb2624e8b45a45d9a4f15adeba85`.

| Gate | Result |
| --- | --- |
| Site-057 exact-source regression | `testRavenForgeSite057ExactRepresentableEndIgnoresDistinctContainerBoundary` passes for the checked-in 241-frame source fixture |
| Independent terminal completeness | `testRavenForgeExactClockTerminalCompletenessRejectsMissingFinalSourceSample` accepts ordinal 240 of 241 and rejects ordinal 239 with `decoded 240 of 241 source samples` |
| Finalization boundary | `testFreshTerminalSourceCompletenessFailureStopsBeforeFinalization` verifies that an incomplete terminal segment cannot reach finalization |
| Publication recovery boundary | `testCoordinatorLaunchReconcilesPostRenameProcessTermination` verifies terminal completeness is revalidated during recovery |

Version 1.4.3 build 12 is published at source commit
[`379cfc2cab749f97ecbde725c409787e7e4fc4af`](https://github.com/flynn33/Mirmir/commit/379cfc2cab749f97ecbde725c409787e7e4fc4af).

| Historical 1.4.3 source gate | Observed result |
| --- | --- |
| Named site-057 regression | 1 passed, 0 failed; the same asset and test fail with `admittedBoundaryNotAdjacent` under policy source from `1298fef03d4273d40c0d60df8146956c6ce1b740` |
| Full macOS Debug scheme | 590 total: 586 passed, 0 failed, 4 explicit opt-in skips |
| Repository Python contracts | 388/388 passed; 0 failures, errors, or skips; 27/27 commands exited zero |
| Universal Release analysis | Succeeded with `ARCHS=arm64 x86_64` and warnings treated as errors |
| Short-source production workflow | Named test passed; independent postvalidation passed 66/66 with 241 source/output video frames and 470 source/output audio packets; output the retained local `durable-workflow-output.mov` |
| Development diagnostic exports | JSON and Markdown journal exports plus current-process App Logs JSON were written by the built application's Diagnostics controls and validated |

These results apply to the historical 1.4.3 source. Application building, signing,
notarization, installation, and distribution remain owner actions. The
separate historical 1:43 large-media qualification remains open.

The historical 1.4.3 P06 bundle binds semantic runtime-manifest identity
`b58b8e53d083b0f15d9a3027c2f043f07f1657a029cbd6303484a25e4d1789c5`,
production-source revision
`3f0ef7491ee543409a32d3f5d38c5d67180bebb871e1affd32943b4412faf720`, and
builder-source identity
`a7ff1bba43dd090b04a39d9098a69a11843a19cc58dc5e7ac7b48a1941d975de`.

## Historical 1.4.2 verification

| Historical check | Result |
| --- | --- |
| Full 1.4.2 macOS Debug result bundle | 543 total: 540 passed, 0 failed, 3 expected opt-in skips |
| 1.4.2 isolated cache fixture | Completed, failed, cancelled, paused, and contained jobs; finished, unfinished, row, and Clear Cache operations removed journal records and owned files; zero counts enabled the location gate |
| Historical 1.4.1 full serial macOS Debug scheme | 540 total: 537 passed, 0 failed, 3 expected opt-in skips |
| Focused timing and conventional-media run | 23 passed, 0 failed, 0 skipped |
| Earlier timing declarations plus the three initially failing cases | 10 passed, 0 failed, 0 skipped; source-level evidence only |
| Earlier exact media-clock coverage | Ferris quarter-tick rational, frame-148175 start, exact terminal boundary, nonterminal lookahead, and two-tick rejection passed; it did not cover an exact value paired with a distinct nonadjacent container boundary |
| Conventional and Deterministic multi-audio regressions | Passed in the 1.4.2 full scheme |
| Historical Ferris job | Before the owner-authorized October 1 cache clear: approximately 91 GB, 148,140 committed frames, and 36-frame terminal remainder; not resumed or completed; cached checkpoint, segments, and recovery lock have since been removed |
| Compare/Upscale product split regressions | Passed in the 1.4.2 full scheme |
| Local build-10 archive | Universal `arm64`/`x86_64`, Apple Distribution signed, strict signature verification passed; not uploaded or notarized |
| Local build-11 archive | Universal `arm64`/`x86_64`, Apple Distribution signed, strict signature verification and executable/dSYM UUID checks passed; not uploaded or installed |

After the isolated fixture passed, an owner-authorized maintenance run removed 18
finished and four unfinished live records and cleared owned cache data through
the same view-model methods. The then-installed 1.4.1 build-10 app reopened the
same root with zero jobs and **Choose Location…** enabled. It was not replaced
during that maintenance. The build-10 and build-11 archives remain historical.
The installed `/Applications/Mirmir.app` was checked on October 4 as 1.4.5 (14);
it was not replaced by the historical 1.5.0 source update.

The historical installed-app job failed at
`dv4_timing_054_cm_time_not_exactly_representable` while processing the final
36 frames. Version 1.4.1 reconstructs nominal frame starts on the exact cadence.
Version 1.4.3 applies the corrected shared rule: every exactly representable
value is returned directly, and only an incommensurate value consults an
adjacent admitted boundary. Missing-frame detection is a separate
encoded-sample inventory check in the durable coordinator.

The shared `Mirmir` scheme runs the application and `MirmirTests` target:

```sh
xcodebuild test -project Mirmir.xcodeproj \
  -scheme Mirmir \
  -destination 'platform=macOS'
```

Read the resulting `.xcresult` summary directly. Unit and view-model coverage
does not replace manual packaged-application review or further large-media
qualification.

## Version 1.3.2 conformance remediation

Real-file validation reproduced the reported MP4 failure and verified the
corrected output with 241 H.264 packets, 470 AAC packets, and one MJPEG
auxiliary-video packet retained at their original durations and time bases.
Focused regression coverage now binds exact processed-video media origins and
edit-map timescales, AAC MP4-to-MOV wrapper semantics, decoded cadence, legal
video-range excursions, P010 packing, destination-directory temporary-file
identity, durable original basenames, and immediate paused-job resume.

The canonical P06 builder reproduced its 12-artifact bundle twice. Repository
identity replay verified 304 evidence references, the production loader
accepted that checkpoint's manifest/source/builder identities, and a same-length
artifact mutation was rejected. See the
[source evidence](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/1.3.2-conformance-remediation-2026-09-23).

That 493-test source run, non-distribution universal build, and P06 identity are a
historical 1.3.2 baseline. They must not be reported as the current 1.7.2 result.

## Hosted control replay

At historical source commit `5addbee99674c08869ab010dec3d4c6988c40549`, the
[deterministic v4 identity workflow](https://github.com/flynn33/Mirmir/actions/runs/35897082546)
completed successfully in 16 minutes 12 seconds on the `macos-15` runner with
Xcode 26.2 build 17C52 selected explicitly. It passed 35 identity tests and
331 release-qualification control tests, then replayed the checked-in
repository identities, reproduced the trust root, built and loaded a fresh P06
runtime, loaded the production P06 bundle, and replayed the ASH algebra
certificate. The separate
[attribution-policy workflow](https://github.com/flynn33/Mirmir/actions/runs/35897072214)
also passed for the same source commit.

This hosted replay proved that the 1.3.2 qualification controls and checked-in
identities executed under the frozen toolchain. It does not replace either the
completed simulator candidate-selection evidence below or the current 1.7.2
source qualification described above.

## Prepared-candidate control snapshot

For source commit `36b749d20b173eb324385cdae552a9698d5d74b9`, the focused
qualification suites completed **205 of 205 tests**:

| Suite | Result |
| --- | ---: |
| Candidate provenance | 39/39 |
| Media | 44/44 |
| Recovery | 11/11 |
| Release runner | 2/2 |
| Packaged-candidate support | 3/3 |
| Evidence assembler | 17/17 |
| Central release qualifier | 58/58 |
| Performance unit tests | 31/31 |

Repository identity, semantic self-test, trust-root regeneration, and policy
scans also passed. These historical results verify code and evidence machinery;
the later simulator run below supplies the final M7 candidate metrics.

## Archive audit

The local 1.4.1 build 10 archive at
the retained local `Mirmir-1.4.1-10-TestFlight.xcarchive`
packages `com.mirmir.app` with `arm64` and `x86_64` slices. It is signed by
Apple Distribution for team `9AQ2C2838M`, retains the sandbox, app-scoped
bookmark, and user-selected read/write entitlements, and passes strict
signature verification. It has not been uploaded, notarized, installed over
the owner’s local application, or asserted as shipped. The previously
documented Desktop path is not present.

The 1.3.0 build 3 archive is universal arm64/x86_64, Developer ID signed,
Hardened Runtime enabled, sandboxed, and bound specifically to source commit
`36b749d20b173eb324385cdae552a9698d5d74b9`. Strict signature and
packaged-source identity checks passed. It is intentionally in a
pre-notarization state.

## Completed M7 simulator qualification

The revised M7 contract compares five locked simulator candidates against the
frozen P05 baseline, applies the quality and processing-time gates, and selects
the highest-ranked eligible candidate deterministically. The run at source
commit `ce780af87107d90142d860f328dca4a72fea3047` selected `candidate_v4`.

| Measurement | Required | Result |
| --- | ---: | ---: |
| Quality index | at least 105 | 122.792052 |
| Paired 95% bootstrap lower bound | at least 105 | 122.312761 |
| Total processing-time ratio | at most 0.80 | 0.025213 |
| Median processing-time ratio | at most 0.80 | 0.026859 |
| p95 processing-time ratio | at most 0.80 | 0.030117 |
| Total processing-time reduction | at least 20% | 97.478689% |

The full
[M7 evidence directory](https://github.com/flynn33/Mirmir/tree/ced723ef7f2304083356d41e14b3cd58d89f55d9/docs/v4/evidence/m7-simulation-selection-2026-09-21)
contains the sealed inputs, raw captures, reports, source/toolchain bindings,
and manifest needed to replay and verify the decision. The manifest seals
1,372 artifacts.

## Scope boundary

M7 is satisfied by simulator execution, measurement, and deterministic
selection of the best eligible candidate. Physical-device execution,
notarization, shipping, and distribution are not M7 requirements. The result
therefore proves the stated simulator quality and processing-time targets; it
does not claim hardware performance, Apple acceptance, Gatekeeper behavior, or
public release.

The Developer ID archive audit above remains useful historical release-tooling
evidence. If the owner later undertakes notarization or distribution, those
activities require their own contemporaneous evidence and do not reopen M7.

Contracts:
[current qualification status](https://github.com/flynn33/Mirmir/blob/cc0f9b2e47e212d9a98c7b28dad906ed2ec0e0ea/docs/v4/CURRENT_QUALIFICATION_STATUS.md)
and
[development diagnostics](https://github.com/flynn33/Mirmir/blob/cc0f9b2e47e212d9a98c7b28dad906ed2ec0e0ea/docs/DEVELOPMENT_DIAGNOSTICS.md).

Current build 21 default Debug, Release and Archive compile without warnings/errors. The Archive is arm64 only, strictly signed, sandboxed and has no debugger entitlement. Verification-tool tests preserve historical replay separately; current release consumers use explicit arm64 policy while historical contracts retain their original scope. [Source evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/apple-silicon-only-78/REPORT.md).

Development cleanup removed 85 closed intermediate/index directories (19,238,082,556 logical bytes), retaining source, products, archives, jobs, media and VM disks. This is a logical file total, not a physical disk-reclamation claim.
