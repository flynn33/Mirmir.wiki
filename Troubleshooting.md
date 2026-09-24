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

For VideoToolbox Super Resolution, an Available result still binds the exact
configuration and its native source/destination buffer attributes. Preserve the
typed processing failure in Diagnostics rather than retrying through another
method manually and losing the original route identity.

## Processing reaches finalization but fails

The final percentage includes assembly, fresh-asset reopening, semantic
verification, and atomic publication; writer completion alone is not success.
Check the diagnostic stage and typed final-migration code. Mirmir retries only
the narrow transient reopen boundary with fresh AVFoundation assets. A
persistent unreadable or semantically invalid output remains failed and is not
published.

## Resource level does not increase utilization

- Confirm the job is deterministic CPU or Metal; Apple-native scheduling is
  framework-controlled.
- Start a new job after changing Settings. Running and already queued jobs keep
  their captured level.
- Export Diagnostics and inspect requested/effective level, clamp reasons,
  CPU lane high water, Metal in-flight high water, decoder queue depth, pool
  prewarming, and transient memory.
- Thermal pressure, memory pressure, processor count, estimated frame memory,
  and Metal capacity can legitimately clamp the effective budget.

## Pause or resume is refused

Resume checks source identity, request, plan, runtime, segment progress,
temporal history, alpha state, and track checkpoints. A changed input or stale
runtime is intentionally incompatible. Preserve the diagnostic and restart as
a new job if the underlying media or configuration changed.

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

During processing, the before/after viewer updates with rate-limited matched
production-frame samples rather than continuous playback. After completion it
uses synchronized source/output players. Both are review surfaces: the output
verifier independently reopens the movie and checks planned tracks, timing,
geometry, metadata, and media semantics.

## Diagnostics will not persist or export

The health panel distinguishes persistent storage from the bounded in-memory
session fallback and reports failed-operation counts. If persistence fails,
events from that session can still be exported before quitting. JSON and
Markdown exports pass privacy validation and a 32 MiB limit; an export that
would violate either contract fails explicitly. Choose a writable destination
in the native save panel and avoid editing the journal files directly.

## Reporting a reproducible issue

Include macOS/Xcode versions, Mac model, source/container facts that may be
shared safely, target, selected backend, codec, exact message, and whether the
failure occurred during probe, plan, prepare, process, checkpoint, assembly,
verification, publication, or recovery. Never include private media without
permission.

Prefer the exported privacy-filtered JSON or Markdown log over screenshots or
copied localized errors. It includes stable stages, codes, correlations, and
resource counters without intentionally including media or user paths.
