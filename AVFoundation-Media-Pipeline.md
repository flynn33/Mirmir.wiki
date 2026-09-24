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
- The processing comparison mailbox may copy a bounded matched source/output
  pair after production processing. It is rate-limited and does not create a
  second writer or executor path.

## Other media

Compatible non-video samples pass through. Incompatible audio can be decoded
and encoded as AAC under an explicit transcode action. Subtitles, captions,
chapters, timecode, timed metadata, auxiliary tracks, selection groups, and
associations remain part of migration and verification.

AAC sample-entry wrappers from ISO and QuickTime containers are compared by
their codec semantics and independently bound configuration rather than by the
wrapper spelling alone. Unknown or incomplete compressed-audio descriptions
still fail closed.

## Timing and metadata

Track ordering, edit lists, sample timing, format transitions, language, role,
asset metadata, and compatible groups are rebuilt and checked. HDR mastering,
content-light, ambient-viewing, static color, and frame-bound dynamic metadata
are migrated under typed contracts.

Processed replacement video retains its exact source-media origin and the
movie/edit timescale required to represent the planned mapping. Decoded cadence
validation uses decoded presentation timestamps and canonical nominal frame
durations rather than a coarsely rounded container end time.

For every source with scaled edits, Mirmir supplies the AVMutableMovie
media-table reader through an anonymous, already-unlinked file held by
descriptor for the full read lifetime. Authenticated bytes are source-hash
checked; ordinary files are copied from one held inode. The bridge validates
self-contained movie data references before AVFoundation is invoked, cannot be
redirected by replacing a pathname, is bounded to 128 GiB per source and 256
GiB across concurrent leases, and preserves at least 1 GiB of staging-volume
free space.

## Completion

The assembler closes segments and reconstructs the planned media timeline.
After writer completion, the migration boundary creates a fresh AVFoundation
asset for each attempt in a short bounded reopen schedule. This tolerates only
a transient file-visibility delay; persistent required-key or container failure
is returned as a typed migration error. The verifier then checks planned
raster, timing, tracks, metadata, and content obligations. Only a successful
verification permits the atomic destination update.

Source: [media implementation](https://github.com/flynn33/Mirmir/tree/main/Mirmir/MediaIO).
