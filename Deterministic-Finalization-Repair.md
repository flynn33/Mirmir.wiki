# Deterministic Finalization Repair

The 1.7.2 final QA repair fixes arrival-sensitive H.264 frame ordering and
refreshes the runtime source binding. See [Testing and Verification](Testing-and-Verification)
for current results; the historical measurements below retain their original scope.

Mirmir **1.7.0 build 17** repairs the reproduced deterministic Metal finish-stage
failure. The installed 1.6.0 build completed all 148,176 GPU frames in 2,470
segments, then failed during final assembly. The complete saved cache now passes
normal production finalization and independent published-movie verification.
The signed universal repair is installed and launched on the host.

## Verified causes and changes

| Finish-stage failure | Production correction and retained checks |
| --- | --- |
| Durable video assembly rejected a reader duration changing from 3,753/90,000 to 3,754/90,000 after remuxing, while stored duration, adjacent DTS, PTS and encoded data matched | Apply the existing exact adjacent-DTS duration rule to durable assembly. Terminal duration, PTS/DTS, encoded payload, sync, order and whole-asset duration remain checked. |
| The first chapter item changed only the representation of zero from 0/1 to 0/500 | Compare chapter item clocks as reduced exact rationals, preserving flags and epochs; asset metadata retains its existing fingerprint. |
| Core Media omitted individual audio DTS when one exact timing entry described multiple packets and source/output grouping differed | Recover DTS only from that declared uniform timing entry after verifying exact individual PTS/duration agreement. Explicit per-packet DTS stays bound; rounded, contradictory and overflowing clocks fail. |
| AC3 format descriptions used different ISO and MOV wrapper bytes despite matching configuration, layout and all encoded packets | Normalize only complete AC3 wrapper configuration for stream identity, then require exact normalized descriptor-inventory equality after full encoded-stream equality. Saved raw graph/plan fingerprints remain unchanged. |
| AVAssetWriter dropped both raw ISO UTF-8 audio names containing `Stereo` | Convert the recognized raw ISO track-name item to typed MOV track-name metadata and verify the exact converted source against reopened output. Missing, altered, additional or differently tagged metadata remains rejected. |

The changes are local to
[AVFoundationSegmentAssemblerV4](https://github.com/flynn33/Mirmir/blob/main/Mirmir/MediaIO/AVFoundationSegmentAssemblerV4.swift),
[AVFoundationTrackGraphAdapterV4](https://github.com/flynn33/Mirmir/blob/main/Mirmir/MediaIO/AVFoundationTrackGraphAdapterV4.swift)
and
[AVFoundationTrackMigrationExecutorV4](https://github.com/flynn33/Mirmir/blob/main/Mirmir/MediaIO/AVFoundationTrackMigrationExecutorV4.swift).
Positive and negative regressions exercise real reader/writer behavior and
reject timing, payload, configuration and metadata mutations. The existing
diagnostic journal retains bounded timing and chapter failure evidence.

## Complete saved-job verification

Production preparation accepted the original plan and runtime binding without
changes. Terminal source completeness, final assembly, whole-asset migration,
semantic verification, atomic publication and normal completion inspection all
passed. Full finalization took **266.697 seconds** after the GPU stage had
already completed.

| Published output check | Observed result |
| --- | --- |
| Output | 3840×1632 HEVC MOV, 16,418,407,914 bytes, exact duration 3,090,087/500 seconds |
| Video | All 148,176 encoded packets match the saved complete segments, including sync, PTS and stored clocks |
| AAC audio | All 289,696 encoded packets and exact stored timing preserved |
| AC3 audio | All 193,130 encoded packets and exact stored timing preserved |
| Complete decoded audio | Both tracks match the source PCM byte for byte |
| Chapters and track metadata | All 14 chapter packets/titles/timing, planned edits, language and both Stereo labels preserved |
| Native playback | Beginning, middle and near-end seek/decode passed; QuickTime opened and displayed a decoded scene after seeking |
| Movie SHA-256 | `f0d380ee748a48a30f8a48bb8e7891b3b469ff7322561057c19dfdf6055a78e1` |

The full native My Mac Debug suite passed **658 tests, zero failures, 12
explicit opt-in skips**. Fresh native Release passed **653 tests, zero
failures, 13 opt-in skips** out of 666 tests in **176.671 seconds**, with no
runtime warnings. The complete final migration suite separately passed
**102/102**, with no failures or skips. The full saved-source finalization test
was run separately and passed. The signed universal Release application build
passed with warnings treated as errors and zero compiler warnings/errors.
The actual repository Xcode Any Mac (arm64, x86_64) build succeeded at 5:55 PM
on October 7, with an empty unfiltered Issue Navigator. Project Debug and
Release settings retain warnings as errors for Swift and C.

Strict signature and installed executable identity checks passed; native About
readback confirms **Version 1.7.0 / Build 17**, and the Metal route is ready and
idle.

See the repository
[repair guide](https://github.com/flynn33/Mirmir/blob/main/docs/DETERMINISTIC_FINALIZATION_REPAIR.md)
and
[portable verification evidence](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/end-finalization-repair-2026-10-07).
Original media, diagnostics, complete caches, app backups and local result
bundles remain on the host; the portable receipt contains aggregate results.

## Recovery and remaining qualification

The source, checkpoint and request hashes are unchanged. The historical queue
entry remains contained; its lifecycle was not rewritten. Recovery invoked the
normal production finalization path through an opt-in verification harness
using the authenticated saved complete cache. This does not add a user-facing
terminal-job resume control.

Recovery reused completed GPU frames. A fresh full GPU render, matched
whole-movie throughput, continuous playback and audible speaker playback were
not repeated. The separate retained Release decoded-H.264 parity incident,
runtime source-identity qualification gate and frozen P06 capture-tool
source-pin mismatch remain open. The capture-pin mismatch was reproduced at
the pre-repair HEAD as well; qualification contracts were not changed. This
repair does not reseal historical M7 evidence or assert public binary
distribution. See
[Testing and Verification](Testing-and-Verification).
