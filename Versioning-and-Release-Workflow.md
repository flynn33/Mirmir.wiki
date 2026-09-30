# Versioning and Release Workflow

Repository identity and distribution are separate. Synchronizing version
fields, building, signing, or even notarizing one artifact does not imply that
it has been published.

## Current identity

| Field | Value |
| --- | --- |
| Canonical marketing version | 1.4.0 |
| Canonical build number (`BUILD_NUMBER`) | 9 |
| Xcode `MARKETING_VERSION` | 1.4.0 |
| Xcode `CURRENT_PROJECT_VERSION` | 9 |
| Application bundle identifier | `com.mirmir.app` |
| Current source checkpoint | `a47424ea2851926894550d44383e8c53d305d67b` |
| M7-qualified source commit | `ce780af87107d90142d860f328dca4a72fea3047` |
| M7-selected simulator candidate | `candidate_v4` |
| Prepared archive source checkpoint | `36b749d20b173eb324385cdae552a9698d5d74b9` |

`VERSION` is the marketing-version authority and `BUILD_NUMBER` is the build
authority. `CFBundleShortVersionString` uses `MARKETING_VERSION`, while
`CFBundleVersion` uses `CURRENT_PROJECT_VERSION`. The version tool validates
both canonical files against every matching Xcode setting.

## Version policy

Mirmir uses `release.feature.patch`:

| Pull-request label | Example from 1.2.3 |
| --- | --- |
| `release` | 2.0.0 |
| `feature-release` | 1.3.0 |
| `patch/hotfix` | 1.2.4 |
| none | no increment |

Multiple recognized labels fail. Same-repository automation derives a target
from the base branch, updates `VERSION` and every Xcode marketing version, and
is idempotent. Fork pull requests receive no write authority.

## Local checks and updates

```bash
python3 script/update_version.py --check
python3 script/test_update_version.py
python3 script/update_version.py --set-version 1.4.0
python3 script/update_version.py --set-build 9
```

`--check` validates both version authorities without changing files.
`--set-version X.Y.Z` updates `VERSION` plus every Xcode
`MARKETING_VERSION` setting. `--set-build N` requires a positive integer and
updates `BUILD_NUMBER` plus every Xcode `CURRENT_PROJECT_VERSION` setting to
that exact value.

## Historical archive boundary

A universal arm64/x86_64 Developer ID archive for version 1.3.0 build 3 and
source checkpoint `36b749d20b173eb324385cdae552a9698d5d74b9` has been built
and audited. Its bundle version, source/build receipt, signatures, Hardened
Runtime, entitlements, and packaged P06 assets passed the archive audit. The
expected state is still pre-notarization.

Version 1.3.2 build 5 is a source and test conformance checkpoint. Its clean
Debug scheme completed 493 tests with 490 passes, zero failures, and three
expected opt-in skips; its non-distribution Release build contained both `arm64` and
`x86_64` slices. These results do not create a signed release archive.

Version 1.4.0 build 9 is the current feature source/test target. Its serial
macOS Debug scheme completed 532 tests: 529 passed, zero failed, and three
expected opt-in capture tests skipped. The original 1:43 Deterministic v4 source reached
frame 8,760 without error 16, but the job stopped under ENOSPC before publishing
a complete output movie. The reported error-16 timing defect is resolved.
Further large-media testing is extended qualification and not a first-release
blocker.

A local universal archive at
`/Users/jimdaley/Desktop/Mirmir-1.4.0-9-TestFlight.xcarchive` is signed with
Apple Distribution for team `9AQ2C2838M` and passes strict signature
verification. It has not been uploaded, notarized, or installed over
`/Applications`, and does not establish shipping.

The owner retains responsibility for any future notarization, stapling,
distribution, download verification, tagging, and publication record. Those
shipping activities are separate from M7.

## M7 qualification boundary

M7 was completed at source commit
`ce780af87107d90142d860f328dca4a72fea3047` by running the five locked
candidates in the headless XCTest frame simulator and selecting
the best eligible candidate, `candidate_v4`. Its quality index was
122.792052 with a paired 95% lower bound of 122.312761; its total, median, and
p95 processing-time ratios were 0.025213, 0.026859, and 0.030117, for a
97.478689% total processing-time reduction. The
[full sealed evidence](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/m7-simulation-selection-2026-09-21)
records the decision across 1,372 artifacts.

Physical hardware, notarization, shipping, and distribution are outside the
M7 contract. Completing M7 neither publishes the application nor changes the
status of the historical Developer ID archive.

## What version automation does not do

The tool can set an exact build number, but it does not decide when or why the
operator should change it. Version automation also does not finalize release
notes, build an archive, choose a signing identity, notarize, staple, tag,
upload, publish, or certify shipping readiness.

Sources: [VERSION](https://github.com/flynn33/Mirmir/blob/main/VERSION),
[BUILD_NUMBER](https://github.com/flynn33/Mirmir/blob/main/BUILD_NUMBER), and
[version script](https://github.com/flynn33/Mirmir/blob/main/script/update_version.py).
