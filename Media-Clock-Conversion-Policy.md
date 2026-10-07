# Media Clock Conversion Policy

Since version 1.4.3, Mirmir keeps media timing as exact rationals until an
AVFoundation API requires a declared source, writer, encoder, or movie clock.

## Rule

1. An exactly representable rational is emitted exactly before an admitted
   boundary is inspected. A distinct admitted boundary cannot reject or replace
   that exact value.
2. An incommensurable rational may use an independently admitted source-clock
   boundary only when that boundary is the immediate floor or ceiling tick.
3. For an incommensurable rational, a real gap, boundary two or more ticks
   away, invalid or rounded admitted boundary, or arithmetic overflow fails
   closed. The canonical sample path may receive a decoder observation carrying
   Core Media's rounded flag, but accepts its numeric value only when it is the
   exact, immediate floor, or immediate ceiling tick of the reconstructed
   rational.

The rule is implemented once by `MediaClockConversionPolicyV4` and is used for
both nonterminal lookahead and terminal deterministic segment boundaries. It is
not a terminal-only snap and does not authorize arbitrary timestamp rounding.

Missing-frame detection belongs to the durable coordinator. It independently
inventories encoded samples on the primary source-video track and requires the
terminal decoded ordinal plus one to equal that inventory before finalization
or recovery publication.

## Version 1.7.0 finish-stage clocks

The saved full Metal job exposed a durable assembly comparison where
AVAssetReader changed a reported nonterminal duration from 3,753/90,000 to
3,754/90,000 during remuxing. Stored sample durations, adjacent DTS, PTS and
encoded payload were unchanged. Assembly now applies the existing exact
adjacent-DTS duration rule to that durable path; terminal duration and all
other timing/content checks remain strict.

Chapter item clocks compare as exact reduced rationals, retaining flags and
epochs, so numerically identical zero clocks such as 0/1 and 0/500 have the
same fingerprint. Missing individual audio DTS is recovered only from a
declared exact uniform timing entry with a matching individual PTS/duration
grid. Numeric per-packet DTS remains bound; rounded, contradictory or
overflowing declarations are rejected. These finish-stage rules do not alter
`MediaClockConversionPolicyV4` source-clock admission. See
[Deterministic Finalization Repair](Deterministic-Finalization-Repair).

## Version 1.6.0 short-track NTSC planning

Short-track averaged-rate metadata can reflect a rounded terminal tick. The
planner can choose exact `1001/24000` cadence when an unrounded minimum
duration is exact or adjacent on a sufficiently fine clock that distinguishes
NTSC from 24 fps, and the advertised frame period is within one clock tick of
NTSC and closer to it than to the minimum tick. Other cadences and ambiguous
coarse-clock metadata keep their existing fallback.

This is a planning-metadata correction. The exact-or-adjacent decoded cadence
validator and shared clock-conversion policy above are unchanged. Nonadjacent
decoded timestamps remain errors. Encoded primary-video sample inventory and
terminal completeness remain independent requirements. Current executed
regression results are listed in [Testing and Verification](Testing-and-Verification).

## Version 1.6.0 preserved PCM movie clock

An observed 66-frame NTSC source contained 132,132 exact 48 kHz PCM samples.
Its declared movie end `247748/90000` reduced to a 22,500-tick clock, which
could not represent the PCM media end `132132/48000`. A native
AVFoundation writer-only control with that coarse clock reopened with
132,131 samples and the exact digest mismatch seen during product completion.
Rewriting the video edit map was not needed to reproduce the loss.

The migration executor refines the movie clock with preserved pass-through
PCM sample clocks using a checked least common multiple. This case requires
720,000 ticks per second. It also restores planned PCM edits when that
refinement changes the writer's implicit edit, preserving the declared movie
end as `1981984/720000`, exactly equal to `247748/90000`. Native controls
preserved all 132,132 samples and the source sample-stream digest.

The preserved clock includes the probed encoded-media timebase. Positive
integer rates from PCM format descriptions also contribute for mixed-format
tracks. Fractional nominal PCM rates retain the native stored clock without
rounding the rate or adding an integer-rate restriction.

This PCM-specific refinement leaves the general edit-map helper's media-clock
independence and exact-or-adjacent video admission unchanged. Audio sample
bytes, timing, and format must pass the same strict reopen checks. A corrected
native 66-frame 1080p-to-4K production completion test passed, followed by
35/35 independent ffprobe/ffmpeg output checks. Final native Debug and Release
suites and the universal Release app build passed; see
[Testing and Verification](Testing-and-Verification).

## Raven Forge site-057 case

The 241-frame H.264 source has a `1/12288` video time base. Its exact nominal
video end is `123392/12288`; the container boundary is `123396/12288`. The
four-source-tick difference equals 29.296875 ticks on a 90 kHz clock, so it is
not an adjacent-tick admission.

Because `123392/12288` is exactly representable on the declared source clock,
the shared policy returns it exactly without consulting the distinct container
boundary. The separate terminal-completeness check accepts last decoded ordinal
240 for the 241-sample inventory and rejects ordinal 239 with a `decoded 240 of
241 source samples` error. The regression
`testRavenForgeSite057ExactRepresentableEndIgnoresDistinctContainerBoundary`
binds the rule to the checked-in source fixture.

## Historical pre-October 1 Ferris case

At 24000/1001 cadence on a 90 kHz clock:

- observed final PTS: `556211906/90000`;
- exact frame-148175 start: `5932927/960`, equivalent to
  `556211906.25/90000`;
- exact nominal duration: `1001/24000`, or `3753.75/90000`;
- reconstructed exact end and admitted asset end: `556215660/90000`.

Before the owner-authorized October 1 cache clear, the job's authenticated
checkpoint ordinal 2,468 contained 2,469
committed 60-frame segments and video `nextInputSampleIndex` 148,140. The
148,176-frame source leaves a 36-frame terminal remainder. The approximately
91 GB job was not resumed; its cached checkpoint, segments, and recovery lock
were removed in that clear. The then-installed 1.3.4 build-8 app was old, and
no completed output is claimed.

## Forensic sites

- 053: non-numeric `CMTime`;
- 054: exact conversion was required but impossible;
- 055: exact rational denominator cannot be represented by `CMTimeScale`;
- 056: independently admitted boundary is not exact on the declared clock;
- 057: after exact conversion is found impossible, the exact rational and
  admitted boundary are not immediately adjacent, indicating a real
  discontinuity.

Conventional video forwards decoded PTS directly, conventional audio appends
samples on their native audio clocks, output validation performs no clock
projection, and final muxing selects an exact common boundary scale. The full
file/function inventory is maintained in the source repository at
[`docs/v4/MEDIA_CLOCK_CONVERSION_POLICY_V4.md`](https://github.com/flynn33/Mirmir/blob/main/docs/v4/MEDIA_CLOCK_CONVERSION_POLICY_V4.md).
