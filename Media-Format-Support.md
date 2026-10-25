# Media Format Support

Mirmir writes QuickTime Movie (`.mov`) output. The current native input path
has reproduced common-format failures that remain required release repairs.
The verified FMP4/H264 AVI projection keeps original packet payloads, audio
and exact track ends, derives H264 display order from its bitstream, and uses
verified content rather than a filename extension to select the AVI parser.
It currently admits progressive H264 POC0 or MPEG4 I/P with one video and
optional PCM audio; other POC/field modes, ASP B/S decoding and richer track
metadata remain open compatibility work. See
[Testing and Verification](Testing-and-Verification) for the active QA gate.

The local file picker now admits files for content probing instead of requiring
a registered movie UTI. Terminal checks reproduce the old MKV/ASF/VOB filter
exclusion on host and 15.4. This selection repair does not qualify the unfinished
production decoder/importer integration described below.

## Omitted color tags and ProRes 422

The 1.7.2 candidate resolves omitted color tags from an actual decoded frame,
without replacing explicit declarations. SDR output retains that resolved color
instead of assuming BT.709. Missing H.264/HEVC range flags use the codec-defined
video-range default. ProRes 422 enters the engine through the declared 10-bit
P010 decode conversion; 4:2:2-to-4:2:0 chroma conversion is not lossless retention.
Unresolvable or contradictory metadata remains unavailable. Native decoding still leaves common format failures; those are open implementation
requirements rather than accepted release limitations.

## Resumed legacy-format repairs and remaining failures

Supported progressive MPEG-4 Part 2 and JFIF Motion JPEG 4:2:0 now obtain depth,
range and sampling from their bitstream headers. MPEG-4 MOV/MP4 and Motion JPEG
MOV/AVI fixtures complete production exports. Known PCM and OpenDML container
wrapper rewrites preserve strict stream verification; absent AVI language is
represented as `und` in MOV. Unknown data and format changes still fail checks.

Broad-format support remains a release blocker. H.264 MKV, Motion JPEG
4:2:2/4:4:4 MOV, MPEG-2 transport streams, VP9 WebM and WMV ASF still need
production repairs. The two supported AVI fixtures now complete real CPU and
Metal workflows with correct picture order and exact audio. Import/decoder/timing repairs are still required. See
[Testing and Verification](Testing-and-Verification).

## Minimum macOS HDR qualification

The runtime7 snapshot repairs PQ/HLG ambient encoding on macOS 15.4 while
retaining encoded samples and strict metadata checks. Focused 43/43 tests pass
on host and guest; the complete minimum-OS non-UI suite passes 720 tests with
zero failures and 13 opt-in skips. Newer native metadata/H.264/receipt changes
require fresh combined qualification. See [Testing and
Verification](Testing-and-Verification).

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
