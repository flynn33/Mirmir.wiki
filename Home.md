# Mirmir

The direct-export edit restoration checkpoint is on `hrafen/direct-timing-repair`, version **1.7.2 (20)**. Fifteen original media tests pass; complete native and independent readback preserves the 13-second authored hold, all 72 stored frames and original PCM. Universal Debug and Release build without warnings or errors. Component tests do not establish new-source default Release runtime or shipment acceptance. [Report and preserved evidence](https://github.com/flynn33/Mirmir/blob/hrafen/direct-timing-repair/docs/stabilization/evidence/direct-edit-restoration-01/REPORT.md).

The repair checkpoint retains **26 passing journal component tests** and isolated authenticated snapshot measurements, with original logs and observer sources. No production behavior or version changed: **1.7.2 (20)** remains a stabilization candidate. These Debug component results do not establish Release recovery or shipment acceptance. [Journal evidence](https://github.com/flynn33/Mirmir/blob/hrafen/terminal-duration-repair/docs/stabilization/evidence/journal-components-01/REPORT.md).

A fresh GitHub ZIP of repair checkpoint `fdc116a78` builds universal Release **1.7.2 (20)** with zero warnings/errors. All 8,554 files and modes match Git; dependency inputs are repository-contained, and both Release architectures exclude the audited development markers. [Fresh-download evidence](https://github.com/flynn33/Mirmir/blob/hrafen/terminal-duration-repair/docs/stabilization/evidence/fresh-download-terminal-repair-01/REPORT.md). Full shipment acceptance remains open.

Version **1.7.2 (20)** has a terminal-duration repair checkpoint on `hrafen/terminal-duration-repair`. Twelve default Release CPU/Metal/audio-policy exports (864 frames) pass complete native and independent verification; universal Debug and Release build without warnings or errors. The original failure evidence remains intact. Recovery, broader regression coverage and shipment acceptance remain open. [Repair report](https://github.com/flynn33/Mirmir/blob/hrafen/terminal-duration-repair/docs/stabilization/evidence/terminal-duration-repair-01/REPORT.md). Earlier results below refer to the frozen predecessor where identified.

The terminal-hold matrix found a preservation failure in the unchanged 1.7.2 (20) Release: all four CPU/Metal exports of the stored-hold fixture shorten its media duration from 13 to 3 seconds while retaining a 13-second edit. Original inputs, all twelve completed exports, and a portable failing check are preserved. This is the retained baseline failure; the repair checkpoint above records the subsequent result. Shipment acceptance remains open. [Failure evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-terminal-holds-03/REPORT.md).

The unchanged default Release completed 36 selected-primary edit exports across CPU/Metal and both audio policies. All 72 stored primary frames per movie, retained video/audio/text, raw dates and edits, and native edited pixel order/timing pass verification. All 89 prior jobs remain unchanged. FFmpeg edited playback still disagrees for gaps/scaling; long terminal holds and shipment acceptance remain open. [Edit verification](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-primary-edits-03/observation.json).

The unchanged default Release passes fresh-process VFR recovery across the normal 60-frame boundary on CPU/video range and Metal/full range. All four 10-bit HEVC movies (288 frames) retain every authored interval, the exact 2.694-second endpoint and recovered/reference pixels under complete native and independent readback. All 85 prior jobs remain unchanged. Full shipment acceptance remains open. [VFR recovery evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-variable-recovery-03/observation.json).

The unchanged default Release passes CPU/Metal exports from a genuine indexed two-RIFF OpenDML AVI and Metal recovery after process termination at frame 60, beyond the AVIX boundary. All four final movies (288 frames) pass complete native and independent decoding, matching pixels/timing and preservation of all 144,000 original PCM samples per movie. Prior jobs remain unchanged. Large-file offsets and full shipment acceptance remain open. [Exports](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-opendml-03/observation.json) · [Recovery](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-opendml-recovery-03/observation.json).

The unchanged default Release passes actual process-death recovery for JPEG 4:2:2 on CPU and JPEG 4:4:4 on Metal. All four final movies (288 frames) pass complete native and independent decoding, recovered/reference pixel equality, original timing and all 144,000 PCM samples per movie. The 77 prior jobs remain unchanged. Full shipment acceptance remains open. [JPEG recovery evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-jpeg-recovery-03/observation.json).

The unchanged default Release now passes PAL DV process-death recovery on CPU/top-field-first and Metal/bottom-field-first. Both resume the original 60-input-frame checkpoint and finish 152 output frames. All four reference/recovered movies (608 frames) pass complete native and independent decoding, exact field presentation, timing, aspect and structural dates; recovered pixels match their references. All 73 prior jobs remain unchanged. Broader recovery and shipment acceptance remain open. [PAL recovery evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-pal-recovery-03/observation.json).

Eight additional default Release CPU/Metal exports passed for JPEG 4:2:2/4:4:4 and both PAL DV field orders (312 frames). Every luma sample in the 24 PAL field presentations matches independently confirmed source levels. Two invalid-input controls reject admission without changing existing destinations or the 73 retained jobs. Probe diagnostics identify the wrapper error and operation, but do not retain lower error codes; historical customer error 11 remains open. [Component-format evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-components-03/observation.json) · [Rejection and diagnostic evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-rejections-03/observation.json).

The unchanged default Release completed ten native-input CPU/Metal exports (1,344 frames), covering VFR H.264, JPEG and progressive/interlaced ProRes. Seven additional authored VP9 variable-cadence exports (63 frames) passed exact timestamps and terminal duration in 8-bit video range and 10-bit video/full range, including the 8-bit vImage route. Native and independent output readers completed; CPU/Metal pairs matched. These bounded results leave full shipment acceptance open. [Native/VFR evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-native-03/observation.json) · [Authored variable-clock evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-variable-03/observation.json).

The same default Release now also passes twelve short CPU/Metal exports across six software formats (864 frames), plus actual process-death recovery for JPEG/CPU and MKV/Metal. Complete native and independent checks retain exact paired pixels/timing and the verified audio payloads or edit schedules. Existing jobs remain intact; observer failures are recorded. [Format matrix](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-formats-03/observation.json) · [Default Release recovery](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-recovery-03/observation.json).

Mirmir is a native macOS video upscaler built for explicit, local processing.

Mirmir **1.7.2 (build 20)** remains a stabilization candidate. Source `ac9aebf1…` builds in default universal Debug and Release without warnings or errors. Both Release architectures exclude all 86 audited development markers. The twelve deterministic engine payloads retain their established hashes.

The frozen production source also completed six default Release exports on macOS 15.4 (576 frames) and two physical Apple quality opt-ins (three final movies, 483 frames), with native and independent readback. A hosted CPU fresh-process recovery replay passed after actual termination; all 72 video frames, 142 AAC packets and 144,000 presented samples matched. The test-only AAC comparison correction retains native non-AAC checks, and the mixed-track and mutation tests both pass. Remaining recovery cases and broader acceptance remain open. [Platform evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/current-platforms-03/observation.json) · [Recovery evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/recovery-audio-05/observation.json).

A fresh GitHub download of source checkpoint `8d93d8e74` built the default universal Release in 303 seconds with zero warnings/errors and package resolution/updates disabled. All 7,804 files and modes matched the commit; strict signature and both-architecture development-exclusion checks passed. This is a build checkpoint, not completed shipment acceptance. [Build receipt](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/export-boundaries-02/github-download-build.json).

The full macOS 26 guest suite executed 1,197 cases: **1,170 passed, five failed, 22 skipped**. Two tests encoded older completion/locking behavior; their corrected assertions passed with six adjacent cases against the unchanged application. The other three native test bodies passed on the physical Mac. The full physical hosted suite has not run; its separate Foundation preflight stopped at removable-volume consent. These scoped results do not turn the original guest run into a full pass.

Direct deterministic export now validates the authenticated processed track before replacing the destination. Verified QuickTime text and MP4 tx3g exports retain terminal subtitle samples. Automatic 4× has a narrowly tested fallback for reproduced Apple startup/first-frame refusals; explicit selections retain their failures.

The 2,160-boundary metadata opt-in passed. Guest external-artifact admission remains failed because Foundation did not identify the volume as external. The exact default Release full UHD run is underway with no final movie verified. Required recovery/platform coverage and historical customer error 11 remain open. **Shipment acceptance is unfinished.**

Source and wiki work are preserved on `hrafen/stabilization-1.7.2`. This is a reviewable checkpoint, not a release or a merge into main. Jim handles notarization and App Store Connect.

[Current status](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/STATUS.md) · [Source-bound evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/export-boundaries-02/observation.json)

## Start here

- [Getting Started](Getting-Started)
- [User Workflow and Interface](User-Workflow-and-Interface)
- [Settings and Diagnostics](Settings-and-Diagnostics)
- [Cache Management](Cache-Management)
- [Deterministic Finalization Repair](Deterministic-Finalization-Repair)
- [Deterministic Spatial Parallelism](Deterministic-Spatial-Parallelism)
- [Deterministic Motion Parallelism](Deterministic-Motion-Parallelism)
- [Backend Catalog and Selection](Backend-Catalog-and-Selection)
- [Media Format Support](Media-Format-Support)
- [Testing and Verification](Testing-and-Verification)
- [Troubleshooting](Troubleshooting)

The repository documents remain authoritative:
[README](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/README.md),
[Product Support](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/PRODUCT_SUPPORT.md),
[v4 Roadmap](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/DETERMINISTIC_ENGINE_V4_ROADMAP.md), and
[Changelog](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/CHANGELOG.md).
