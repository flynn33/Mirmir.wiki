# Settings and Diagnostics

Version 1.4.0 exposes a real deterministic resource budget and a persistent,
exportable diagnostic journal. These controls are product features; neither is
evidence by itself that a particular job ran faster or completed correctly.

## Resource utilization

Settings offers four levels:

| Level | Intent |
| --- | --- |
| Efficient | Smaller parallel-work and memory budget to preserve responsiveness. |
| Balanced | Moderate default budget for ordinary upscaling. |
| High | More CPU lanes, Metal work in flight, decoder buffering, and pool/memory capacity. |
| Maximum | Largest safe budget available after host constraints are applied. |

The preference is saved for future launches. Each new deterministic CPU or
Metal job captures one immutable requested level. Running and queued jobs keep
that request; current host limits resolve one immutable effective budget when
execution starts, and the running job retains it through completion.

The resolved budget controls actual CPU worker/spatial-lane counts, Metal
in-flight work, decoder queue depth, pixel-buffer-pool minimum and prewarming,
and transient-memory ceiling. Processor capacity, estimated frame memory,
application memory, Metal capacity, thermal state, and memory pressure may
lower the effective level; Diagnostics records every clamp reason.

The setting never changes ASH coefficients, media timing, codec, segment
boundaries, fallback policy, output order, or verification requirements.
Apple-native routes keep framework-controlled scheduling.

The final counterbalanced repeated-sample timing, identical-output, and actual
high-water receipt is `PENDING_FINAL_EVIDENCE_RESOURCE_BENCHMARK`. Requested
levels and configured limits alone are not accepted as proof.

## Diagnostic journal

Diagnostics records stable typed events for job start/progress/completion,
queue submission, pause/resume/cancel, backend preparation and processing,
final migration, verification, publication, and failure. Session and
correlation identifiers connect related events. Resource records include the
requested/effective budget, clamp reasons, completed frames, CPU scheduled and
active lane high water, parallel operations, Metal submissions and in-flight
high water, decoder queue high water, pool configuration/prewarming, measured
prewarmed bytes, and transient-memory high water.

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
`images/diagnostics-light.png` files predate these 1.4.0 controls. They are not
embedded here and must not be treated as current UI evidence. Final UI/export
smoke receipt: `PENDING_FINAL_EVIDENCE_DIAGNOSTIC_EXPORT`.

See [Troubleshooting](Troubleshooting),
[Dashboard Telemetry](Dashboard-Telemetry), and
[Security and Privacy](Security-and-Privacy).
