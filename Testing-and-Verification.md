# Testing and Verification

Mirmir separates implementation tests, simulator candidate qualification,
archive audit, and any later shipping work. Passing one layer does not silently
satisfy another.

## Current-project verification

The current target is version 1.4.0 build 6 at source commit
`PENDING_FINAL_EVIDENCE_SOURCE_COMMIT`. Its post-M7 qualification remains
**In progress** until every row below is backed by a checked-in receipt:

| Gate | Result |
| --- | --- |
| Full Debug scheme with warnings as errors | `PENDING_FINAL_EVIDENCE_FULL_SCHEME` |
| Complete explicit/Automatic backend matrix | `PENDING_FINAL_EVIDENCE_BACKEND_MATRIX` |
| Original attached-picture MP4 through verified publication | `PENDING_FINAL_EVIDENCE_ORIGINAL_FIXTURE` |
| Live/completed comparison tests and UI smoke | `PENDING_FINAL_EVIDENCE_COMPARISON_UI` |
| Persistent journal and native JSON/Markdown export | `PENDING_FINAL_EVIDENCE_DIAGNOSTIC_EXPORT` |
| Counterbalanced identical-output resource benchmark | `PENDING_FINAL_EVIDENCE_RESOURCE_BENCHMARK` |
| P06 and repository identity replay | `PENDING_FINAL_EVIDENCE_P06_IDENTITY` |
| Non-distribution universal Release build | `PENDING_FINAL_EVIDENCE_RELEASE_BUILD` |

The resource result must include raw repeated timing samples and actual
CPU-lane, Metal-in-flight, decoder-depth, pool-prewarming, and memory counters;
requested settings alone do not prove utilization or speed.

## Corrective test entry points

The shared `Mirmir` scheme runs the application and `MirmirTests` unit target;
it does not include `MirmirUITests`. Run the shared corrective scheme
explicitly when validating the user-visible comparison, Diagnostics, export,
and resource-control surfaces:

```sh
xcodebuild -project Mirmir.xcodeproj \
  -scheme MirmirCorrectiveUI \
  -destination 'platform=macOS' \
  test
```

For a source-bound corrective receipt, use the qualification runner from a
clean, signed `main` implementation commit and provide an evidence directory:

```sh
python3 script/v4/run_corrective_ui_qualification_v4.py run \
  --repository /path/to/Mirmir \
  --evidence /path/to/evidence
```

The runner records the exact application and UI-test identities and fails
closed unless both the comparison and diagnostic-export gates pass. Its output
does not satisfy any of the other six corrective gates.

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
historical 1.3.2 baseline. They must not be reported as the final 1.4.0 result.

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
completed simulator candidate-selection evidence below or the pending 1.4.0
corrective evidence above.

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

Contracts:
[post-M7 build/test evidence](https://github.com/flynn33/Mirmir/blob/main/docs/v4/POST_M7_BUILD_TEST_EVIDENCE_V1.md)
and
[P06/qualification index](https://github.com/flynn33/Mirmir/blob/main/docs/v4/POST_M7_P06_AND_QUALIFICATION_INDEX_V1.md).
