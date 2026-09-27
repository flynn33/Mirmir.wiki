# Troubleshooting

Start with the exact availability, planning, verification, or recovery message.
Mirmir fails closed instead of silently changing route, format, or preservation
policy.

## Source cannot be admitted

- Re-select the source through the file picker so the sandbox bookmark can be
  refreshed.
- Materialize cloud-backed files locally and confirm the file remains readable.
- Check for protected media, invalid geometry, contradictory color/field/alpha
  metadata, or a format AVFoundation cannot decode.
- For multiple tracks, inspect the whole-asset plan; do not assume the first
  video or audio track is the only one considered.

## Method is unavailable

- Deterministic v4 rejects downscaling, targets beyond 32,768 samples per axis,
  unknown semantic declarations, and packed-alpha interlaced input.
- VideoToolbox enhancement requires macOS 26 or later and may require its
  system-managed model.
- MetalFX requires a compatible Metal GPU, video-range NV12, and explicit
  BT.709 facts.
- MPS, Core Image, vImage, and pixel transfer are progressive SDR 8-bit NV12
  routes with method-specific range constraints.

Changing the target or source creates a new availability decision. An explicit
route that fails is not automatically replaced.

## Pause or resume is refused

Resume checks source identity, request, plan, runtime, segment progress,
temporal history, alpha state, and track checkpoints. A changed input or stale
runtime is intentionally incompatible. Preserve the diagnostic and restart as
a new job if the underlying media or configuration changed.

## Deterministic processing reports error 16

Error 16 currently bridges from `invalidSampleTiming`. In build 7, each throw
includes a stable site identifier; include that identifier with the source
timing facts when reporting the failure. Legal 90 kHz NTSC quantization is
accepted, but the original 1:43 beta asset has not been rerun and its reported
large-file failure remains open.

## Recovery reports quarantined work

Recovery adopts only registered, identity-compatible artifacts. Corrupt,
foreign, or unowned artifacts are quarantined or reported. Do not rename a
partial artifact into place; start or resume through Mirmir so ownership and
semantic verification remain intact.

## Output is not published

Check free space, destination permissions, replacement consent, writer errors,
and the semantic-verifier result. Temporary sibling artifacts are not the
finished output. Failure or cancellation must leave no unverified result at the
requested destination.

## Visual comparison differs from validation

The before/after viewer is a convenience preview. The output verifier reopens
the movie and checks the planned tracks, timing, geometry, metadata, and media
semantics; preview rendering is not the release evidence.

## Reporting a reproducible issue

Include macOS/Xcode versions, Mac model, source/container facts that may be
shared safely, target, selected backend, codec, exact message, and whether the
failure occurred during probe, plan, prepare, process, checkpoint, assembly,
verification, publication, or recovery. Never include private media without
permission.
