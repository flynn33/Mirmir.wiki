# Journal Replay and Startup

A fresh GitHub download of `e2d11afb4` builds universal **Release 1.7.2 (20)** with zero warnings or errors. All 9,215 files and modes match Git, dependency inputs remain repository-contained, and both Release architectures exclude the audited development instrumentation. This verifies the journal-repair source; fresh-process recovery and full shipment acceptance remain open. [Fresh-download evidence](https://github.com/flynn33/Mirmir/blob/hrafen/journal-replay-repair/docs/stabilization/evidence/fresh-download-journal-repair-01/REPORT.md).

The journal replay candidate loads 169 retained jobs in 5.2 seconds versus 205.2 seconds for the preceding Release in the same guest. All 100 selected component tests pass, including the 2,160-boundary metadata gate; universal Debug/Release build without warnings or errors, and development instrumentation is excluded. Version remains **1.7.2 (20)**. Fresh-process recovery, full acceptance and shipment remain open. Earlier results below retain their recorded source boundaries.

The journal reuses a replay result only when freshly read durable bytes, replay offset and verified initial state match exactly. Every open still acquires the cross-process lock, synchronizes and reads files, and validates store/snapshot authority. A peer append, changed bytes or changed snapshot state forces replay. No disk schema or engine mathematics changes.

The macOS 26.0 comparison preserves all 169 completed jobs. Baseline launch preserves all 3,399 original files and creates twelve expected empty recovery locks; candidate launch preserves all 3,411 files exactly. The original inventory assertion and observer corrections remain documented. One observed launch per executable, with five-second readiness polling, does not establish every platform or saved-job condition.

[Source-bound report, commands, tests and inventories](https://github.com/flynn33/Mirmir/blob/hrafen/journal-replay-repair/docs/stabilization/evidence/journal-replay-cache-01/REPORT.md).
