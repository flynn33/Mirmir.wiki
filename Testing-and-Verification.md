# Testing and Verification

Mirmir separates implementation tests, simulator candidate qualification,
archive audit, and any later shipping work. Passing one layer does not silently
satisfy another.

## Current-project verification

At source commit `b9ec43e86a5697d75abf10cd7ff7d962b0bb192a`, a fresh
Debug scheme run for version 1.3.1 build 4 completed **475 tests: 472 passed,
0 failed, and 3 skipped**. The three skips are expected opt-in evidence-capture
cases, not product-test failures. The built application read back marketing
version 1.3.1 and build number 4. The independent version-tool suite completed
**9 of 9 tests**.

An earlier clean unsigned Release build for version 1.3.0 build 3 also read
back both `arm64` and `x86_64` executable slices. This remains historical
project-alignment evidence; it is not the signed archive and did not substitute
for the later simulator-selection evidence.

## Hosted control replay

At source commit `f02dd2266ce6819316619d6f49737103c053cad1`, the
[deterministic v4 identity workflow](https://github.com/flynn33/Mirmir/actions/runs/35593266160)
completed successfully in 15 minutes 58 seconds on the `macos-15` runner with
Xcode 26.2 build 17C52 selected explicitly. It passed 18 identity tests and
326 release-qualification control tests, then replayed the checked-in
repository identities, reproduced the trust root, built and loaded a fresh P06
runtime, loaded the production P06 bundle, and replayed the ASH algebra
certificate. The separate
[attribution-policy workflow](https://github.com/flynn33/Mirmir/actions/runs/35593252258)
also passed for the same source commit.

This hosted replay proves that the qualification controls and checked-in
identities execute under the frozen toolchain. It predates, and does not
substitute for, the completed simulator candidate-selection evidence below.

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
