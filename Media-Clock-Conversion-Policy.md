# Media Clock Conversion Policy

Version 1.4.1 keeps media timing as exact rationals until an AVFoundation API
requires a declared source, writer, encoder, or movie clock.

## Rule

1. An exactly representable rational is emitted exactly.
2. An incommensurable rational may use an independently admitted source-clock
   boundary only when that boundary is the immediate floor or ceiling tick.
3. A missing frame, real gap, boundary two or more ticks away, invalid or
   rounded exact/admitted boundary, or arithmetic overflow fails closed. The
   canonical sample path may receive a decoder observation carrying Core
   Media's rounded flag, but accepts its numeric value only when it is the
   exact, immediate floor, or immediate ceiling tick of the reconstructed
   rational.

The rule is implemented once by `MediaClockConversionPolicyV4` and is used for
both nonterminal lookahead and terminal deterministic segment boundaries. It is
not a terminal-only snap and does not authorize arbitrary timestamp rounding.

## Ferris case

At 24000/1001 cadence on a 90 kHz clock:

- observed final PTS: `556211906/90000`;
- exact frame-148175 start: `5932927/960`, equivalent to
  `556211906.25/90000`;
- exact nominal duration: `1001/24000`, or `3753.75/90000`;
- reconstructed exact end and admitted asset end: `556215660/90000`.

The preserved job's authenticated checkpoint ordinal 2,468 contains 2,469
committed 60-frame segments and video `nextInputSampleIndex` 148,140. The
148,176-frame source leaves a 36-frame terminal remainder. The approximately
91 GB job has not been resumed; its checkpoint and 2,469 committed segment files
have not advanced. Its zero-byte `recovery-v4/decision.lock` is intentionally
retained. The installed 1.3.4 build 8 app remains old, and no completed output is
claimed.

## Forensic sites

- 053: non-numeric `CMTime`;
- 054: exact conversion was required but impossible;
- 055: exact rational denominator cannot be represented by `CMTimeScale`;
- 056: independently admitted boundary is not exact on the declared clock;
- 057: exact rational and admitted boundary are not equal or immediately
  adjacent, indicating a real discontinuity.

Conventional video forwards decoded PTS directly, conventional audio appends
samples on their native audio clocks, output validation performs no clock
projection, and final muxing selects an exact common boundary scale. The full
file/function inventory is maintained in the source repository at
[`docs/v4/MEDIA_CLOCK_CONVERSION_POLICY_V4.md`](https://github.com/flynn33/Mirmir/blob/main/docs/v4/MEDIA_CLOCK_CONVERSION_POLICY_V4.md).
