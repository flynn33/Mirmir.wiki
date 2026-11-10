# Deterministic Motion Parallelism

Introduced in Mirmir **1.6.0 build 16**, this implementation runs independent motion searches concurrently within
one frame. It keeps the corrected exact cadence, canonical candidate selection,
integer arithmetic, and sequential frame history. Parallel search is an
implementation detail under the same ASH temporal contract; history ownership
stays sequential.

```mermaid
flowchart TD
  F["Current frame"] --> B["Partition blocks into bounded batches"]
  B --> P["Parallel searches<br/>immutable shared samples"]
  P --> M["Merge in fixed row-major order"]
  M --> T["Temporal reconstruction"]
  T --> H["Sequential history / checkpoint"]
```

## Bounded batches and fixed results

Both deterministic CPU and Metal routes use the same CPU motion matcher for
source luma and reconstructed output. Full-frame searches partition contiguous
block rows into worker batches. Tiled searches run bounded tile waves with
separate result buffers and join before advancing to the next wave. Workers share immutable current and previous samples
and own their result arrays. Automatic execution uses the serial path below
256 blocks; larger searches are bounded by available processor count and block
rows. Explicit serial and bounded-worker policies support parity tests and
paired measurements. The shared concurrent work queue requests user-initiated
scheduling priority.
Full-frame workers borrow immutable sample buffers within lexical block-match
scopes to avoid per-pixel shared-array retain/release traffic.

Worker completion order does not determine motion vector order. After all
workers finish, the caller consumes batches in their original order and emits
row-major vectors. Candidate ordering remains absolute difference, Manhattan
displacement, vertical displacement, then horizontal displacement. Integer
evidence is reduced in the original order before the final ties-to-even
division. Errors are read in batch order after worker completion. The field
matcher retains only the best two candidates per block and does not construct
an aligned previous image.

Source motion, spatial execution, output motion, temporal reconstruction, and
history publication retain their existing order. Each frame consumes the
previous reconstructed output and publishes its completed output as the next
history frame. Frames, source/output searches, and checkpoint commits are not
made independent by parallel block matching. The Metal route keeps its Metal
spatial executor; this feature does not move motion search onto the GPU.

## Short NTSC metadata correction

Short tracks can advertise an averaged frame rate affected by a rounded
terminal tick. The planner recognizes the exact `1001/24000` duration only
when an unrounded positive minimum duration is an exact or adjacent tick on a
clock of at least 24 kHz, that clock distinguishes NTSC from 24 fps, and the
advertised frame period is within one tick of NTSC and closer to it than to
the declared minimum tick. Existing fallback rules remain for contradictory
metadata, coarse clocks, and other cadences.

This adjusts planning metadata, not timing admission. The decoded cadence
validator still requires exact or immediately adjacent clock quantization;
nonadjacent timestamps and real gaps fail. Corrected timestamps still enable
temporal work. Encoded sample inventory and terminal completeness checks remain
independent of cadence recognition.

## Preserved PCM completion

A 66-frame NTSC source with 48 kHz PCM reproduced a separate completion
failure. Selecting a movie clock from planned edit boundaries alone produced
22,500 ticks per second. AVFoundation's writer rounded its implicit audio
presentation edit down, so reopening exposed 132,131 PCM samples instead of
the source's 132,132. The existing sample-stream digest correctly rejected the
missing final sample. Native writer-only controls reproduced the exact failure
digest; motion workers and output resolution were independent of this failure.

The migration executor now includes preserved pass-through PCM sample clocks
in the checked movie-clock least common multiple: `LCM(22500, 48000) = 720000`.
When that refines the clock, it reapplies planned PCM edits to retain the source
declared presentation boundary. Native controls with the refined clock and
planned edits preserved all 132,132 samples, the exact source digest, and the
declared end `247748/90000`. Fractional nominal PCM rates use the native
encoded-media clock without rate rounding. The general edit-map clock helper,
decoded timing admission, and strict sample-stream validation remain unchanged. The corrected
native production workflow subsequently finalized this synthetic 66-frame
1080p source to 4K. Independent ffprobe/ffmpeg output verification passed all
35 checks. Final native Debug/Release suites and the universal Release build
also passed.

## Active processing protection

Planning, processing, finalization, resume, and publication recovery hold a
scoped `ProcessInfo` user-initiated activity. The token survives asynchronous
suspension. Completion, pause, cancellation, and failure release it exactly
once; resume or recovery acquires a new token. Idle and waiting queued jobs do
not hold a processing activity.

The activity permits display sleep and prevents idle system sleep while work
is active. It does not change power preferences or prescribe CPU clock
frequency. User preferences and operating-system scheduling remain in control.

## Verification

Final 1.6.0 native Debug and Release suites passed on macOS 27.0.1,
`arm64`, **My Mac**. The universal Release app passed for `arm64` and `x86_64`
with zero compiler errors or warnings. Source is published on `main` at [817f1f2](https://github.com/flynn33/Mirmir/commit/817f1f2f56f5b59a5d36818505c368e12069bf48).
Historical October 6 checks include:

| Check | Observed result |
| --- | --- |
| Native production completion | Deterministic Metal finalized a synthetic 1920×1080 → 3840×2160 MOV with 66 encoded/decoded frames, one preserved PCM track, and two durable segments; 1 test passed in 22.0 seconds |
| Independent production verification | 35/35 checks passed: 66 decoded frames, 4K raster, NTSC ordinal timing, BT.709, and all 132,132 PCM samples with identical decoded bytes |
| Optimized motion analysis, 1920×816 | Serial/parallel median ratio 6.456580×; complete fields identical |
| Optimized motion analysis, 3840×1632 | Serial/parallel median ratio 6.477273×; complete fields identical |
| Final Debug suite | 628 passed, 0 failed, 5 opt-in skips; 633 total |
| Final Release suite | 623 passed, 0 failed, 5 opt-in skips; 628 total |
| Universal Release app | 1.6.0 (16), both architectures, verified signature, no embedded XCTest bundle; zero compiler warnings/errors |

The benchmark used 14 workers on an M4 Pro and five measured pairs per
geometry. It timed validation, histogram, matching, fixed-order merge, and
field validation on generated translated luma. It did not time a completed
movie. The production completion and independent validation cover a short
generated source. Required broader checks are recorded
in [Testing and Verification](Testing-and-Verification):

| Boundary | Required evidence |
| --- | --- |
| Exact matching | Independent serial oracle, multiple worker limits, uneven edges, ties, scene cuts, and repeated runs produce equal complete fields |
| Frame history | Serial/parallel CPU and Metal output, checkpoint, and resume parity retain frame order |
| Whole jobs | Production jobs finalize and publish with independently checked decoded frames, timing, dimensions, and preserved audio |
| PCM completion | The 66-frame NTSC regression preserves all 132,132 PCM samples and the planned movie edit boundary; non-PCM clock behavior and overflow rejection remain covered |
| Activity ownership | Protection remains active across planning/processing/finalization/recovery suspension and ends on success, pause, cancel, or failure |
| Xcode | Warning-free macOS Debug tests and universal Release build include the helper and tests in their targets |
| Performance | Optimized serial/parallel runs use the same frames and verify equal fields; whole-job throughput has a separate scope |

An earlier untraced 157-frame Release job produced an unexplained decoded
H.264 mismatch. Later traced CPU/Metal runs and repeats decoded identically;
strict checks remained enabled and final full suites passed. Current Xcode
Issue Navigator visibility remains unverified. See the qualification details
in [Testing and Verification](Testing-and-Verification).

Mirmir is a native macOS target. Xcode's **My Mac** destination runs its tests
and application; iOS Simulator destinations are incompatible. The earlier M7
headless frame simulator remains a separate, historical qualification harness.

More workers do not imply proportional speedup. Memory bandwidth, cache
behavior, validation, hashing, encoding, and remaining serial work constrain
throughput. Full-source SHA-256 authentication still runs at each durable
segment boundary. A motion-only benchmark cannot establish a restored one-hour
full-movie runtime.

Source: [motion parallelism and processing activity](https://github.com/flynn33/Mirmir/blob/main/docs/DETERMINISTIC_MOTION_PARALLELISM.md),
[motion analyzer](https://github.com/flynn33/Mirmir/blob/main/Mirmir/Modules/UpscalerEngine/ASHTemporalReconstructionV4.swift),
[track migration executor](https://github.com/flynn33/Mirmir/blob/main/Mirmir/MediaIO/AVFoundationTrackMigrationExecutorV4.swift),
[motion benchmark receipt](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/motion-parallelism-2026-10-06),
[native production job verification](https://github.com/flynn33/Mirmir/blob/main/docs/v4/evidence/motion-parallelism-2026-10-06/PRODUCTION_JOB.md),
[activity owner](https://github.com/flynn33/Mirmir/blob/main/Mirmir/App/MirmirProcessingActivity.swift), and
[current qualification status](https://github.com/flynn33/Mirmir/blob/main/docs/v4/CURRENT_QUALIFICATION_STATUS.md).
