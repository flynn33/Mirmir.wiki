# Media Format Support

Current candidate **1.7.2 (20)** binds production source `6c4aa50d` and runtime
`5d85865a`. The ordinary native/software decoder integration is present;
required format/platform and complete-movie qualification remains governed by
the [current ledger](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/STATUS.md).
The results below retain their individual source identities and do not
automatically qualify a later source or every codec/container variant.

## Retained format qualification by source

The current default Release passes twelve CPU/Metal exports across six software-decoded formats: MKV/H.264, WebM/VP9, ASF/WMV, MPEG-2 transport stream, MPEG-4 ASP AVI and legacy MJPEG AVI. Complete native and independent checks verify 864 output frames, copied audio payloads, selected transcoded-audio edits and original A/V offsets. All 195 prior jobs remain unchanged. Version remains **1.7.2 (20)**; shipment qualification is unfinished. [Current software matrix](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-software-matrix-07/REPORT.md).

The current default Release also passes ten native-input CPU/Metal exports: VFR H.264, JPEG and progressive/interlaced ProRes. Complete native and independent readers verify all 1,344 output frames, original presentation intervals, copied audio and structural dates. All 185 prior jobs remain unchanged. Version stays **1.7.2 (20)**; full shipment qualification remains open. [Current native matrix](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/current-native-matrix-07/REPORT.md).

The same default Release now also passes twelve short CPU/Metal exports across six software formats (864 frames), plus actual process-death recovery for JPEG/CPU and MKV/Metal. Complete native and independent checks retain exact paired pixels/timing and the verified audio payloads or edit schedules. Existing jobs remain intact; observer failures are recorded. [Format matrix](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-formats-03/observation.json) · [Default Release recovery](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/default-release-recovery-03/observation.json).

## Earlier ac9 stabilization checkpoint

Source `ac9aebf1…`, version 1.7.2 (20), verifies terminal subtitle preservation for the retained QuickTime text and actual MP4 tx3g cases. CPU, Metal and vImage each exported the 72-frame MP4 fixture with exact native/raw subtitle samples and complete independent A/V decoding. This scoped result does not qualify every container or subtitle format. [Evidence](https://github.com/flynn33/Mirmir/blob/hrafen/stabilization-1.7.2/docs/stabilization/evidence/export-boundaries-02/tx3g-movies.json).


The local **1.7.2 (20)** candidate writes QuickTime Movie (`.mov`) output.
Production input resolution uses qualified native decoding, verified AVI
normalization and bundled **FFmpeg 8.1.3** software decoding. Software decoding is
integrated into ordinary source admission; it no longer requires a QA environment
variable. Decoder selection retains the user's chosen deterministic CPU or Metal
upscaler. A filename extension alone is not an admission contract.

[Current verification](Testing-and-Verification) remains bounded; this is not a
claim that every variant of a container or codec is qualified for shipment.
For the retained full-range JFIF 4:2:2 and 4:4:4 MOV inputs, the ordinary resolver reads through empty sample buffers and selects the bundled decoder. Both fixtures completed CPU and Metal export and fresh-process recovery on macOS 26.0. [Verification](Testing-and-Verification).

The file picker admits local files for content probing. Actual declarations,
encoded source facts and decoded delivery determine availability.

## Recorded production format coverage

| Input fixtures | Retained production evidence |
| --- | --- |
| MKV/H.264, WebM/VP9, ASF/WMV, MPEG-2 transport stream, AVI/MPEG-4 ASP, OpenDML MJPEG AVI | Complete CPU and Metal exports through ordinary software/native routing; complete independent video/audio/timing checks. |
| Native VFR H.264/AAC, JPEG MOV, progressive and both field orders of ProRes 422 | Complete CPU and Metal native-input exports, source-derived frame schedules, audio, raw creation fields and publication checks. |
| AVI H.264 POC2 | Bitstream-derived picture order, complete audio-bearing feature output and bounded fresh-process recovery; existing POC0 behavior retained. |
| PAL DV | Authenticated source/component/field conversion, complete CPU/Metal export and recovery cases, and separate first-field preview checks. |

The repository's [software matrix](https://github.com/flynn33/Mirmir/blob/main/docs/stabilization/RELEASE_FORMAT_MATRIX.md),
[native matrix](https://github.com/flynn33/Mirmir/blob/main/docs/stabilization/RELEASE_NATIVE_MATRIX.md),
[AVI clock report](https://github.com/flynn33/Mirmir/blob/main/docs/stabilization/AVI_POC_CLOCK.md)
and [PAL DV report](https://github.com/flynn33/Mirmir/blob/main/docs/stabilization/PAL_DV.md)
identify fixtures, actual routes and original executable identities. The matrices
are retained runtime results, not newly rerun exports of the latest build.
Other AVI POC/field modes, richer track/metadata graphs and untested software
HDR/alpha/interlaced variants remain separate compatibility requirements.

## Source facts and working delivery

Omitted color tags may be resolved from authenticated encoded facts or an actual
decoded frame under a declared interpretation. Explicit original declarations
remain separate. Missing H.264/HEVC range flags use the codec-defined video-range
default. Contradictory or unresolvable facts still fail admission.

ProRes 422 deterministic processing requests native v216 transport, then uses an
explicit progressive or field-aware conversion to 10-bit P010 working 4:2:0.
That sampling conversion is not lossless retention of the encoded 4:2:2 samples.
JPEG sampling variants and PAL DV use explicit conversion procedures whose
identities also bind preparation and recovery. Original file/track facts are
not overwritten with working-buffer interpretation.

PAL DV's retained one-code native/independent decoder disagreement is explained
for two interlaced fixtures by independent arithmetic controls. It is not a claim
of general DV decoder conformance or Apple's undocumented internal implementation.
See the [detailed evidence](https://github.com/flynn33/Mirmir/blob/main/docs/stabilization/PAL_DV.md).

## Deterministic P06 formats

| Area | Supported contract |
| --- | --- |
| Opaque pixels | Video-range and full-range 8-bit bi-planar NV12; 10-bit bi-planar P010. |
| Dynamic range | SDR plus native PQ/HLG HDR with retained 10-bit precision and typed metadata; no implicit SDR conversion. |
| Scan | Progressive and explicitly identified top-field-first or bottom-field-first interlaced input. |
| Geometry | Independent rational scale axes, non-square sample aspect, clean aperture, preferred transform, and integral upscale targets within 32,768 samples per axis. Opaque HEVC/H.264/ProRes 422 requires even encoded dimensions; ProRes 4444 alpha permits odd dimensions. |
| Alpha | Straight or premultiplied BGRA8 and big-endian ARGB16 working layouts; ProRes 4444/4444 XQ for exact decoded alpha checks. |
| Temporal | Bounded motion-compensated history with declared reset/fallback rules. |

Downscaling is outside the deterministic contract. Unknown range, transfer,
field dominance, alpha association, pixel layout, or contradictory declarations
fail availability. Packed-alpha interlaced normalization is not admitted.

## Output codecs

- HEVC
- H.264
- Apple ProRes 422
- Apple ProRes 4444 and 4444 XQ for alpha-capable delivery

HEVC-with-alpha is codec-dependent and is not a byte-exact alpha-verification
route.

## Whole-asset preservation

Every enabled video track has a planned process, transcode, pass-through, or
consent-bound drop action. When audio preservation is enabled, every source
audio track receives a non-drop action in both conventional and Deterministic
v4 jobs. Compatible audio passes through; incompatible audio can transcode to
AAC. Alternate audio, subtitles, captions, chapters, timecode, timed metadata,
and auxiliary tracks remain represented. Audible AAC selection groups remain
represented even when a group contains only one member. Conventional audio
drain is serialized, and output validation checks count, language,
enabled/default state, and alternate-group membership rather than merely
checking that some audio exists.

Attached-picture preservation is specific to the deterministic v4 whole-asset
path. Conventional backends do not preserve attached pictures.

Compatible AAC may pass from an MP4 source into MOV output when the ISO and
QuickTime sample-entry wrappers describe the same codec and independently
bound configuration. Wrapper normalization does not weaken checks for codec
configuration, timing, or encoded sample-stream identity.

Verification checks track type/order, enabled state, language, role and
associations, edit lists, timing, format transitions, asset metadata, creation
date, compatible selection groups, and required HDR metadata after reopening
the output.

## Apple-route limits

Apple-native backends generally retain progressive SDR 8-bit NV12 contracts.
VideoToolbox enhancement needs macOS 26+; MetalFX additionally requires
video-range NV12 and explicit BT.709. See [Apple-Native Backends](Apple-Native-Backends).

## Publication

Existing destinations require explicit replacement. Mirmir writes registered
sibling artifacts, assembles and verifies them, then performs an atomic link or
replacement. A successful writer close alone is not completion.
