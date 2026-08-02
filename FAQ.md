# Frequently Asked Questions

This page answers common product, media, method, privacy, and source-build questions. For a guided first job, start with [Getting Started](Getting-Started). For exact constraints, use [Media Format Support](Media-Format-Support).

## Product and platform

### What is Mirmir?

Mirmir is a native macOS video upscaler for explicit local processing. It provides two Mirmir deterministic ASH preview routes and a catalog of individually selectable Apple-native processing methods. It exposes source/target-specific availability and does not hide method identity.

### What macOS version is required?

The application minimum is **macOS 15.4**. Some methods are newer than the app minimum: the active VideoToolbox Super Resolution and Smooth Motion adapters require **macOS 26 or later** and must also pass runtime capability checks.

### What Xcode version is required to build the source?

Use **Xcode 26 or later**. The project references SDK declarations for current VideoToolbox APIs behind runtime availability checks. The fact that Mirmir deploys to macOS 15.4 does not make an older SDK sufficient to compile the current source.

### Is Mirmir a batch processor?

No. The active product runs one bounded job at a time. Queue presents that live job; it is not a multi-item batch scheduler.

### Does Library store my media history?

No. Library shows the one active source in memory. It does not persist a media database, thumbnails, completed-job history, or source URL across launches.

### Does Queue resume after relaunch?

No. Queue and the current job state are session-only. Retained queue/history implementations elsewhere in the repository are outside the active target; see [Active Source Boundary](Active-Source-Boundary).

## Sources and formats

### Which input extensions are supported?

Mirmir uses the macOS movie content type and AVFoundation rather than a fixed extension whitelist. A user-selected file URL must be readable, playable, unprotected, and decodable with exactly one enabled video track. A familiar extension does not guarantee that its embedded codec/profile is supported.

### Does Mirmir support HDR or P010?

No. The active processing contract is progressive SDR 8-bit NV12. There is no end-to-end P010/10-bit HDR path and no silent HDR-to-SDR tone mapping. HDR inputs are marked unavailable.

### What do `420v` and `420f` mean?

They are Core Video FourCC identifiers for 8-bit bi-planar 4:2:0 NV12. `420v` is video-range and `420f` is full-range. The source must identify range explicitly, and some methods narrow support—for example, the audited MetalFX bridge accepts video-range only.

### Are interlaced videos supported?

No. The current product does not admit a deinterlace stage. Use a properly deinterlaced progressive source.

### Are non-square pixels or clean apertures supported?

Current adapters require square pixels and do not perform explicit clean-aperture rescaling. Such metadata produces an unavailability reason rather than an inferred conversion.

### Can Mirmir process multiple video tracks?

The file may contain multiple video tracks, but exactly one must be enabled. Zero or multiple enabled video tracks cause probing to fail.

### Which output formats are available?

Mirmir writes QuickTime `.mov` output using HEVC, H.264, or Apple ProRes 422.

### Does Mirmir preserve portrait orientation?

Yes, under the supported contract. It scales the encoded raster and retains the source preferred transform, so portrait display orientation remains correct.

### Does Mirmir preserve variable frame timing?

Spatial methods retain source presentation timestamps. Smooth Motion explicitly adds midpoint frames while preserving normal playback duration and audio timing.

## Audio

### Is audio preserved?

When **Preserve audio** is enabled, Mirmir supports one audio track. It passes compressed audio through when compatible; otherwise it attempts PCM decode and AAC encode. A silent source remains silent.

### What happens with multiple audio tracks?

Preservation is rejected because the active media path supports one audio track. Disable Preserve Audio for video-only output or normalize the source to one desired track first.

### Are subtitles, captions, chapters, or timecode copied?

No. Alternate audio, subtitles, captions, chapters, timecode, and auxiliary tracks are outside the active copy contract.

## Targets and methods

### Why must target dimensions be even?

Current output paths use 4:2:0 chroma, whose luma raster must map to half-resolution chroma planes. Mirmir therefore requires positive even encoded width and height.

### What do the 1.5×, 2×, 3×, and 4× buttons guarantee?

They calculate convenient target dimensions from the source. They do not guarantee method compatibility. Mirmir recomputes availability after every target change.

### What is Automatic?

Automatic is a fixed selection policy, not an image-processing algorithm. It chooses the first Available Apple-native spatial method in this order: VideoToolbox Quality, VideoToolbox Low Latency, MetalFX, MPS Lanczos, Core Image Lanczos, vImage High Quality, then VideoToolbox Pixel Transfer.

### Does Automatic include Mirmir deterministic methods?

No. Both deterministic ASH preview routes require explicit selection. Smooth Motion is also excluded because it changes cadence as well as spatial resolution.

### Will an explicit method silently fall back?

No. Explicit methods preserve their identity through availability, preparation, processing, progress, and failure. If the selected method fails, Mirmir reports that failure; it does not run another scaler under the same selection.

### Can Automatic change methods after a job starts?

No. Automatic resolves one concrete method before preparation. A later failure remains a failure under that method; there is no retry cascade.

### Why is a method visible but unavailable?

Methods remains a complete catalog so the reason is discoverable. Availability can depend on source/target geometry, scale, OS, GPU, pixel range, dynamic range, color metadata, clean aperture, pixel aspect ratio, adapter compilation, Apple API support, or model state.

Every method row remains selectable for inspection and explicit intent, including before a source is loaded and while its status is unavailable. **Selectable** does not mean **runnable**: Start Upscale still requires an availability snapshot for the exact loaded source and target, and the method must report Available.

### Why can Apple Super Resolution look unavailable at the default target?

VideoToolbox reports supported scale factors separately for Quality and Low Latency. Mirmir normally initializes a loaded source to **2×**, but that target may not belong to the selected API's reported set.

On the verified macOS 26.6 host, for example, the Quality API reported only **4×**. A 320 × 180 source therefore made Quality unavailable at the default 640 × 360 target; selecting Quality displayed a warning and offered to change the target to 1280 × 720. After that adjustment, Apple could still report that its system-managed model needed to be downloaded. For the same validated 320 × 180 SDR/NV12 case, Low Latency reported **2× and 4×**, so it was Available at the default 2× target.

Those factors are a dated runtime example, not a universal list. Mirmir probes the current Mac, OS, source, and exact target each time.

### Why does VideoToolbox Quality ask to change my target?

Apple reports a set of supported integral scale factors. If the current target is outside that set, Mirmir can propose an exact compatible target and asks before changing it.

### What is the Apple model download?

For a compatible VideoToolbox Quality configuration, Apple's API can report that a system-managed model is required. Mirmir exposes **Download Apple Model** only as an explicit user action. A download-required method is not runnable and is not selected by Automatic.

### Are the deterministic CPU and Metal routes the same output?

They are separate implementations with separate identities. The Metal preview has repeatability evidence for a bounded test matrix but is not advertised as bit-identical to the CPU reference or as a release-locked artifact.

### Does the ASH engine govern Apple-native methods?

No. VideoToolbox, MetalFX, MPS, Core Image, vImage, and pixel-transfer adapters are peer processing choices. They share orchestration and media I/O contracts with ASH but do not become ASH stages.

## Output and safety

### How is the output filename chosen?

Mirmir combines a sanitized source stem, target dimensions, and method token, then uses `.mov`. If that proposed name exists, it appends a numeric suffix.

### Can Mirmir overwrite an existing file?

Only with explicit replacement intent. Otherwise an existing destination is rejected. Input and output must also remain distinct.

### What happens if I cancel?

The job cooperatively stops, the writer and reader are cancelled, prepared backend resources are finished, and unpublished temporary output is discarded. The selected source returns to Ready.

### How does Mirmir know the output is valid?

After the writer finishes, Mirmir reopens the temporary movie. It checks nonzero file size, readability/playability, positive duration, expected dimensions, requested audio presence, and readable first and tail samples. Only then is the result published.

### Why can finalizing or validating take time after 100% video progress?

Frame processing is only part of the job. The writer must finish, audio may need completion, and the temporary output must pass reopen validation before publication.

## Interface and privacy

### What does the GPU Route card measure?

It reports whether an explicit Metal-backed route is preparing, active, selected, or idle, along with the Metal device and method. It is not a GPU-utilization percentage.

### Why can Mirmir CPU exceed 100%?

Dashboard uses Activity Monitor's process scale. Multithreaded work can consume more than one logical core and therefore exceed 100%.

### Are files uploaded?

The active app performs frame processing in the Mirmir process and contains no direct analytics or general networking client. Network activity can still occur through an explicit Apple-managed model download, links clicked in About Mirmir, or macOS/filesystem-provider access when a selected file URL is network-mounted or cloud-backed. Mirmir itself does not implement a media-upload service.

### Are source and destination permissions remembered?

Not in the active workspace. Mirmir holds security-scoped access during the current selection/job but does not persist source or destination bookmarks across launches.

### Which visual themes are available?

System follows the current macOS color scheme. Midnight Nordic forces the dark palette and Arctic Indigo forces the light palette. Appearance is the active persisted preference.

## Development and support

### How do I stream logs from a source build?

Use `./script/build_and_run.sh --logs` for process logs or `--telemetry` for the `com.mirmir.app` subsystem. See [Troubleshooting](Troubleshooting).

### Where should I look before documenting a feature from source?

Check whether the file belongs to the active Xcode target. The repository retains excluded implementations that do not execute. [Active Source Boundary](Active-Source-Boundary) explains the current compiled graph.

### Where are the precise method contracts?

Use [Backend Catalog and Selection](Backend-Catalog-and-Selection), [Apple-Native Backends](Apple-Native-Backends), [Deterministic ASH CPU Reference](Deterministic-ASH-CPU-Reference), and [Deterministic ASH Metal Preview](Deterministic-ASH-Metal-Preview).

---

**Next:** if a job is blocked, open [Troubleshooting](Troubleshooting); if you are preparing media, open [Media Format Support](Media-Format-Support).
