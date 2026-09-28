# Settings and Diagnostics

Version 1.3.4 exposes a persistent, exportable diagnostic journal. Diagnostic
records are support evidence; they are not by themselves proof that a
particular job completed correctly.

## Resource utilization

Deterministic resource allocation is a post-first-release target and is not
part of version 1.3.4. Apple-native routes keep framework-controlled
scheduling, and an explicit backend is never silently replaced to change
utilization.

## Diagnostic journal

Diagnostics records stable typed events for job start/progress/completion,
queue submission, pause/resume/cancel, backend preparation and processing,
final migration, verification, publication, and failure. Session and
correlation identifiers connect related events. Records retain bounded typed
operation, stage, code, progress, and failure facts without storing media.

The production JSONL journal is bounded to:

- 30 days;
- 10,000 records;
- 10 MiB total; and
- 32 KiB per record.

The Diagnostics health panel reports storage mode, retained bytes/records,
pruning, rejected records, corrupt-tail recovery, and persistence failures.
If a write fails, Mirmir retains subsequent events in a bounded in-memory
fallback for that app session so they remain inspectable and exportable. That
fallback does not survive relaunch and is labeled honestly.

## Export

Use **Export JSON** for machine-readable support and test analysis, or
**Export Markdown** for a human-readable report. Both use the native save
panel, deterministic ordering, the same privacy validator, and a 32 MiB output
limit. An invalid or oversized export fails explicitly.

The diagnostic contract denies user filesystem paths, filenames, localized
error messages, credentials, media content, and semantically sensitive fields.
It retains stable operation/stage/code identifiers, numeric facts, bounded
typed error chains, and source-code locations needed to diagnose the product.

## Screenshot status

The repository's older `images/settings-light.png` and
`images/diagnostics-light.png` files predate the 1.3.4 interface. They are not
embedded here and must not be treated as current UI evidence.

See [Troubleshooting](Troubleshooting),
[Dashboard Telemetry](Dashboard-Telemetry), and
[Security and Privacy](Security-and-Privacy).
