# Versioning and Release Workflow

Mirmir is a native macOS video upscaler for Macs with **Apple silicon**.
The current candidate is **1.7.2 (21)**. Debug and Release target **arm64 only**;
Intel and Rosetta are outside the supported product scope by the owner's
November 6, 2026 instruction. Earlier universal results remain historical.

Default Debug build-for-testing, Release build and Release Archive pass with
zero compiler warnings/errors. All three arm64 application signatures verify
strictly; the Archive has no debugger entitlement. The authenticated binding
preserves all twelve deterministic engine payloads byte for byte. Current
archive/support checks pass. Current release consumers now use explicit arm64
policy, with historical contracts retained; remaining processing, scale,
platform and incident work stays open.

## Earlier source-bound snapshots

Current candidate **1.7.2 (20)**, source `a7eb1a55`, passes both original fresh-model lifecycle tests and the current-source physical Apple quality processing tests. Complete native/independent readback verifies 483 output frames. The ready-model guest refusal is independently reproduced through Apple-only session calls. Optimized correctness and four diagnostic capture selectors pass; controlled paired release-performance qualification remains open, alongside integrated-host, complete-candidate scale/recovery, physical Intel and incident-attribution requirements. [Results and boundaries](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-model-gates-a7-01/REPORT.md). Existing fresh-download build/dependency/development-exclusion evidence remains bound to unchanged shipping inputs.

Latest candidate: **1.7.2 (20)** on `hrafen/export-readiness`. Share the writer and planner codec constraints with Start/queue preflight, preserving the deterministic engine and selected source/backend. The real CPU/Metal replay and 53 affected tests pass; complete independent HEVC readback matches the baseline. Standard Debug/universal Release build without warnings/errors; all 89 development markers remain excluded. Full shipment qualification is unfinished. [Bound source and evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/export-readiness-01/REPORT.md). A fresh GitHub download of `966b9fa69` now matches all 12,675 files/modes and builds universal Release with zero warnings/errors, contained dependencies and excluded development instrumentation. [Fresh-build evidence](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/export-readiness-fresh-download-01/REPORT.md). Earlier results below retain their own source identities.

Mirmir **1.7.2 (20)** on `hrafen/development-storage-binding` builds in Debug and universal Release with zero warnings/errors. A fresh GitHub download of `d17ae3080` matches all 9,507 files/modes, builds successfully with contained dependencies, and excludes all 89 audited development markers from both Release architectures. [Fresh build](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/fresh-download-storage-binding-01/REPORT.md).

Current hosted storage admission passes 55 tests. The full guest target records **1,185 passed, 4 failed, 21 skipped**, plus eight runtime warnings. The missing-source setup failure passes a separate corrected-input follow-up; the three native cases pass separately on the physical Mac. Two required physical Apple quality opt-ins also pass, with all 483 output frames and audio verified by native and independent readers. All 177 prior jobs remain unchanged. [Hosted results](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/hosted-storage-regression-03/REPORT.md) · [Physical results](https://github.com/flynn33/Mirmir/blob/hrafen/development-storage-binding/docs/stabilization/evidence/physical-current-media-04/REPORT.md). **Shipment qualification remains unfinished.**

Repository identity and distribution are separate. Synchronizing version
fields, building, signing, or even notarizing one artifact does not imply that
it has been published.

## Current identity

| Field | Value |
| --- | --- |
| Canonical marketing version | 1.7.2 |
| Canonical build number (`BUILD_NUMBER`) | 21 |
| Xcode `MARKETING_VERSION` | 1.7.2 |
| Xcode `CURRENT_PROJECT_VERSION` | 21 |
| Application bundle identifier | `com.mirmir.app` |
| Historical signed 1.7.1 source commit | [47219b17](https://github.com/flynn33/Mirmir/commit/47219b17961551230eec5203db470d166e205a7f) |
| Historical 1.6.0 source on `main` | [817f1f2](https://github.com/flynn33/Mirmir/commit/817f1f2f56f5b59a5d36818505c368e12069bf48) |
| Signed 1.6.0 implementation commit | [ebde383](https://github.com/flynn33/Mirmir/commit/ebde38364a2582b6a601c00830c6faac4d3ae07e) |
| Historical 1.5.0 published source | [`cc0f9b2e47e212d9a98c7b28dad906ed2ec0e0ea`](https://github.com/flynn33/Mirmir/commit/cc0f9b2e47e212d9a98c7b28dad906ed2ec0e0ea) |
| Historical installation check, October 7 | Signed universal 1.7.0 (17) repair installed and launched; exact executable identity, strict signature and native About version/build verified |
| Earlier October 7 installation check | 1.6.0 (16), before the finish-stage repair; original app and cache remain backed up |
| Historical installation check, October 6 | `/Applications/Mirmir.app` 1.5.0 (15) |
| Historical 1.6.0 validation bundle | Separate temporary build; not an installed replacement |
| Historical installed application, checked October 4 | `/Applications/Mirmir.app` 1.4.5 (14) |
| Historical version 1.4.5 published source | `3a1b3481a19106d895306c2f20b0833d27fabc9e` |
| Version 1.4.2 published source checkpoint | `1298fef03d4273d40c0d60df8146956c6ce1b740` |
| Clock-policy source repair checkpoint | `888085816b22bb2624e8b45a45d9a4f15adeba85` |
| Historical 1.4.3 P06 semantic runtime-manifest identity | `b58b8e53d083b0f15d9a3027c2f043f07f1657a029cbd6303484a25e4d1789c5` |
| Historical 1.4.3 P06 production-source revision | `3f0ef7491ee543409a32d3f5d38c5d67180bebb871e1affd32943b4412faf720` |
| Historical 1.4.3 P06 builder-source SHA-256 | `a7ff1bba43dd090b04a39d9098a69a11843a19cc58dc5e7ac7b48a1941d975de` |
| M7-qualified source commit | `ce780af87107d90142d860f328dca4a72fea3047` |
| M7-selected simulator candidate | `candidate_v4` |
| Historical Developer ID archive source checkpoint | `36b749d20b173eb324385cdae552a9698d5d74b9` |

Current P06 asset identities are recorded in the
[current qualification status](https://github.com/flynn33/Mirmir/blob/main/docs/v4/CURRENT_QUALIFICATION_STATUS.md).
The 1.4.3 hashes above retain their historical source scope.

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
python3 script/update_version.py --set-version 1.7.2
python3 script/update_version.py --set-build 20
```

`--check` validates both version authorities without changing files.
`--set-version X.Y.Z` updates `VERSION` plus every Xcode
`MARKETING_VERSION` setting. `--set-build N` requires a positive integer and
updates `BUILD_NUMBER` plus every Xcode `CURRENT_PROJECT_VERSION` setting to
that exact value.

## Version 1.7.1 main-window correction

Version **1.7.1 build 19** adds **Window > Show Main Window** (**Command-0**)
to reopen or focus the existing workspace after closing it. App Review reported
the missing reopening action in 1.7.0 (18) on October 15, 2026.
Native menu lifecycle, version alignment, and the development-signed universal
Release build passed. Full native Debug passed 661 tests with zero failures and
13 skips; Release passed 656 tests with zero failures and 13 skips. Both
xcresults reported no runtime warnings; compiler warning/error counts are zero.
Upload and resubmission remain owner actions. See
[Window Lifecycle](Window-Lifecycle).

## Historical version 1.7.0 finish-stage repair

The repair retains canonical version **1.7.0** and build **17** throughout the
app and test Xcode configurations. Debug and Release project settings treat
Swift and C compiler warnings as errors. The actual repository Xcode project
built for Any Mac (arm64, x86_64) at 5:55 PM on October 7 with an empty
unfiltered Issue Navigator. Durable assembly and migration now verify
the observed remuxing representations while preserving exact payload, timing,
format, metadata and source-completeness obligations. Full saved-job production
finalization and independent published-movie checks passed. The signed
universal repair is installed and launched on the host. Native Debug passed
658 tests with zero failures and 12 explicit opt-in skips. Fresh native Release
passed 653 tests with zero failures and 13 opt-in skips, with no runtime
warnings. The complete migration suite passed 102/102 with no skips.

Original app/source/cache backups and historical queue state are preserved.
Saved GPU frames were recovered without repeating the GPU stage. This repair
does not close the separate decoded-parity or runtime source-identity
qualification gates. See
[Deterministic Finalization Repair](Deterministic-Finalization-Repair).

## Earlier version 1.7.0 spatial feature update

Version 1.7.0 build 17 advances the feature component using the canonical
version tool. Both deterministic routes add bounded parallel spatial
conditioning with original boundary-row snapshots, worker-owned three-row
rings, exact integer output, and joined completion. Frames, temporal history,
source authentication, quality checks, output verification, and durable commits
retain their existing contracts. The 3840×1632 spatial stage measured 91.325 ms
serial versus 10.248 ms with 14 workers across five alternating pairs after
warmup: **8.91×**, with exact pixels and controls.

Earlier spatial-publication 1.7.0 (17) native Debug/Release test builds and the
universal production
Release build succeeded with zero compiler warnings or errors. The production
app retains `com.mirmir.app`, includes arm64 and x86_64, and passes strict/deep
signature verification. Xcode's actual repository Any Mac build succeeded at
2:04 PM on October 7 with an empty unfiltered Issue Navigator. These are build
results, separate from native suite and runtime qualification.

The earlier spatial-publication default Debug suite passed 635 tests (641 total) and Release passed
630 (636 total), each with zero failures and six opt-in skips. The explicitly
enabled one-frame 4096×2160 → 8192×4320 CPU
allocation gate passed 1/1 with zero failures and skips. All three test receipts report no
runtime warnings. The passing fresh suites do not identify or repair the
earlier failed Release run.

The pre-version-alignment native candidate passed Debug with 635 tests, zero
failures, and six opt-in skips. Release passed 630 tests with one strict decoded
H.264 parity failure and five opt-in skips. All 156 pre-encoder frames match;
25 decoded ordinals differ. Four traced repeats match, but the cause remains
unknown. At that checkpoint the runtime source-identity gate exited 2, and runtime production stopped
at stale frozen capture-observer locks (16 of 17 checks passed). The unsealed
development quality replay and stage timings do not close those gates.
Runtime assets and trust constants were unchanged at that checkpoint. The
October 24 source-closure rebuild is separate; historical seals remain unchanged. See [Deterministic Spatial Parallelism](Deterministic-Spatial-Parallelism)
and [Testing and Verification](Testing-and-Verification). Source publication
and binary distribution remain separate from these open qualification issues.

## Historical version 1.6.0 feature update

Version 1.6.0 build 16 advances the feature component. Independent motion
blocks execute in bounded parallel batches; fixed row-major result assembly,
integer reduction, and candidate ties preserve the original motion semantics.
Frames and temporal history remain sequential. Active work holds a scoped
user-initiated process activity, which ends on completion, pause, cancellation,
or failure and is reacquired for resume or publication recovery. Display sleep
remains allowed. The planner also recognizes exact NTSC cadence from narrowly
qualified rounded short-track metadata while keeping decoded timestamp
validation unchanged. Final migration includes preserved pass-through PCM
sample clocks and reapplies planned audio edits when refining the movie clock.

Final native suites passed: Debug 628 passed, 0 failed, 5 opt-in skips;
Release 623 passed, 0 failed, 5 opt-in skips. The universal Release app passed
for `arm64 x86_64`, reports 1.6.0 (16), has a verified signature and no embedded
XCTest bundle. Both test-build logs and the universal build log contain zero
compiler warnings and errors. The corrected native 66-frame 1080p-to-4K production workflow
passed, independent output verification passed 35/35 checks, and optimized
motion benchmarks retained identical fields. Source was published on `main`
at [817f1f2](https://github.com/flynn33/Mirmir/commit/817f1f2f56f5b59a5d36818505c368e12069bf48)
through [PR #50](https://github.com/flynn33/Mirmir/pull/50), containing signed
implementation [ebde383](https://github.com/flynn33/Mirmir/commit/ebde38364a2582b6a601c00830c6faac4d3ae07e).
Jim Daley merged it normally after attribution and roadmap checks passed;
no admin bypass was used. This records source publication only. See
[Testing and Verification](Testing-and-Verification) and
[Deterministic Motion Parallelism](Deterministic-Motion-Parallelism). No binary
distribution claim follows from source synchronization.

## Historical version 1.5.0 source update

Version 1.5.0 build 15 reuses validated diagnostic history while the journal
revision is unchanged, omits duplicate checkpoint successes, and stores sparse
active-job summaries and process samples. Detailed errors, recovery, and final
publication remain. Summaries separate cumulative source authentication,
segment processing, and checkpoint commit/working cleanup for the current
execution. Process CPU counters are converted from Mach ticks before calculating
percentages. The deterministic scaler restores cheaper NV12/P010 validation,
and source hashing avoids per-chunk copies while retaining the full-source
read and SHA-256 authentication at every segment boundary.

The fresh 1.5.0 clean full Debug scheme completed 598 tests: 594 passed, zero
failed, and four existing opt-in skips. A clean universal `arm64 x86_64` Release
build passed. Both logs have zero errors and warnings, and Xcode showed
**Build Succeeded** and **No Issues** for the correct GitHub project at 13:09 on
October 4. Version tests passed 9 of 9 and roadmap tests passed 5 of 5. Unused
App Intents metadata-extraction tasks were omitted from the project.

At that checkpoint the historical hot-path replay passed 12 of 13 checks. The
P06 source-provenance gate failed for both 1.4.5 and that update. The October 24
repair and current tests are recorded separately above. No full-length matched throughput run,
1.5.0 application archive, installation, or binary distribution is asserted.

## Historical 1.4.5 and 1.4.4 source corrections

Version 1.4.4 restored the specified product, matching test, and pixel-buffer
benchmark files to their `1298fef` baseline, retaining the shared clock policy,
development diagnostics, and singleton AAC repair in other paths. Version
1.4.5 removed the obsolete test references left by that restoration. Its named
site-057 regression and version checks passed, but the full Swift scheme was
not run then. The historical benchmark suite passed 12 of 13 tests; a replay
reported that the prepared-direct evidence's engine-source manifest differs
from the authoritative source. That evidence was not resealed.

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
enabled location chooser. These are historical maintenance observations.
The installed `/Applications/Mirmir.app` was checked on October 4 as 1.4.5 (14);
it is separate from the current 1.7.2 (20) source target.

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
[full sealed evidence](https://github.com/flynn33/Mirmir/tree/ced723ef7f2304083356d41e14b3cd58d89f55d9/docs/v4/evidence/m7-simulation-selection-2026-09-21)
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
