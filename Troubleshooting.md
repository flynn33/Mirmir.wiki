# Troubleshooting

Mirmir is designed to explain why a source, target, or method cannot proceed. Start with the message below **Start Upscale**, then open **Methods** for the full availability reason and **Diagnostics** for the current source, target, selection, and status.

> [!TIP]
> Do not treat an unavailable method as a request to keep retrying it. Availability is calculated from the exact source, target, macOS version, hardware, SDK adapter, and model state. Change the incompatible fact or select another method deliberately.

## Fast symptom guide

| Symptom | Most likely cause | First action |
| --- | --- | --- |
| Source stays empty | Selection was cancelled, the URL is not a file URL, or file access was not retained. | Use **Choose Source** again and select an available file. |
| “Mirmir cannot read this asset” | Permission or file damage. | Copy the file to a local writable folder and reselect it. |
| “AVFoundation cannot play/decode this asset” | Unsupported embedded codec/profile. | Transcode to a current AVFoundation-readable 8-bit SDR movie. |
| Start Upscale is disabled | Missing source/destination, invalid dimensions, availability still checking, model not ready, or method unavailable. | Read the validation sentence under the button. |
| Every method is unavailable | HDR/unknown range, odd dimensions, interlacing, non-square pixels, clean aperture, unsupported target, or platform limits. | Open **Methods** and compare each reason with [Media Format Support](Media-Format-Support). |
| VideoToolbox method requires a model | Apple reports a compatible Quality configuration whose system model is not ready. | Click **Download Apple Model** and wait for Available. |
| Output already exists | Replacement was not authorized. | Choose another folder/name or enable **Replace existing file** intentionally. |
| Job fails during finalization | Writer, destination, disk-space, or validation failure. | Preserve the exact message, check free space and destination permissions, then retry a short source. |
| Cancelled job produced no file | Expected safety behavior. | Start again when ready; unpublished temporary output was removed. |
| Queue is empty after relaunch | Expected current product behavior. | Rechoose the source; Queue is session-only. |

## Source cannot be loaded

### Local-file requirement

The active workflow accepts a file URL. Cloud placeholders, URLs dragged from a browser, or files whose provider has not materialized their contents may not provide usable scoped access. Download/materialize the movie or copy it to local storage, then choose it through Mirmir. Network-mounted and cloud-backed file URLs can work when their providers remain available, but they may add transfer latency or fail if connectivity changes.

### Protected, missing, or ambiguous video tracks

Probe errors are intentionally specific:

- **Protected video cannot be processed** — choose an unprotected local copy.
- **The selected asset contains no video track** — the container has no video media.
- **The asset has video tracks, but none are enabled** — enable one video track before processing.
- **The asset has _n_ enabled video tracks** — current Mirmir requires exactly one enabled video track.
- **AVFoundation cannot decode the enabled video track** — convert the source to a codec/profile AVFoundation can decode on this Mac.

### Invalid or changing format facts

Mirmir rejects invalid display geometry and a video track whose format descriptions change codec, geometry, or color metadata over time. A normalization transcode to a stable progressive 8-bit SDR file is the practical recovery.

## Source loads, but methods are unavailable

Open **Methods** after the availability check finishes. Every row retains its reason.

### HDR, P010, or unknown dynamic range

Current methods do not preserve P010 or 10-bit HDR end to end. PQ, HLG, mastering-display metadata, or content-light metadata marks a source as HDR. Mirmir will not silently tone-map it.

If an SDR source reports Unknown dynamic range or range metadata, re-encode it with explicit SDR color metadata and video/full range. Do not merely rename the extension.

### Odd or invalid dimensions

Current 4:2:0 output requires positive even width and height. The aspect-locked editor normally rounds a calculated dimension to the next even value, but manual unlocked edits can create an invalid target. Correct both fields.

### Scale-factor mismatch

Method availability follows exact geometry:

- Deterministic ASH preview routes accept exact 2× and 3:2 geometries only.
- VideoToolbox Quality requires an integral uniform scale from the set reported by the current Mac and is limited to a 1920 × 1080 source initializer.
- VideoToolbox Low Latency uses scale factors reported for the current source dimensions.
- Smooth Motion requires its exact 2× spatial contract.

When Mirmir offers to adjust a VideoToolbox target, read the old and new dimensions and confirm only if the change is intended.

#### Verified macOS 26.6 example

On the verification Mac, both VideoToolbox Super Resolution APIs reported runtime support for a compatible 320 × 180 SDR/NV12 source, but they did not report the same scale factors:

| Method | Reported factors | Result at Mirmir's default 2× target |
| --- | --- | --- |
| Quality | 4× only | Unavailable at 640 × 360; selecting the row warns before proposing 1280 × 720. Apple may then report that its model must be downloaded. |
| Low Latency | 2× and 4× | Available at 640 × 360 for that validated source configuration. |

Before a source is loaded, Mirmir has no source-specific availability snapshot. The method rows remain selectable so you can inspect or express intent, but processing cannot begin. Selecting Quality before loading a source may warn that the initial target will use Apple's reported scale instead of Mirmir's normal 2× default.

Treat these factor values as an observed example, not a hard-coded promise. VideoToolbox support is queried again for the current OS, Mac, source dimensions, format, and target.

### macOS version

Mirmir itself runs on macOS 15.4+, but the current VideoToolbox Super Resolution and Smooth Motion API adapters require macOS 26+. On older supported systems, use an available MPS, Core Image, vImage, pixel-transfer, or deterministic route as appropriate for the source.

### Metal capability

If a Metal method reports no device or unsupported framework capability, confirm that the Mac exposes a Metal device and that the particular MetalFX/MPS feature is supported. The Dashboard's **GPU Route** card does not establish MetalFX capability; it only reports the state of an explicit Metal processing route.

## Apple model download does not finish

Only the compatible VideoToolbox Quality route exposes the explicit model-download action. Mirmir requests the Apple-managed model and reports progress when the API supplies it.

Try these checks:

1. Confirm the selected method is **VideoToolbox Super Resolution — Quality**.
2. Confirm the source/target combination remains compatible.
3. Keep the Mac online and allow system services to complete the user-requested download.
4. If the message changes to an error, preserve that text; it comes from the runtime API.
5. Reopen Methods after the download. Processing cannot start until the status is **Available**.

Mirmir does not treat `modelDownloadRequired` as Available and Automatic does not choose it while the model is missing.

## Start Upscale remains disabled

The validation text below the button is authoritative. Common messages map to these actions:

| Message | Action |
| --- | --- |
| Choose a source video. | Select or drop one local movie. |
| Enter positive output dimensions. | Set width and height above zero. |
| 4:2:0 output requires even encoded dimensions. | Make both target dimensions even. |
| Choose an output destination folder. | Select a writable destination. |
| Checking backend availability… | Wait for the current source/target snapshot. |
| Backend availability has not been established. | Recheck source and target; changing a target triggers a fresh snapshot. |
| Model download required. | Use the explicit model action and wait for Available. |
| Unavailable: _reason_. | Resolve that reason or deliberately choose another Available method. |

After completion, Start stays disabled until **Process Another** clears the completed state.

## Output and destination failures

### Access denied

Mirmir is sandboxed and uses user-selected read/write access. If input or output access is denied, reselect the source or choose another destination folder. The current app does not persist source URLs or security-scoped bookmarks across relaunches.

### Existing destination

Mirmir proposes an unused name when choosing a folder. If an exact destination still exists at job time, the job refuses to replace it unless **Replace existing file** is on. This avoids an implicit overwrite.

### Disk space and volume behavior

Processing creates a sibling temporary file in the destination directory. Ensure the destination has room for both active temporary data and the final result. Network or external volumes can introduce permission, disconnect, or rename behavior that local volumes do not. Reproduce a failure on a local APFS folder when diagnosing storage issues.

### Validation failure

Writer completion is followed by a reopen check. Mirmir requires a non-empty, readable, playable movie with positive duration, expected encoded size, requested audio presence, and readable beginning and tail samples. A validation failure means the temporary output is not published.

## Audio problems

Current preservation supports one audio track.

- If a source has no audio, Preserve Audio is disabled and the result remains silent.
- If passthrough is compatible, compressed audio is retained.
- Otherwise Mirmir attempts PCM decode and AAC encode.
- Multiple audio tracks with preservation enabled are rejected.

If audio is not needed, turn Preserve Audio off and retry. If it is needed, normalize the source to one conventional audio track before processing.

## Progress appears slow or incomplete

Progress quality depends on the method. Frame count and phase remain available even when a reliable fraction is not. Finalizing and validating can continue after video reaches 100%.

The Dashboard CPU metric uses Activity Monitor's per-process scale and may exceed 100%. Disk I/O is process throughput. GPU Route is a truthful route-state indicator—not GPU utilization. Use Activity Monitor or developer tools for system-level performance analysis.

For a first diagnostic, test a short progressive 8-bit SDR clip with a modest even target. Then vary only one factor at a time: source, target, method, codec, audio, or destination.

## Before / After preview issues

The viewer requests a representative frame around the middle of the source and output. If frame extraction fails, it can show a film placeholder even though the job state remains valid. The comparison viewer is not the output validator.

The right half shows **After preview pending** before completion and **Building after view** during processing. After a successful job, wait briefly for output frame extraction, then drag the divider. Use **Open Output** for authoritative playback.

## Library or Queue did not retain work

This is expected. The active Library and Queue are in-memory representations of one source and one bounded live job. They do not persist media history, queued items, or completed records across launches. Retained persistence implementations elsewhere in the repository are outside the active target. See [Active Source Boundary](Active-Source-Boundary).

## Collecting useful diagnostics

Record:

- Mirmir version and build from About Mirmir;
- macOS version and Mac model;
- source container/codec, encoded dimensions, frame rate, range, bit depth, and SDR/HDR state;
- exact target dimensions and output codec;
- selected method and full availability/error text;
- whether audio preservation and replacement were enabled; and
- destination volume type and available space.

When building from source, stream logs with:

```bash
./script/build_and_run.sh --logs
```

or stream the Mirmir subsystem:

```bash
./script/build_and_run.sh --telemetry
```

The active subsystem is `com.mirmir.app`; Dashboard telemetry uses the `DashboardTelemetry` category. Logs are local OSLog output. The active app does not upload analytics or diagnostic records.

## When reporting a bug

Prefer a minimal reproducible source that you have permission to share. State whether the problem occurs during probe, availability, preparation, video processing, audio processing, finalization, validation, or publication. Do not include private media unless necessary and authorized.

For source-build failures, also include Xcode version, SDK version, scheme, configuration, and the first meaningful compiler or linker error. The source build requires Xcode 26 even when the target Mac runs the app on an earlier supported OS.

---

**Next:** compare the failure with [Media Format Support](Media-Format-Support), then consult [Backend Catalog and Selection](Backend-Catalog-and-Selection) for method-specific reasons.
