# AVFoundation Media Pipeline

Mirmir's media pipeline turns a validated `UpscaleRequest` and one prepared backend into a QuickTime movie. AVFoundation owns demuxing, sample timing, audio handling, encoding, and container writing; the selected backend owns video-frame processing. These responsibilities meet at explicit pixel-buffer and presentation-timestamp contracts.

For publication semantics, see [Atomic Output and Failure Safety](Atomic-Output-and-Failure-Safety). For format eligibility, see [Media Format Support](Media-Format-Support).

## End-to-end flow

```mermaid
flowchart TD
  RQ["Validated UpscaleRequest"] --> TMP["Create sibling .partial.mov"]
  TMP --> AR["AVAssetReader<br/>backend source attributes"]
  TMP --> AW["AVAssetWriter .mov<br/>codec + preferred transform"]
  AR --> LOOP["Read video samples<br/>strictly increasing PTS"]
  LOOP --> B{"Temporal backend?"}
  B -->|No| SP["One output at source PTS"]
  B -->|Yes| TP["First-frame boundary;<br/>then midpoint + current outputs"]
  SP --> APP["Append through<br/>pixel-buffer adaptor"]
  TP --> APP
  AR --> AUD{"Preserve audio?"}
  AUD -->|Compatible| PASS["Compressed passthrough"]
  AUD -->|Fallback| AAC["Decode PCM → encode AAC"]
  AUD -->|Silent or disabled| NONE["No audio output"]
  APP --> FIN["Finish backend, inputs,<br/>reader and writer"]
  PASS --> FIN
  AAC --> FIN
  NONE --> FIN
  FIN --> VAL["Validate duration, dimensions,<br/>audio, first and tail samples"]
  VAL --> PUB["Atomic move or replace<br/>final destination"]
```

No output reaches its final filename before the validation stage succeeds.

## Inputs to a processing session

The coordinator supplies:

- A validated `UpscaleRequest`.
- Fresh `VideoInfo` from a job-time probe.
- A prepared backend whose disclosed ID matches the resolved backend ID.
- A cooperative cancellation object.
- A progress callback.

The request contains local input/output URLs, the requested backend, exact target size, output codec, audio-preservation preference, and explicit overwrite intent. The prepared backend supplies the pixel-buffer attributes it requires from `AVAssetReader` and processes frames under the exact method selected earlier.

The media session does not select a scaler. It never catches a backend failure and routes the frame through another implementation.

## Temporary destination and asset setup

`AtomicOutputFile` first validates that the destination is a file URL in an existing directory. If the final path exists without explicit overwrite permission, setup stops before writing.

The temporary file is created conceptually at a hidden sibling path of the form:

```text
.mirmir-<UUID>.partial.mov
```

Using the destination directory keeps the final move/replace on the same filesystem and avoids exposing a partially written movie at the requested filename.

The session then creates:

- An `AVURLAsset` for the selected input.
- An `AVAssetReader`.
- An `AVAssetReaderTrackOutput` for the one supported enabled video track, using the prepared backend's source pixel-buffer attributes.
- An `AVAssetWriter` targeting the temporary URL with QuickTime Movie (`.mov`) container semantics.
- An `AVAssetWriterInput` configured for HEVC, H.264, or Apple ProRes 422.
- An `AVAssetWriterInputPixelBufferAdaptor` for target-sized video buffers.
- An optional audio reader output and writer input.

The writer video input retains the source video's preferred transform. Scaling changes the encoded raster; it does not flatten portrait orientation into a rotated raster.

Reader and writer begin at time zero, and the writer session starts at `.zero`. This keeps video, preserved audio, and generated temporal frames in the same presentation timeline.

## Pixel-buffer pool

The writer adaptor provides the destination pixel-buffer pool after the writer has been configured and started. Every processed output is obtained from or written into target-sized buffers compatible with the prepared backend's contract.

Failure to obtain a pool or allocate an output buffer is a processing failure. Mirmir does not switch to a different pixel format or backend without disclosure.

Common current output contracts use 8-bit NV12 and positive even dimensions. Backend-specific code may impose a narrower range, color, route, or texture constraint. See [Backend Catalog and Selection](Backend-Catalog-and-Selection).

## Sequential video loop

The video loop reads compressed/decompressed samples in asset order and enforces timing before processing:

1. Check cancellation.
2. Copy the next video sample.
3. Require an image buffer.
4. Require a numeric presentation timestamp.
5. Require the timestamp to be strictly greater than the preceding source PTS.
6. Ask the selected prepared backend to process the image.
7. Require every generated output PTS to be numeric and strictly increasing relative to earlier output.
8. Wait for the writer input to become ready, checking cancellation and writer status.
9. Append through the writer pixel-buffer adaptor.
10. Update frame/time progress.

These checks protect both variable-frame-rate material and temporal output. Source PTS is not reconstructed from an assumed nominal frame rate.

### Spatial backends

A spatial prepared backend produces one destination pixel buffer for one source buffer. The media session associates that output with the source sample's PTS. This preserves source timing, including variable-rate timing, while changing raster dimensions.

### Temporal backend

The VideoToolbox Smooth Motion prepared backend implements a separate temporal protocol. It can emit multiple `TimedPixelBuffer` values for a source frame:

- The first source frame establishes the disclosed boundary output.
- Subsequent source frames can generate a midpoint frame and the current-position frame.
- The midpoint timestamp is derived between adjacent source PTS values.
- Output PTS must remain strictly increasing.
- The increased cadence does not extend ordinary playback duration.

All Smooth Motion outputs are returned by `processTemporal` while the video loop is active. After input is exhausted, `finish()` releases retained temporal/session resources; its current `Void` contract has no output channel and cannot append a tail frame. Smooth Motion is the only current cadence-changing path and is explicit-only.

## Writer readiness and backpressure

`AVAssetWriterInput.isReadyForMoreMediaData` is a backpressure signal, not an error. Mirmir waits asynchronously, repeatedly checking:

- Cooperative cancellation.
- Swift task cancellation.
- Writer failure or cancellation status.
- Writer error details.

This prevents a busy append loop and makes cancellation responsive while the encoder is saturated. An append returning `false` is treated as a writer failure with the available AVFoundation error, not retried through another codec or backend.

## Audio handling

Audio is optional and independent from video scaling. If the user requests preservation and the source has a supported audio track, Mirmir tries two paths:

1. **Compressed passthrough.** When the reader/writer configuration can carry the source audio directly, Mirmir preserves it without decoding and re-encoding.
2. **PCM-to-AAC fallback.** If passthrough cannot be configured, Mirmir decodes audio to linear PCM and encodes AAC, subject to the active channel-count and sample-rate validation.

The active AAC fallback accepts one through eight channels and sample rates from 8 kHz through 192 kHz. Silent input remains silent. If audio preservation is disabled, no audio writer input is created.

Audio copying runs concurrently with the sequential video loop after reader/writer startup. Both paths must finish before the writer is finalized. A requested preserved audio track is later verified in the completed output.

Only one compatible audio track is preserved. Alternate audio tracks, subtitles, captions, chapters, timecode, and auxiliary tracks are not copied by the active pipeline.

## Color and writer settings

The writer is configured for the requested codec and exact target raster. Its explicit `AVVideoColorPropertiesKey` dictionary carries forward the source values it has for:

- Color primaries.
- Transfer function.
- YCbCr matrix.

Separately, the common pixel-buffer support layer copies destination-buffer attachments for primaries, transfer function, YCbCr matrix, top/bottom chroma location, gamma, ICC profile, Core Graphics color space, and pixel aspect ratio when present. Those attachments can propagate through AVFoundation, but only primaries, transfer, and matrix are explicitly placed in the writer settings. This is metadata preservation within supported 8-bit SDR paths, not an HDR or arbitrary-color conversion promise. No active path preserves P010/10-bit HDR end to end, and the app does not silently tone-map HDR to SDR.

## Finishing sequence

After the last video sample:

1. Finish the prepared backend.
2. Mark the video writer input finished.
3. Await the audio task, if any; that task marks its own writer input finished before returning.
4. End the writer session at the source duration.
5. Confirm the reader did not fail.
6. Finish the `AVAssetWriter` asynchronously.
7. Require the writer's terminal status to be completed.
8. Validate the temporary movie.
9. Publish it atomically.
10. Return `UpscaleResult` only after publication.

The validator requires:

- A non-empty file.
- A readable and playable AV asset.
- Positive numeric duration.
- At least one video track.
- Exact requested encoded width and height.
- An audio track when preservation required one.
- A readable first video sample.
- A readable video sample in the final one-second tail range.

This boundary catches empty, truncated, dimensionally incorrect, missing-audio, or structurally unreadable output before it replaces the requested destination.

## Cancellation and failure

All material failure paths cancel active reading/writing as appropriate and leave the `AtomicOutputFile` unpublished. A `defer` path discards the temporary file. The original input is opened for reading and can never be selected as its own output path because the coordinator rejects identical standardized URLs.

Examples that stop the job include:

- Reader cannot start or reports failure.
- Source sample has no image buffer or invalid/non-increasing PTS.
- Prepared backend rejects or fails a frame.
- Temporal backend emits invalid/non-increasing output PTS.
- Writer pool/allocation/append fails.
- Audio passthrough and supported AAC fallback cannot satisfy a requested track.
- Writer cannot finish successfully.
- Output validation fails.
- Atomic publication fails.

None invokes a different video backend, codec, or destination policy.

## Source map

- [Mirmir/MediaIO/VideoProcessingSession.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/VideoProcessingSession.swift), setup at lines 6–138.
- [Mirmir/MediaIO/VideoProcessingSession.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/VideoProcessingSession.swift), finish and cleanup at lines 140–230.
- [Mirmir/MediaIO/VideoProcessingSession.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/VideoProcessingSession.swift), audio at lines 241–337.
- [Mirmir/MediaIO/VideoProcessingSession.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/VideoProcessingSession.swift), video loop at lines 339–459.
- [Mirmir/MediaIO/VideoProcessingSession.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/VideoProcessingSession.swift), writer readiness and color settings at lines 513–566.
- [Mirmir/MediaIO/VideoProbe.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/VideoProbe.swift), lines 9–288.
- [Mirmir/MediaIO/AtomicOutputFile.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/AtomicOutputFile.swift), lines 12–89.
- [Mirmir/MediaIO/OutputMediaValidator.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/OutputMediaValidator.swift), lines 12–126.
- [Mirmir/Upscaling/UpscaleCoordinator.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/UpscaleCoordinator.swift), lines 45–158.
- [PRODUCT_SUPPORT.md](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/PRODUCT_SUPPORT.md), lines 28–37.

Next: [Atomic Output and Failure Safety](Atomic-Output-and-Failure-Safety) · [Media Format Support](Media-Format-Support) · [Troubleshooting](Troubleshooting)
