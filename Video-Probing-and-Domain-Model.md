# Video Probing and Domain Model

Mirmir separates reported source facts from backend support. The probe builds a
typed media description; the planner decides whether the exact target and
backend can preserve that description.

## Canonical media facts

The v4 state represents:

- every ordered track identity, type, enabled state, language, role, selection
  group, association, timebase, edit list, and duration;
- encoded and presentation raster, preferred transform, clean aperture, and
  rational sample-aspect ratio;
- pixel layout, bit depth, range, chroma subsampling/siting, alpha model, and
  premultiplication;
- color primaries, transfer, matrix, static HDR data, and frame-bound dynamic
  HDR metadata;
- field count, dominance, cadence, format transitions, and timing; and
- asset-level metadata and creation date where representable.

Unknown facts stay unknown. Contradictory or unsupported declarations fail
availability rather than being normalized into a convenient default.

## Plan actions

Every enabled video track receives an ordered process, transcode, pass-through,
or consent-bound drop action. Audio, subtitles, captions, chapters, timecode,
timed metadata, and auxiliary tracks remain represented. A pass-through that
cannot be configured may become an explicit transcode; loss cannot disappear
from the plan.

## Geometry and timing

The plan composes encoded raster, clean aperture, sample aspect, preferred
transform, and requested scale with rational arithmetic. A representation that
cannot be emitted exactly is rejected rather than silently rounded.

Source sample timing, edit rates, discontinuities, and format transitions are
explicit. Interlaced deterministic input produces two progressive output
samples per source frame, and cadence/dominance changes reset incompatible
temporal evidence.

## Durable request identity

Jobs bind the canonical request, source identity, plan/runtime identities,
bookmarks, priority, attempts, terminal history, and artifacts. Resume accepts
only compatible source, plan, runtime, and checkpoint state.

See [Media Format Support](Media-Format-Support) and
[Architecture Overview](Architecture-Overview).
