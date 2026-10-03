# Versioning and Release Workflow

Repository identity and distribution are separate. Synchronizing version
fields, building, signing, or even notarizing one artifact does not imply that
it has been published.

## Current identity

| Field | Value |
| --- | --- |
| Canonical marketing version | 1.4.5 |
| Canonical build number (`BUILD_NUMBER`) | 14 |
| Xcode `MARKETING_VERSION` | 1.4.5 |
| Xcode `CURRENT_PROJECT_VERSION` | 14 |
| Application bundle identifier | `com.mirmir.app` |
| Version 1.4.5 published source | `3a1b3481a19106d895306c2f20b0833d27fabc9e` |
| Version 1.4.2 published source checkpoint | `1298fef03d4273d40c0d60df8146956c6ce1b740` |
| Clock-policy source repair checkpoint | `888085816b22bb2624e8b45a45d9a4f15adeba85` |
| Historical 1.4.3 P06 semantic runtime-manifest identity | `b58b8e53d083b0f15d9a3027c2f043f07f1657a029cbd6303484a25e4d1789c5` |
| Historical 1.4.3 P06 production-source revision | `3f0ef7491ee543409a32d3f5d38c5d67180bebb871e1affd32943b4412faf720` |
| Historical 1.4.3 P06 builder-source SHA-256 | `a7ff1bba43dd090b04a39d9098a69a11843a19cc58dc5e7ac7b48a1941d975de` |
| M7-qualified source commit | `ce780af87107d90142d860f328dca4a72fea3047` |
| M7-selected simulator candidate | `candidate_v4` |
| Historical Developer ID archive source checkpoint | `36b749d20b173eb324385cdae552a9698d5d74b9` |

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
python3 script/update_version.py --set-version 1.4.5
python3 script/update_version.py --set-build 14
```

`--check` validates both version authorities without changing files.
`--set-version X.Y.Z` updates `VERSION` plus every Xcode
`MARKETING_VERSION` setting. `--set-build N` requires a positive integer and
updates `BUILD_NUMBER` plus every Xcode `CURRENT_PROJECT_VERSION` setting to
that exact value.

## Historical 1.4.3 source target

Version 1.4.3 build 12 makes the shared clock policy return every exactly
representable rational before consulting an admitted boundary. Only an
incommensurate value may use an independently admitted adjacent floor or
ceiling tick. The durable coordinator separately requires the terminal decoded
ordinal to account for the encoded primary-video sample inventory. The same
source target preserves singleton audible AAC track groups and exposes the
existing diagnostic journal through **JSON…** and **Markdown…**, plus
current-process unified logs through **App Logs…**.

The published source passed the named site-057 regression, the full macOS
Debug scheme (586 of 590 passed, zero failed, four explicit opt-in skips), 388
of 388 repository Python contracts, universal Release analysis, and the
short-source production workflow with 66 of 66 postvalidation checks. No
version 1.4.3 application archive was created in this work. Building, signing,
notarizing, and distributing the application remain owner actions.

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

Version 1.4.2 build 11 repaired Settings and Queue cache confirmations and read
back durable queue state after
cleanup. Three isolated-store tests verified completed, failed, cancelled,
paused, and contained
job deletion; the full Debug result bundle reports 543 tests, with 540 passed,
zero failed, and three expected skips. A local universal Apple Distribution
TestFlight archive is at
`/Users/jimdaley/Library/Developer/Xcode/Archives/2026-10-01/Mirmir-1.4.2-11-TestFlight.xcarchive`.
Its identity, embedded Mac Team Store profile, timestamped Apple Distribution
signature, architectures, and matching dSYM UUIDs passed audit; it has not
been uploaded or installed. The owner-authorized live cache clear
removed 18 finished and four unfinished records through the product's deletion
methods. The then-installed 1.4.1 build-10 app reopened with zero jobs and an
enabled location chooser. The current `/Applications/Mirmir.app` is 1.4.2
build 11.

Version 1.4.1 build 10 uses a
shared exact-or-admitted-adjacent media-clock policy for terminal and
nonterminal deterministic segment boundaries and reconstructs exact nominal
frame starts from frame ordinal. Before the October 1 cache clear, the Ferris
job had 148,140 committed
frames and a 36-frame remainder; it has not been resumed, finalized, or used as
completion evidence. Its cached checkpoint, segments, and recovery lock were
subsequently removed with owner authorization.

A local universal archive at
`/Users/jimdaley/Library/Developer/Xcode/Archives/2026-09-30/Mirmir-1.4.1-10-TestFlight.xcarchive`
is signed with Apple Distribution for team `9AQ2C2838M` and passes strict
signature verification. Its executable and dSYM UUIDs match for both `arm64`
and `x86_64`. It has not been uploaded, notarized, or installed over
`/Volumes/DockCase/Apps/Mirmir.app`, and does not establish shipping. The
previously documented Desktop path is not present.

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
