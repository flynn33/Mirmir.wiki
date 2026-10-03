# Security and Privacy

Mirmir is a sandboxed, Hardened Runtime macOS application. Normal media
processing is local and access is scoped to user-selected files.

## File access

- Security-scoped bookmarks support durable access for queued and paused jobs.
- The selected workflow-cache root uses an app-scoped security-scoped bookmark;
  an unavailable custom root can be abandoned for internal storage without
  migrating or deleting the unavailable data.
- Internal source and cache bookmarks are stored as private implementation
  locations and do not request security scope implicitly.
- Input and output identity is revalidated at execution and resume boundaries.
- Existing destinations require explicit replacement consent.
- Work artifacts are registered and kept beside the intended destination so
  final publication can remain on the same filesystem.

## Fail-closed execution

- P06 runtime artifacts are authenticated by a manifest and trust-root
  contract before engine preparation.
- Explicit backends never silently substitute another implementation.
- Unknown or contradictory media semantics are rejected.
- Resume requires compatible source, plan, runtime, and checkpoint identity.
- A durable source identity includes the authenticated original basename;
  legacy snapshots missing it require explicit re-enqueue.
- Recovery does not adopt unowned or foreign artifacts.
- Output is semantically verified before atomic publication.

## Network behavior

Mirmir does not upload source media as part of its processing workflow.
Cloud-backed or network-mounted file providers may transfer data under their
own behavior. VideoToolbox Quality may request an Apple-managed model through
the operating system.

## Diagnostic privacy

Diagnostics stores a bounded local JSONL journal under Mirmir's Application
Support container. Stable identifiers, numeric measurements, typed failure
chains, source-code locations, privacy-permitted local filesystem paths, and
ordinary forensic error prose may be recorded. Media bytes, security-bookmark
data, secret-bearing keys, and credential-shaped values are rejected before
persistence and checked again before export.

The persistent journal retains at most 128 MiB under its production policy.
The **JSON…** and **Markdown…** exports are each limited to 256 MiB. The
current-process **App Logs…** export is limited to 64 MiB and is subject to the
same credential-content validation.

If a journal write fails, Diagnostics reports the persistence failure and uses
a bounded in-memory fallback for the remainder of that app session. This keeps
the failure inspectable and exportable without silently claiming it was saved
across relaunch.

## Release trust

The prepared 1.3.0 build 3 archive is signed with a Developer ID Application
identity and contains a universal arm64/x86_64 app. Notarization and stapling
have not been completed in the documented workflow, so Gatekeeper acceptance
must not be inferred from the signature audit alone.

The local 1.4.1 build 10 archive is Apple Distribution signed and passes strict
signature verification. It is not notarized, uploaded, installed over
`/Applications`, shipped, or distributed.

The local 1.4.2 build 11 TestFlight archive is also Apple Distribution signed.
Its universal executable, bundle identity, entitlements, strict signature, and
matching executable/dSYM UUIDs were verified. It has not been uploaded or
installed over `/Applications`.

## Reporting security issues

Report issues privately when disclosure could expose media, credentials,
signing material, or a reproducible integrity bypass. Do not attach private
media unless it is necessary and authorized.
