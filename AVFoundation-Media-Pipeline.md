# AVFoundation Media Pipeline

The v4 media pipeline executes a precomputed whole-asset plan. AVFoundation
owns reading, writing, timing, format descriptions, and container integration;
the selected backend owns planned video-frame transformation.

```mermaid
flowchart TD
  A["Canonical whole-asset plan"] --> B["Registered sibling work artifacts"]
  B --> C["Ordered track migration"]
  C --> D["Declared deterministic or Apple executor"]
  D --> E["Segment checkpoints"]
  E --> F["Deterministic assembly"]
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

## Timing and metadata

Track ordering, edit lists, sample timing, format transitions, language, role,
asset metadata, and compatible groups are rebuilt and checked. HDR mastering,
content-light, ambient-viewing, static color, and frame-bound dynamic metadata
are migrated under typed contracts.

## Completion

The assembler closes segments and reconstructs the planned media timeline.
The verifier then reopens the output and checks planned raster, timing, tracks,
metadata, and content obligations. Only a successful verification permits the
atomic destination update.

Source: [media implementation](https://github.com/flynn33/Mirmir/tree/b5a5261d4b1b30b383cb7733f6d1fe2ffa7e5315/Mirmir/MediaIO).
