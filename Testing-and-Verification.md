# Testing and Verification

Mirmir separates implementation tests, simulator candidate qualification,
archive audit, and any later shipping work. Passing one layer does not silently
satisfy another.

## Current-project verification

The current source target is version 1.4.2 build 11. The 1.4.1 documentation
checkpoint was `bccf212974d1fab8149978b648674b7051d80de0`; the
clock-policy source repair and accepted regression declarations are at
`888085816b22bb2624e8b45a45d9a4f15adeba85`.

| Gate | Result |
| --- | --- |
| Full 1.4.2 macOS Debug result bundle | 543 total: 540 passed, 0 failed, 3 expected opt-in skips |
| 1.4.2 isolated cache fixture | Completed, failed, cancelled, paused, and contained jobs; finished, unfinished, row, and Clear Cache operations removed journal records and owned files; zero counts enabled the location gate |
| Historical 1.4.1 full serial macOS Debug scheme | 540 total: 537 passed, 0 failed, 3 expected opt-in skips |
| Focused timing and conventional-media run | 23 passed, 0 failed, 0 skipped |
| Published timing declarations plus the three initially failing cases | 10 passed, 0 failed, 0 skipped; source-level evidence only |
| Exact media-clock policy | Ferris quarter-tick rational, frame-148175 start, exact terminal boundary, nonterminal lookahead, two-tick rejection, and missing-frame rejection passed |
| Conventional and Deterministic multi-audio regressions | Passed in the full scheme |
| Historical Ferris job | Before the owner-authorized October 1 cache clear: approximately 91 GB, 148,140 committed frames, and 36-frame terminal remainder; not resumed or completed; cached checkpoint, segments, and recovery lock have since been removed |
| Reported Deterministic v4 error-16 timing defect | Source and production-path fixtures repaired; installed-product/full-job qualification remains open |
| Complete Ferris 1:43 output publication | Not performed; further large-media qualification remains required |
| Compare/Upscale product split regressions | Passed in the full scheme |
| Local build-10 archive | Universal `arm64`/`x86_64`, Apple Distribution signed, strict signature verification passed; not uploaded or notarized |
| Local build-11 archive | Universal `arm64`/`x86_64`, Apple Distribution signed, strict signature verification and executable/dSYM UUID checks passed; not uploaded or installed |

The installed `/Applications/Mirmir.app` remains 1.4.1 build 10. After the
isolated fixture passed, an owner-authorized maintenance run removed 18
finished and four unfinished live records and cleared owned cache data through
the same view-model methods. The installed app reopened the same root with zero
jobs and **Choose Location…** enabled. It was not replaced. The build-10
archive remains historical; the build-11 archive contains the source repair.

The preserved installed-app job failed at
`dv4_timing_054_cm_time_not_exactly_representable` while processing the final
36 frames. Version 1.4.1 reconstructs nominal frame starts on the exact cadence
and applies one exact-or-admitted-adjacent source-clock policy to nonterminal
and terminal boundaries. The full source and fixture suites pass, but the
original job was not resumed and no full-length output is asserted.

The shared `Mirmir` scheme runs the application and `MirmirTests` target:

```sh
xcodebuild test -project Mirmir.xcodeproj \
  -scheme Mirmir \
  -destination 'platform=macOS'
```

Read the resulting `.xcresult` summary directly. Unit and view-model coverage
does not replace manual packaged-application review or further large-media
qualification.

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

That 493-test source run, non-distribution universal build, and P06 identity are a
historical 1.3.2 baseline. They must not be reported as the current 1.4.2 result.

## Hosted control replay

At historical source commit `5addbee99674c08869ab010dec3d4c6988c40549`, the
[deterministic v4 identity workflow](https://github.com/flynn33/Mirmir/actions/runs/35897082546)
completed successfully in 16 minutes 12 seconds on the `macos-15` runner with
Xcode 26.2 build 17C52 selected explicitly. It passed 35 identity tests and
331 release-qualification control tests, then replayed the checked-in
repository identities, reproduced the trust root, built and loaded a fresh P06
runtime, loaded the production P06 bundle, and replayed the ASH algebra
certificate. The separate
[attribution-policy workflow](https://github.com/flynn33/Mirmir/actions/runs/35897072214)
also passed for the same source commit.

This hosted replay proved that the 1.3.2 qualification controls and checked-in
identities executed under the frozen toolchain. It does not replace either the
completed simulator candidate-selection evidence below or the current 1.4.2
source qualification above.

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

The local 1.4.1 build 10 archive at
`/Users/jimdaley/Library/Developer/Xcode/Archives/2026-09-30/Mirmir-1.4.1-10-TestFlight.xcarchive`
packages `com.mirmir.app` with `arm64` and `x86_64` slices. It is signed by
Apple Distribution for team `9AQ2C2838M`, retains the sandbox, app-scoped
bookmark, and user-selected read/write entitlements, and passes strict
signature verification. It has not been uploaded, notarized, installed over
`/Volumes/DockCase/Apps/Mirmir.app`, or asserted as shipped. The previously
documented Desktop path is not present.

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

Contracts:
[post-M7 build/test evidence](https://github.com/flynn33/Mirmir/blob/main/docs/v4/POST_M7_BUILD_TEST_EVIDENCE_V1.md)
and
[P06/qualification index](https://github.com/flynn33/Mirmir/blob/main/docs/v4/POST_M7_P06_AND_QUALIFICATION_INDEX_V1.md).
