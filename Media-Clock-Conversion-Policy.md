# Media Clock Conversion Policy

Version 1.4.3 keeps media timing as exact rationals until an AVFoundation API
requires a declared source, writer, encoder, or movie clock.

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

## Ferris case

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
