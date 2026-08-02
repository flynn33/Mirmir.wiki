# Versioning and Release Workflow

Mirmir separates **version synchronization** from **software release**. Repository automation can calculate and commit a pull request’s marketing version, but packaging, signing, notarization, changelog finalization, tagging, and publication remain deliberate manual actions.

## Current identity

As of 2026-08-02:

| Field | Value |
| --- | --- |
| Canonical marketing version | **1.2.0** |
| Xcode <code>MARKETING_VERSION</code> | **1.2.0** |
| Build number / <code>CURRENT_PROJECT_VERSION</code> | **2** |
| Bundle short version | <code>$(MARKETING_VERSION)</code> |
| Bundle build version | <code>$(CURRENT_PROJECT_VERSION)</code> |

The marketing version and build number are different identities. Updating one does not automatically establish a policy for the other.

## Version format

Mirmir uses three nonnegative integer components:

<code>release.feature.patch</code>

The parser accepts canonical decimal forms such as <code>1.2.0</code>. It rejects prefixes, missing or extra components, negative components, and leading-zero forms such as <code>01.2.3</code>.

Given base version <code>1.2.3</code>:

| Pull-request label | Meaning | Target |
| --- | --- | --- |
| <code>release</code> | Increment release; reset feature and patch | <code>2.0.0</code> |
| <code>feature-release</code> | Increment feature; reset patch | <code>1.3.0</code> |
| <code>patch/hotfix</code> | Increment patch | <code>1.2.4</code> |
| No version label | Preserve base version | <code>1.2.3</code> |

Exactly zero or one recognized version label is allowed. Multiple recognized labels fail the update job rather than choosing one by precedence.

## Sources of version truth

<code>VERSION</code> is the repository’s canonical marketing-version file. Every <code>MARKETING_VERSION</code> assignment in <code>Mirmir.xcodeproj/project.pbxproj</code> must match it.

<code>Mirmir/Info.plist</code> must keep indirection intact:

- <code>CFBundleShortVersionString = $(MARKETING_VERSION)</code>;
- <code>CFBundleVersion = $(CURRENT_PROJECT_VERSION)</code>.

The synchronization tool rejects a literal bundle version because it would create another independent value. It writes each changed file using a temporary-file replacement, then validates repository consistency. The replacements are individually safe writes; they are not a cross-file transaction.

## Pull-request automation

~~~mermaid
flowchart TD
    A["PR opened, reopened, labeled,<br/>unlabeled, or synchronized"] --> B{"Head repository is<br/>this repository?"}
    B -- "No: fork PR" --> C["Do not run write job"]
    B -- "Yes" --> D["Cancel superseded run for this PR"]
    D --> E["Read recognized version labels"]
    E --> F{"More than one?"}
    F -- Yes --> G["Fail: conflicting labels"]
    F -- No --> H["Fetch base branch"]
    H --> I{"Base contains VERSION?"}
    I -- Yes --> J["Read base VERSION"]
    I -- No --> K["Bootstrap only from one unique<br/>base MARKETING_VERSION"]
    J --> L["Calculate target from base + label"]
    K --> L
    L --> M["Update VERSION and every<br/>MARKETING_VERSION"]
    M --> N["Run synchronization check"]
    N --> O{"Tracked version files changed?"}
    O -- No --> P["Exit: target already applied"]
    O -- Yes --> Q["Commit as github-actions[bot]"]
    Q --> R["Push to PR head branch"]
~~~

The workflow’s important safety properties are:

- **Same-repository only.** Fork pull requests do not receive repository write authority.
- **Base-derived.** The target is calculated from the current base branch rather than incrementing the PR’s already-modified value.
- **Idempotent.** Re-running the workflow resolves to the same target; it does not repeatedly bump.
- **Serialized per PR.** New runs cancel older in-progress runs for the same pull request.
- **Conflict rejecting.** Multiple version labels fail.
- **Explicit staging.** Only <code>VERSION</code> and the Xcode project are staged by the bot.

If an older base branch lacks <code>VERSION</code>, the workflow can bootstrap only when the base project contains exactly one unique valid marketing version.

## Read-only version checks

The <code>Check version tracking</code> workflow runs on pushes to <code>main</code> and all pull requests with read-only contents permission. It performs:

1. <code>python3 script/update_version.py --check</code>;
2. <code>python3 script/test_update_version.py</code>.

The check fails when:

- [VERSION](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/VERSION) is malformed;
- any Xcode marketing version differs;
- the Xcode project contains no marketing version;
- Info.plist does not reference the expected Xcode settings.

The Python test suite independently verifies increments, malformed-input rejection, exact updates, project drift, and bundle-version indirection.

## Local commands

Validate without changing files:

~~~bash
python3 script/update_version.py --check
~~~

Set an exact version:

~~~bash
python3 script/update_version.py --set-version 1.2.0
~~~

Calculate a target from a base and apply it:

~~~bash
python3 script/update_version.py \
  --base-version 1.1.4 \
  --bump feature-release
~~~

Run the version tests:

~~~bash
python3 script/test_update_version.py
~~~

Use one action at a time. The tool rejects ambiguous combinations.

## What automation does not do

Version automation does **not**:

- increment <code>CURRENT_PROJECT_VERSION</code>;
- edit the changelog;
- create a Git tag or GitHub Release;
- build an Archive;
- choose signing certificates or provisioning identities;
- validate distribution entitlements;
- notarize or staple;
- upload to an app store, website, package registry, or update feed;
- grant permission under the ASH license;
- certify P05/P06 ASH release status.

A version commit means only that repository marketing-version locations agree.

## Manual release workflow

The following checklist is the expected operator workflow. Adapt it to the actual distribution channel and signing identity.

### 1. Establish scope

- Confirm the intended source commit and a clean/understood working tree.
- Select the correct version increment.
- Review user-visible changes and known limitations.
- Confirm whether any ASH-derived material or notices changed.

### 2. Synchronize identity

- Apply or verify the marketing version.
- Deliberately set the build number.
- Run the version check and six version tests.
- Confirm About Mirmir displays the expected version/build.

### 3. Finalize documentation

- Move release notes from **Unreleased** into the dated version section.
- Confirm README requirements and limitations still match the product.
- Update wiki snapshot facts where necessary.
- Review legal notices and the bundled ASH license.

### 4. Verify software

- Run the full XCTest suite on the supported macOS/Xcode baseline.
- Record the test count and environment.
- Exercise representative CPU, Metal, and Apple-native routes.
- Confirm explicit unavailable reasons on unsupported routes.
- Confirm cancellation removes partial output.
- Confirm final media validation and atomic publication.
- Inspect Dashboard labels to ensure route state is not presented as GPU utilization.

### 5. Archive and inspect

- Create a Release archive from the exact commit.
- Inspect <code>CFBundleShortVersionString</code> and <code>CFBundleVersion</code>.
- Inspect the final entitlements and Hardened Runtime.
- Confirm application resources include <code>ASH-Model-LICENSE.txt</code>.
- Confirm application icon, copyright, and About acknowledgments.

### 6. Sign, notarize, and staple

- Sign with the intended distribution identity.
- Validate the signature and designated requirements.
- Submit the exact artifact for notarization.
- Wait for success and inspect failures if any.
- Staple and validate the ticket where the distribution form supports it.

### 7. Publish

- Create the intended tag only after the artifact is final.
- Publish release notes and checksums if the channel uses them.
- Upload the exact signed/notarized artifact.
- Verify the downloaded artifact, not just the local archive.
- Record the release commit, tag, build number, notarization result, and artifact digest.

### 8. Post-release

- Confirm the public version and links.
- Return the changelog to an **Unreleased** section for future work.
- Track regressions against the exact build.

## Rollback and correction

Because publication is manual, a mistaken version commit can be corrected through a normal reviewed commit before release. Do not reuse a published build identity casually. If an artifact was already distributed, choose a clear corrective version/build, document the issue, and preserve the audit trail.

The bot’s idempotence prevents label toggles or synchronize events from creating a chain of accidental increments, but it cannot decide release policy on behalf of maintainers.

## Source map

- [VERSION](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/VERSION)
- [script/update_version.py](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/script/update_version.py)
- [script/test_update_version.py](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/script/test_update_version.py)
- [.github/workflows/update-pr-version.yml](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/.github/workflows/update-pr-version.yml)
- [.github/workflows/version-check.yml](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/.github/workflows/version-check.yml)
- [Mirmir/Info.plist](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Info.plist)
- [Mirmir.xcodeproj/project.pbxproj](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir.xcodeproj/project.pbxproj)
- [CHANGELOG.md](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/CHANGELOG.md)

See [Testing and Verification](Testing-and-Verification), [Security and Privacy](Security-and-Privacy), and [Legal, Licensing, and Notices](Legal-Licensing-and-Notices) before distribution.
