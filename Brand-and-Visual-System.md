# Brand and Visual System

Mirmir uses a Midnight Nordic visual system with Arctic Indigo emphasis. The
brand appears in the application icon, sidebar lockup, empty and completed
states, Dashboard, and About surface.

![Mirmir icon](images/brand-icon.png)

## Product surfaces

- **Dashboard:** local process and job state, with truthful route labels.
- **Library and Queue:** durable jobs, their order, status, and recovery state.
- **Upscale workspace:** source facts, target, method, codec, preservation
  choices, progress, pause/resume/cancel, and validated completion.
- **Methods:** explicit route availability and exact reasons.
- **Settings and Diagnostics:** operational configuration and inspectable facts.
- **About:** version/build identity and required notices.

## Visual truthfulness

Color and emphasis communicate selection and state; they do not upgrade an
unavailable method, an unverified output, or an unfinished release gate.
In particular, the Metal card reports explicit route state rather than a GPU
utilization percentage.

## Comparison viewer

During processing, the viewer presents a rate-limited matched pair captured
from the production source and processed frame path. After verified completion,
it presents synchronized dual playback with play, pause, replay, scrub, drift
correction, and an adjustable split. Neither mode is the media verifier or
quality-gate evidence. The authoritative result is the reopened, semantically
validated output; the
authoritative M7 simulator-selection result is the
[sealed evidence set](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/m7-simulation-selection-2026-09-21).
That qualification result is distinct from any future shipping or distribution
decision.

The previous `images/upscale-split-light.png` capture showed the obsolete
“Building After View” placeholder and is intentionally not embedded as current
1.4.0 evidence. Upscale now owns only the sampled processing preview, while
Compare owns synchronized completed-video review.

The unembedded `images/about-dark.png` and `images/about-light.png` also retain
an older version label. They are archival visual references, not current
version/build evidence.

Repository source: [UI files](https://github.com/flynn33/Mirmir/tree/main/Mirmir/Modules/UI).
