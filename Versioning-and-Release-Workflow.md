# Versioning and Release Workflow

Repository identity and distribution are separate. Synchronizing version
fields, building, signing, or even notarizing one artifact does not imply that
it has been published.

## Current identity

| Field | Value |
| --- | --- |
| Canonical marketing version | 1.3.0 |
| Canonical build number (`BUILD_NUMBER`) | 3 |
| Xcode `MARKETING_VERSION` | 1.3.0 |
| Xcode `CURRENT_PROJECT_VERSION` | 3 |
| Application bundle identifier | `com.mirmir.app` |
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
python3 script/update_version.py --set-build 3
```

`--check` validates both version authorities without changing files.
`--set-build N` requires a positive integer and updates `BUILD_NUMBER` plus
every Xcode `CURRENT_PROJECT_VERSION` setting to that exact value.

## Current archive boundary

A universal arm64/x86_64 Developer ID archive for the checkpoint above has
been built and audited. Its bundle version, source/build receipt, signatures,
Hardened Runtime, entitlements, and packaged P06 assets passed the archive
audit. The expected state is still pre-notarization.

The owner retains responsibility for notarization, stapling, distribution,
download verification, tagging, and any publication record. The final M7
quality, performance, parity, preservation, recovery, support, P06 reproduction,
notarized-smoke, and aggregate checks must remain bound to one candidate.

## What version automation does not do

The tool can set an exact build number, but it does not decide when or why the
operator should change it. Version automation also does not finalize release
notes, build an archive, choose a signing identity, notarize, staple, tag,
upload, publish, or certify the P06 release gates.

Sources: [VERSION](https://github.com/flynn33/Mirmir/blob/b5a5261d4b1b30b383cb7733f6d1fe2ffa7e5315/VERSION),
[BUILD_NUMBER](https://github.com/flynn33/Mirmir/blob/b5a5261d4b1b30b383cb7733f6d1fe2ffa7e5315/BUILD_NUMBER), and
[version script](https://github.com/flynn33/Mirmir/blob/b5a5261d4b1b30b383cb7733f6d1fe2ffa7e5315/script/update_version.py).
