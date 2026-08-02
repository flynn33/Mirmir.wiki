# Atomic Output and Failure Safety

Mirmir does not write an in-progress movie directly to the requested destination. Every job writes a hidden sibling temporary movie, validates the completed media, and only then moves or replaces the final file. Cancellation and failure discard unpublished work.

This design protects three things separately:

- The selected input is never used as an output path.
- An existing destination is not touched without explicit replacement intent.
- Incomplete or invalid output is not presented under the final filename.

## Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Temporary: Create sibling .partial.mov
  Temporary --> Writing
  Writing --> Validating: Writer completed
  Validating --> Published: Validation passes and move/replace succeeds
  Writing --> Discarded: Cancel or failure
  Validating --> Discarded: Validation or publication failure
  Published --> [*]
  Discarded --> [*]
```

Publication is the commit point. Before it, the final URL does not represent the new job.

## Preflight protections

The UI and coordinator validate the destination, and `AtomicOutputFile` performs the filesystem-specific checks again.

### Local, distinct URLs

Input and output must be file URLs selected by the user. The coordinator compares standardized file URLs and rejects a request whose output is the selected input. Processing therefore cannot overwrite its own source. A file URL can still refer to a network-mounted or file-provider-backed location.

### Existing directory

The destination's parent must already exist and be a directory. Mirmir does not invent a missing folder hierarchy or silently redirect output elsewhere. Failure is reported as output-access denial.

### Explicit overwrite

If the final destination already exists, `overwriteExistingFile` must be true. Otherwise setup fails with `outputAlreadyExists` before an `AVAssetWriter` begins. The UI can ask the user to confirm replacement or choose another filename.

The overwrite flag is captured by the `AtomicOutputFile` instance and checked again at publication, guarding against accidental policy drift during a long-running job.

## Sibling temporary file

The generated temporary name is:

```text
.mirmir-<UUID>.partial.mov
```

It is placed in the final file's parent directory. The UUID prevents predictable collisions between jobs, while the hidden `.partial.mov` suffix communicates that the file is incomplete and preserves the movie extension expected by `AVAssetWriter`.

A sibling path is important because publication can use a same-directory move or `replaceItemAt`. Mirmir does not depend on copying a completed multi-gigabyte movie from an unrelated temporary volume.

## Writing is not publication

The AVFoundation pipeline targets `temporaryURL`. During processing:

- The requested final URL remains absent or retains its prior contents.
- Backend progress does not imply the movie is valid.
- `AVAssetWriter` completion does not imply the movie has passed Mirmir's checks.
- A Finder-visible partial file, if observed, is not a supported result and is removed on ordinary cleanup.

The writer and reader are cancelled on relevant failures. A `defer` cleanup path calls `discard()` unless publication has succeeded.

## Validation gate

After the writer reports completed status, `OutputMediaValidator` independently reopens the temporary movie with precise timing. It requires all of the following:

| Check | Failure protected against |
| --- | --- |
| File size greater than zero | Empty writer output. |
| Asset is readable and playable | Broken or unsupported container structure. |
| Positive numeric duration | Empty/invalid timeline. |
| At least one video track | Audio-only or malformed output. |
| Natural size equals exact requested raster | Encoder/setting mismatch. |
| Audio exists when requested and expected | Lost preservation path. |
| First video sample is readable | Missing or corrupt head of stream. |
| A sample in the final one-second range is readable | Truncated or corrupt tail. |

The boundary-sample checks use separate `AVAssetReader` instances. The first reads from the start. The second reads the range beginning at `max(0, duration - 1 second)`. Validation is structural and behavioral; it is not a full perceptual-quality or pixel-comparison test.

No validation failure is downgraded to a warning. The temporary file remains unpublished and is discarded.

## Publication

`publish()` is lock-protected and idempotent after success.

Before changing the final path, it requires the temporary file to exist. It then uses one of two operations:

- **No current final file:** move the temporary file to the final URL.
- **Current final file and overwrite allowed:** replace the final item with the temporary item using `FileManager.replaceItemAt`.

After a successful operation, the instance records `isPublished = true`. Later cleanup calls do not remove the published file. Calling `publish()` again returns without repeating the filesystem mutation.

Filesystem errors are normalized into `outputFinalizeFailed` unless they are already a typed Mirmir error such as `outputAlreadyExists`.

## Cleanup semantics

`discard()` is also lock-protected. It removes the temporary file only when:

- Publication has not succeeded, and
- The temporary path currently exists.

Removal is best-effort because cleanup must not mask the job's primary failure. The `AtomicOutputFile` destructor calls `discard()` as a final safety net.

Cleanup is invoked for:

- User cancellation.
- Swift task cancellation.
- Probe or setup failure after temporary-path creation.
- Backend preparation/processing failure.
- Invalid source or output timing.
- Audio copy/encode failure.
- Reader or writer failure.
- Output validation failure.
- Publication failure.

Because cleanup targets only the instance's explicit UUID-named temporary path, it does not perform broad directory deletion or glob-based cleanup.

## Cancellation behavior

Cancellation is cooperative. The coordinator marks its current `ProcessingCancellation`, and the media session checks it during video processing, writer backpressure, and other significant boundaries. When cancellation is observed:

1. Frame processing stops.
2. Reader/writer work is cancelled as applicable.
3. Unpublished temporary output is discarded.
4. The coordinator releases security-scoped access.
5. The active-job slot is cleared.
6. The UI returns to a non-processing state with the source settings available as defined by the view model.

Cancellation is not “pause.” The active application does not retain a resumable partial movie, persistent queue record, or checkpoint.

## Failure visibility

Failure is attributed to the stage and method that actually failed. Examples include:

- Output already exists and replacement was not confirmed.
- Destination directory is inaccessible.
- Backend unavailable or preparation failed.
- Prepared adapter identity does not match the resolved backend.
- Reader or writer could not start.
- Frame PTS is missing or non-increasing.
- Writer append failed.
- Requested audio is missing from completed output.
- Encoded dimensions differ from the exact target.
- First or tail sample cannot be read.
- Final move/replace failed.

A backend failure never triggers another scaler under the same selection. A validation failure never publishes “best effort” output. These rules connect filesystem safety to the catalog's no-fallback contract.

## Guarantees and non-guarantees

### Guaranteed by the active design

- The input path cannot also be the output path.
- Existing destinations require explicit overwrite intent.
- AVFoundation writes to a unique sibling temporary path.
- The movie is validated before publication.
- Publication uses a same-directory move or replacement operation.
- Cancellation/failure attempts to remove unpublished temporary output.
- Published output is not removed by later object cleanup.

### Not guaranteed

- Recovery or resume after cancellation, crash, power loss, or system termination.
- Full semantic verification of every frame or audio sample.
- Preservation of unsupported tracks or metadata.
- A backup copy of a replaced destination.
- Success when filesystem permissions, capacity, coordination, or external changes prevent final replacement.

If a process is forcibly terminated before Swift cleanup executes, an orphaned UUID-named `.partial.mov` may remain. It is not treated as a completed result, and the active app does not advertise automatic crash-recovery scanning.

## Operational guidance

- Choose a writable local destination with enough free space for the complete encoded movie.
- Confirm overwrite only when replacing that exact file is intended.
- Treat `.partial.mov` files as incomplete artifacts, not playable deliverables.
- After a reported failure, use the surfaced stage-specific error before retrying.
- Do not rename a partial file to simulate publication; it may not have completed writer finalization or validation.

## Source map

- [Mirmir/MediaIO/AtomicOutputFile.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/AtomicOutputFile.swift), lines 12–89.
- [Mirmir/MediaIO/OutputMediaValidator.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/OutputMediaValidator.swift), lines 12–126.
- [Mirmir/MediaIO/VideoProcessingSession.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/VideoProcessingSession.swift), lines 6–230.
- [Mirmir/Upscaling/UpscaleCoordinator.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/UpscaleCoordinator.swift), lines 45–158.
- [Mirmir/Support/MirmirError.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Support/MirmirError.swift), lines 3–83.
- [PRODUCT_SUPPORT.md](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/PRODUCT_SUPPORT.md), lines 28–37.

Next: [AVFoundation Media Pipeline](AVFoundation-Media-Pipeline) · [Security and Privacy](Security-and-Privacy) · [Troubleshooting](Troubleshooting)
