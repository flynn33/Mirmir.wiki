# Cache Management

Mirmir 1.7.2 build 20 retains one explicit durable workflow-cache root and
repairs confirmed controls for removing inactive job data. The cache stores queue
records, private source snapshots, checkpoints, resumable state, and recognized
working artifacts. It does not own completed output movies.

## Choose the cache location

Open Settings and use **Choose Location…** to select a local folder, mounted
removable drive, or mounted network share. Mirmir saves a security-scoped
bookmark and creates or opens `Mirmir/WorkflowV4` beneath the selection.
**Use Internal Storage** returns to the application-support workflow root.

Settings always shows the current path. A custom cache can be changed only
when it contains no jobs. The UI states **Delete the jobs in this cache before
changing its location.** Mirmir does not migrate or abandon existing jobs.
The sandbox cache remains on the Mac when the application bundle is reinstalled.

If a saved custom location cannot be reopened, Settings reports the unavailable
path and keeps **Choose Location…** and **Use Internal Storage** available.
Returning to internal storage does not delete or move data on the unavailable
root.

## Delete job data

Queue-row Delete is available for queued, paused, contained, completed, failed,
safe-halt, and cancelled jobs. Settings provides confirmed **Delete Finished
Jobs…**, **Delete Unfinished Jobs…**, and **Clear Cache…** actions with live
counts.
One workspace presenter handles the confirmations. After confirmation, Mirmir
awaits cleanup and reads back the queue. **Choose Location…** enables when the
last job is gone.

Deletion is rejected for probing, planned, running, pausing, verifying,
committing, and recovering jobs. Pause or cancel active work first. A bulk
operation fails before deletion if a selected active job is present.

## What remains safe

Job deletion is limited to the exact validated
`<workflow-root>/jobs/<job-id>` directory. Clear Cache additionally removes only
`.mirmir-job-*.partial.segment.mov` and
`.mirmir-job-*.assembled-video.mov` entries in the private working directory.
Unknown files are retained. Symlinked or parent-mismatched job directories fail
closed.

Completed destination movies are outside these path filters. Every deletion
confirmation states that completed outputs are retained, and automated tests
verify their bytes remain unchanged after individual, bulk, and clear-cache
operations.

## Verification boundary

Automated coverage includes location selection, bookmark persistence,
unavailable-root recovery, individual deletion, both bulk selections, clear
cache, output preservation, replay, and active-job rejection. A real physical
volume eject was not automated; unavailability is injected at the bookmark
resolution boundary so the recovery path is deterministic and does not disturb
mounted user volumes. Three historical 1.4.2 isolated-store tests seeded completed,
failed, cancelled, paused, and contained jobs and verified finished, unfinished,
row, and Clear
Cache cleanup, owned-file removal, destination preservation, zero counts, and
the enabled location gate. The 1.4.2 full Debug result bundle reports 543 tests:
540 passed, zero failed, and three expected opt-in skips. After fixture proof,
the owner authorized live cleanup through the same view-model methods. The
then-installed 1.4.1 build-10 app reopened the same root with zero jobs and
**Choose Location…** enabled; its binary was not replaced during that
maintenance. These are historical maintenance observations. The installed
`/Applications/Mirmir.app` was checked on October 4 as 1.4.5 (14), separate from
the current 1.7.2 (20) source target.

## Verified native-input projections

The workflow cache also owns derived AVI decode assets. Original source hashes
remain authoritative; cold entries require complete packet, timing, format and
PCM verification, and published media is immutable. Active readers retain shared
leases. A private namespace lock coordinates creation, lease acquisition,
publication and inactive clearing across resolver instances. Clear Cache retires
inactive projections while preserving active readers and original/output movies.
Location changes preserve leases on the previous root and use the new root for
future opens. The 16 GiB retention budget does not reject a single larger active
input when actual disk capacity and headroom permit it. Release then makes that
entry eligible for eviction. Source corruption, cancellation, concurrent clear,
location change and retention have functional regressions; see
[Testing and Verification](Testing-and-Verification).
