# Troubleshooting

Latest candidate **1.7.2 (20)** binds compiled source `fdf6e01d` and runtime `37d8db73`. Reuse authenticated runtime metadata while checking trust, filesystem inventory, size bounds and artifact hashes on every load; all 12 engine payloads remain unchanged. Normal Debug/universal Release builds and the default Xcode Archive pass with **zero warnings/errors**. Affected development Xcode tests: **180 passed, zero failed, 11 opt-ins skipped**, zero runtime warnings. The optimized diagnostic reduces aggregate export time from 516.406 to 462.785 ms with exact preceding-current pixels, but its P05 ratio **0.8184** (95% upper **0.8378**) still fails the unchanged **≤0.80** requirement. Strict performance and shipment qualification remain open. [Repair, profiles and evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/runtime-metadata-cache-fdf-51/REPORT.md).

A fresh GitHub download of `0392042d` verifies all **14,586 files/modes** and builds default universal Release **1.7.2 (20)** with **zero warnings/errors**. All compiled inputs and five FFmpeg libraries are repository/build/SDK-contained; development flags/test payloads are excluded. Strict performance and shipment acceptance remain open. [Exact build and cleanup evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/fresh-download-metadata-fdf-52/REPORT.md).

## Earlier recorded qualification

Start with the exact availability, planning, verification, or recovery message.
Mirmir fails closed instead of silently changing route, format, or preservation
policy.

## Main window was closed

Use **Window > Show Main Window** or **Command-0** in 1.7.1 (19) to reopen the
workspace. The same action brings an existing workspace forward. Closing the
window leaves the application running. See native verification results in
[Window Lifecycle](Window-Lifecycle).

## Source cannot be admitted

- Re-select the source through the file picker so the sandbox bookmark can be
  refreshed.
- Materialize cloud-backed files locally and confirm the file remains readable.
- Check for protected media, invalid geometry, contradictory color/field/alpha
  metadata, or a format AVFoundation cannot decode.
- For multiple tracks, inspect the whole-asset plan; do not assume the first
  video or audio track is the only one considered.

## Method is unavailable

The local 1.7.2 candidate remains under repair. QA reproduces failures on common
readable input formats; these are required implementation fixes, not accepted
format exclusions. The owner's error-11 incident also remains an open release
blocker. See [Testing and Verification](Testing-and-Verification).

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

## Apple model download was cleared or the network failed

The local repair joins an Apple download already in progress and starts a new
request only in DownloadRequired, as documented by the SDK. Real fresh-VM
clear/retry and network-failure/retry tests reach Ready/100% after repair.
Quality-processing initialization and Store-installed model acquisition remain
separate required checks; Ready alone does not certify successful upscaling.

## Processing reaches finalization but fails

The final percentage includes assembly, fresh-asset reopening, semantic
verification, and atomic publication; writer completion alone is not success.
Check the diagnostic stage and typed final-migration code. Mirmir retries only
the narrow transient reopen boundary with fresh AVFoundation assets. A
persistent unreadable or semantically invalid output remains failed and is not
published.

Version **1.7.0 (17)** repairs reproduced finish-stage duration, chapter-clock,
uniform-audio-DTS, AC3-wrapper and audio-track-name failures. The complete
saved Metal job passed production finalization and independent output checks.
Preserve diagnostics and the original cache when investigating a contained
job; the repair does not rewrite historical queue state or provide a new
public terminal-job resume control. See
[Deterministic Finalization Repair](Deterministic-Finalization-Repair).

A terminal source-completeness failure reports the decoded primary-video count
and encoded source-sample count. That check is independent of clock projection:
an exactly representable terminal rational is accepted exactly, while the
coordinator still refuses finalization when the terminal decoded ordinal does
not account for every encoded source sample.

## Pause or resume is refused

Resume checks source identity, request, plan, runtime, segment progress,
temporal history, alpha state, and track checkpoints. A changed input or stale
runtime is intentionally incompatible. A failed job additionally requires an
authenticated nonterminal checkpoint with incomplete video progress. Preserve
the diagnostic and restart as a new job if the underlying media or
configuration changed.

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

During processing, Upscale shows one rate-limited sampled preview rather than
continuous playback or final before/after review. Compare separately opens two
selected movies in synchronized players. Both are review surfaces: the output
verifier independently reopens a completed movie and checks planned tracks,
timing, geometry, metadata, and media semantics.

## Diagnostics will not persist or export

The health panel distinguishes persistent storage from the bounded in-memory
session fallback and reports failed-operation counts. If persistence fails,
events from that session can still be exported before quitting. JSON and
Markdown exports pass credential-content validation and a 256 MiB limit;
**App Logs…** exports current-process unified logs under a 64 MiB limit. An
export that would violate its contract fails explicitly. Choose a writable
destination in the native save panel and avoid editing the journal files
directly.

## Reporting a reproducible issue

Include macOS/Xcode versions, Mac model, source/container facts that may be
shared safely, target, selected backend, codec, exact message, and whether the
failure occurred during probe, plan, prepare, process, checkpoint, assembly,
verification, publication, or recovery. Never include private media without
permission.

Prefer the exported JSON, Markdown, or current-process App Logs report over
screenshots. It includes stable stages, codes, correlations, resource counters,
privacy-permitted local paths, and ordinary forensic error prose. The exporter
rejects credential-shaped values, security bookmarks, and secret-bearing keys.
