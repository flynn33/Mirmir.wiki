# Settings and Diagnostics

Version 1.4.0 exposes cache management and the existing persistent, exportable
diagnostic journal.
The current development instrumentation is deliberately detailed and will be
reviewed before shipping. Diagnostic records are support evidence; they are
not by themselves proof that a particular job completed correctly.

## Workflow cache

Settings shows the current workflow-cache path, availability, and finished and
unfinished job counts. **Choose Location…** stores a security-scoped bookmark
for a local folder, mounted drive, or mounted share. **Use Internal Storage**
returns to Application Support.

Mirmir uses one cache root at a time and does not migrate jobs silently. If any
jobs exist, the UI states **Delete the jobs in this cache before changing its
location.** If the custom location is unavailable, the UI preserves the path
and offers both recovery choices without deleting data on that root.

Confirmed **Delete Finished Jobs…**, **Delete Unfinished Jobs…**, and **Clear
Cache…** actions remove only inactive durable jobs and recognized queue-owned
temporary files. Active processing, committing, verifying, and recovery states
are rejected until paused or cancelled. Completed output movies are outside
the cache ownership filters and are not deleted. See
[Cache Management](Cache-Management) for the exact lifecycle and path rules.

## Resource utilization

Deterministic resource allocation is a post-first-release target and is not
part of version 1.4.0. Apple-native routes keep framework-controlled
scheduling, and an explicit backend is never silently replaced to change
utilization.

## Diagnostic journal

The single journal is `diagnostics-v1.jsonl`, owned by
`Mirmir/Modules/Diagnostics`. It records stable typed events for processing,
durable checkpoint commits, final migration, verification, publication, and
failure. Session, job, workflow, queue-item, and correlation identifiers
connect related events. It does not store media bytes.

Development failure records include the requested and actual backend,
fallback state, source/requested/effective geometry, pixel format, color/HDR,
exact sample timing, `dv4_timing_*` site, durable checkpoint state, disk and
volume facts, opened audio topology, nested `NSError` frames, raw local paths,
and file/function/line. Cancellation, ENOSPC, geometry rejection, timing
failure, and atomic-publication failure remain distinct codes.

The production JSONL journal is bounded to:

- 90 days;
- 50,000 records;
- 128 MiB total; and
- 128 KiB per record.

The Diagnostics health panel reports storage mode, retained bytes/records,
pruning, rejected records, corrupt-tail recovery, and persistence failures.
If a write fails, Mirmir retains subsequent events in a bounded in-memory
fallback for that app session so they remain inspectable and exportable. That
fallback does not survive relaunch and is labeled honestly.

## Export

Use **Export JSON** for machine-readable support and test analysis, or
**Export Markdown** for a human-readable report. Both use the same existing
Diagnostics component, native save panel, deterministic ordering, privacy
validator, and a 256 MiB output limit. An invalid or oversized export fails
explicitly.

The development contract intentionally retains local source, output, and
checkpoint paths and ordinary forensic error strings. It rejects
credential-shaped values, authorization fields, passwords, secrets, tokens,
and security bookmarks. Shipping redaction remains a separate pre-release
decision.

## Production emission and verification

The production cadence validator records the exact off-lattice failure before
throwing error 16, even when task-local processing context is absent. In that
case, the timing site, exact rationals, sample index, source location, and nested
error persist while unavailable job/workflow/queue fields remain absent.
Conventional and Deterministic v4 processing, atomic output publication,
checkpoint publication/commit, and coordinator progress/finalize boundaries
submit to the same store. Finalize records use the durable job's actual
checkpoint-head path on both success and failure.

The diagnostic XCTest suite includes integration tests that invoke the
production cadence validator and `AtomicOutputFile.publish()` under an isolated
binding of the production recorder, then snapshot and export the existing
store. They do not construct the asserted diagnostic events by hand.
The suite also invokes the context-free production cadence path and the
production finalize recorder, verifying the timing site and durable checkpoint
path in the existing store and export.

The build-10 development tree completed the fresh full serial macOS Debug scheme
with 540 tests: 537 passed, zero failed, and three expected opt-in capture tests
skipped.
This does not replace extended large-media qualification.

## Screenshot status

The repository's older `images/settings-light.png` and
`images/diagnostics-light.png` files predate the 1.4.0 interface. They are not
embedded here and must not be treated as current UI evidence.

See [Troubleshooting](Troubleshooting),
[Dashboard Telemetry](Dashboard-Telemetry), and
[Security and Privacy](Security-and-Privacy).
