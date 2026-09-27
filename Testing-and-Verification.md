# Testing and Verification

Mirmir separates implementation tests, simulator candidate qualification,
archive audit, and any later shipping work. Passing one layer does not silently
satisfy another.

## Current-project verification

Version 1.3.3 build 7 retains the qualified source tree from
`5addbee99674c08869ab010dec3d4c6988c40549`, adds hard-link source admission and
VideoToolbox Smooth Motion source-geometry preflight, and includes the bounded
multi-audio and deterministic timing corrections described below. The
resource-allocation control is deferred and is not included.

The build 7 macOS Debug scheme completed **500 tests: 497 passed, 0 failed,
and 3 skipped**. It includes conventional and Deterministic v4
second-audio-track retention, alternate-audio topology, and a legal 90 kHz
NTSC cadence lattice through approximately the original 1:43 source's frame
range. That timing test is candidate regression coverage only: the original
beta asset has not been rerun, and its reported error-16 failure remains open.
Every `invalidSampleTiming` throw now includes a stable site identifier for a
future reproduction.

On that base checkpoint, a fresh Debug scheme run for version 1.3.2 build 5
completed **493 tests: 490 passed,
0 failed, and 3 skipped**. The three skips are expected opt-in evidence-capture
cases, not product-test failures. The built application read back marketing
version 1.3.2 and build number 5. The independent version-tool suite completed
**9 of 9 tests**. A clean unsigned Release build read back both `arm64` and
`x86_64` executable slices.

The version 1.3.3 real-file qualification used the retained 960 × 960 opaque
H.264 fixture. Deterministic CPU and Metal produced playable 1920 × 1920 HEVC
outputs with 241 frames, audio, attached picture, and identical decoded frames.
A fresh deterministic Metal job paused after durable boundary zero, resumed
from its persisted checkpoint, and completed. Cancellation left no destination
movie, and the queue test proved the same source could be enqueued again.
Smooth Motion was shown unavailable because the Mac's VideoToolbox 2×
source-frame geometry limits reject this input; those limits are independent
of display resolution.

All 331 release-control tests also passed locally. The media-preservation
contract, aggregate release contract, and external trust root were reproduced
against the current fixture and quality-evaluator sources. Those optional
release-evidence controls do not assert that an archive was signed, notarized,
or distributed.

A local TestFlight handoff archive exists at
`/Users/jimdaley/Desktop/Mirmir-Beta-1.3.3-7.xcarchive`. It is excluded from
Git and has not been uploaded; upload remains an owner action.

## Version 1.3.2 conformance remediation

Real-file validation reproduced the reported MP4 failure and verified the
corrected output with 241 H.264 packets, 470 AAC packets, and one MJPEG
auxiliary-video packet retained at their original durations and time bases.
Focused regression coverage now binds exact processed-video media origins and
edit-map timescales, AAC MP4-to-MOV wrapper semantics, decoded cadence, legal
video-range excursions, P010 packing, destination-directory temporary-file
identity, durable original basenames, and immediate paused-job resume.

The canonical P06 builder reproduced its 12-artifact bundle twice. Repository
identity replay verified 304 evidence references, the production loader
accepted the current manifest/source/builder identities, and a same-length
artifact mutation was rejected. See the
[source evidence](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/1.3.2-conformance-remediation-2026-09-23).

## Hosted control replay

At source commit `5addbee99674c08869ab010dec3d4c6988c40549`, the
[deterministic v4 identity workflow](https://github.com/flynn33/Mirmir/actions/runs/35897082546)
completed successfully in 16 minutes 12 seconds on the `macos-15` runner with
Xcode 26.2 build 17C52 selected explicitly. It passed 35 identity tests and
331 release-qualification control tests, then replayed the checked-in
repository identities, reproduced the trust root, built and loaded a fresh P06
runtime, loaded the production P06 bundle, and replayed the ASH algebra
certificate. The separate
[attribution-policy workflow](https://github.com/flynn33/Mirmir/actions/runs/35897072214)
also passed for the same source commit.

This hosted replay proves that the current qualification controls and
checked-in identities execute under the frozen toolchain. It does not replace
the completed simulator candidate-selection evidence below.

## Prepared-candidate control snapshot

For source commit `36b749d20b173eb324385cdae552a9698d5d74b9`, the focused
qualification suites completed **205 of 205 tests**:

| Suite | Result |
| --- | ---: |
| Candidate provenance | 39/39 |
| Media | 44/44 |
| Recovery | 11/11 |
| Release runner | 2/2 |
| Packaged-candidate support | 3/3 |
| Evidence assembler | 17/17 |
| Central release qualifier | 58/58 |
| Performance unit tests | 31/31 |

Repository identity, semantic self-test, trust-root regeneration, and policy
scans also passed. These historical results verify code and evidence machinery;
the later simulator run below supplies the final M7 candidate metrics.

## Archive audit

The 1.3.0 build 3 archive is universal arm64/x86_64, Developer ID signed,
Hardened Runtime enabled, sandboxed, and bound specifically to source commit
`36b749d20b173eb324385cdae552a9698d5d74b9`. Strict signature and
packaged-source identity checks passed. It is intentionally in a
pre-notarization state.

## Completed M7 simulator qualification

The revised M7 contract compares five locked simulator candidates against the
frozen P05 baseline, applies the quality and processing-time gates, and selects
the highest-ranked eligible candidate deterministically. The run at source
commit `ce780af87107d90142d860f328dca4a72fea3047` selected `candidate_v4`.

| Measurement | Required | Result |
| --- | ---: | ---: |
| Quality index | at least 105 | 122.792052 |
| Paired 95% bootstrap lower bound | at least 105 | 122.312761 |
| Total processing-time ratio | at most 0.80 | 0.025213 |
| Median processing-time ratio | at most 0.80 | 0.026859 |
| p95 processing-time ratio | at most 0.80 | 0.030117 |
| Total processing-time reduction | at least 20% | 97.478689% |

The full
[M7 evidence directory](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/m7-simulation-selection-2026-09-21)
contains the sealed inputs, raw captures, reports, source/toolchain bindings,
and manifest needed to replay and verify the decision. The manifest seals
1,372 artifacts.

## Scope boundary

M7 is satisfied by simulator execution, measurement, and deterministic
selection of the best eligible candidate. Physical-device execution,
notarization, shipping, and distribution are not M7 requirements. The result
therefore proves the stated simulator quality and processing-time targets; it
does not claim hardware performance, Apple acceptance, Gatekeeper behavior, or
public release.

The Developer ID archive audit above remains useful historical release-tooling
evidence. If the owner later undertakes notarization or distribution, those
activities require their own contemporaneous evidence and do not reopen M7.

Contracts: [docs/v4](https://github.com/flynn33/Mirmir/tree/main/docs/v4).
