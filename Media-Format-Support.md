# Media Format Support

Mirmir writes QuickTime Movie (`.mov`) output. Input acceptance first depends
on AVFoundation decoding, then on the exact selected backend's semantic
contract.

## Deterministic P06 formats

| Area | Supported contract |
| --- | --- |
| Opaque pixels | Video-range and full-range 8-bit bi-planar NV12; 10-bit bi-planar P010. |
| Dynamic range | SDR plus native PQ/HLG HDR with retained 10-bit precision and typed metadata; no implicit SDR conversion. |
| Scan | Progressive and explicitly identified top-field-first or bottom-field-first interlaced input. |
| Geometry | Independent rational scale axes, non-square sample aspect, clean aperture, preferred transform, and arbitrary integral upscale targets within 32,768 samples per axis. |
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
and auxiliary tracks remain represented.

Compatible AAC may pass from an MP4 source into MOV output when the ISO and
QuickTime sample-entry wrappers describe the same codec and independently
bound configuration. Wrapper normalization does not weaken checks for codec
configuration, timing, or encoded sample-stream identity.

Verification checks track type/order, enabled state, language, role and
associations, edit lists, timing, format transitions, asset metadata, creation
date, compatible selection groups, and required HDR metadata after reopening
the output.

Conventional audio tracks are drained serially from their shared asset reader.
Output verification checks audio count, language, enabled/default state, and
alternate-group membership rather than merely confirming that audio exists.

## Apple-route limits

Apple-native backends generally retain progressive SDR 8-bit NV12 contracts.
VideoToolbox enhancement needs macOS 26+; MetalFX additionally requires
video-range NV12 and explicit BT.709. VideoToolbox Super Resolution source and
destination buffers are created or staged through pools reconciled with the
active configuration's native pixel-buffer attributes; ordinary reader/writer
buffers are not assumed to satisfy that execution contract. See
[Apple-Native Backends](Apple-Native-Backends).

## Publication

Existing destinations require explicit replacement. Mirmir writes registered
sibling artifacts, assembles and verifies them, then performs an atomic link or
replacement. A successful writer close alone is not completion.

After writer completion, final-output admission uses fresh AVFoundation assets
across a short bounded reopen sequence to tolerate a transient visibility
delay. If required keys or the container remain unreadable, the job fails with
a typed migration error and the destination is not published.
