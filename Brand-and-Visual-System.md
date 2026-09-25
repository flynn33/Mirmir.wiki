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

The completed-job viewer helps compare representative source and result frames.
It is not the media verifier and does not prove quality-gate success. The
authoritative result is the reopened, semantically validated output; the
authoritative M7 simulator-selection result is the
[sealed evidence set](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/m7-simulation-selection-2026-09-21).
That qualification result is distinct from any future shipping or distribution
decision.

![Upscale comparison](images/upscale-split-light.png)

Repository source: [UI files](https://github.com/flynn33/Mirmir/tree/ce780af87107d90142d860f328dca4a72fea3047/Mirmir/Modules/UI).
