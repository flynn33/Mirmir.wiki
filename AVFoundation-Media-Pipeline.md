# AVFoundation Media Pipeline

Current candidate **1.7.2 (20)**, source `a7eb1a55`, preserves source-declared terminal holds when processed video has a nonzero media origin. The failed complete-source finalization reproduces in eight frames; all three original CPU/Metal/vImage cases, 61 affected checks and 53 engine/export checks now pass. Universal Release builds with zero warnings/errors and excludes 89 development markers from both architectures. Full-source finalization/recovery, integrated-suite and remaining model/performance/hardware acceptance remain open. [Current research and evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/nonzero-terminal-hold-01/REPORT.md). The full Debug test target compiles for both architectures with zero warnings/errors; integrated execution remains open. Fresh GitHub`5bd7e5dc5` verifies 12,992 blobs/modes and builds default development-signed universal Release 1.7.2 (20) without warnings/errors; contained inputs and 89-marker exclusion pass.

## Earlier source-bound snapshots

The v4 media pipeline executes a precomputed whole-asset plan. AVFoundation
owns reading, writing, timing, format descriptions, and container integration;
the selected backend owns planned video-frame transformation.

```mermaid
flowchart TD
  A["Canonical whole-asset plan"] --> B["Registered sibling work artifacts"]
  B --> C["Ordered track migration"]
  C --> D["Declared deterministic or Apple executor"]
  D --> E["Segment checkpoints"]
  E --> T["Terminal source-sample completeness"]
  T --> F["Deterministic assembly"]
  F --> G["Reopen + semantic verification"]
  G --> H["Atomic destination publication"]
  G -->|failure| I["Contain or discard owned work"]
```

## Video processing

- Each enabled video track follows its explicit plan action.
- Deterministic opaque paths preserve native NV12 or P010 precision; HDR is not
  routed through an implicit 8-bit or SDR bridge.
- Interlaced deterministic input is field-normalized into declared progressive
  output timing before spatial/temporal reconstruction.
- Alpha paths use typed straight or premultiplied layouts and alpha-capable
  output such as ProRes 4444 or 4444 XQ.
- CPU and Metal consume the same canonical fixed-point semantics.

## Other media

Compatible non-video samples pass through. Incompatible audio can be decoded
and encoded as AAC under an explicit transcode action. Subtitles, captions,
chapters, timecode, timed metadata, auxiliary tracks, selection groups, and
associations remain part of migration and verification.

Attached-picture preservation is currently provided by the deterministic v4
whole-asset migration path. Conventional backends do not preserve attached
pictures.

AAC sample-entry wrappers from ISO and QuickTime containers are compared by
their codec semantics and independently bound configuration rather than by the
wrapper spelling alone. The 1.7.0 repair also admits complete AC3 container
wrappers only after every encoded packet and the exact normalized descriptor
inventory match; saved raw graph/plan identities remain unchanged. Unknown or
incomplete compressed-audio descriptions
still fail closed. An audible AAC selection group remains represented even when
it has only one member; group preservation does not depend on member count.

## Timing and metadata

Track ordering, edit lists, sample timing, format transitions, language, role,
asset metadata, and compatible groups are rebuilt and checked. HDR mastering,
content-light, ambient-viewing, static color, and frame-bound dynamic metadata
are migrated under typed contracts.

Processed replacement video retains its exact source-media origin and the
movie/edit timescale required to represent the planned mapping. Decoded cadence
validation uses decoded presentation timestamps and canonical nominal frame
durations rather than a coarsely rounded container end time.

The shared clock policy returns every rational that is exactly representable
on the declared clock without consulting a distinct admitted boundary. Only an
incommensurate rational may use an independently admitted adjacent floor or
ceiling tick. The durable coordinator separately inventories encoded primary
video samples and requires the terminal decoded ordinal to account for the full
inventory.

## Version 1.7.0 finish-stage preservation

Durable assembly uses the existing exact adjacent-DTS duration rule for
nonterminal video samples when a reader-reported duration changes after
remuxing. Terminal duration, PTS, DTS, payload, sync, order and whole-asset
duration remain checked. Chapter item clocks are reduced exactly while their
flags and epochs remain bound. Audio DTS omitted by Core Media may be
reconstructed only from one exact uniform multi-packet timing entry whose
individual PTS/duration grid agrees.

Raw ISO UTF-8 track names are converted to typed MOV track-name metadata before
writing. Reopened metadata must match the exact converted source before the
frozen source identity is accepted. Missing or changed labels fail. The
complete saved Metal job passed production finalization and independent video,
audio and chapter checks. See
[Deterministic Finalization Repair](Deterministic-Finalization-Repair).

## Completion

The assembler closes segments and reconstructs the planned media timeline.
The verifier then reopens the output and checks planned raster, timing, tracks,
metadata, and content obligations. Only a successful verification permits the
atomic destination update.

Source: [media implementation](https://github.com/flynn33/Mirmir/tree/main/Mirmir/MediaIO).
