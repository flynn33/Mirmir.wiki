# Security and Privacy

Mirmir is designed as a local macOS media-processing application. The active product flow reads a user-selected source, writes to a user-selected local destination, processes frames through an explicitly selected backend, validates the resulting movie, and publishes it atomically.

This page documents the controls present in the active source as of **2026-08-02**, along with boundaries that must not be overstated.

## Security posture summary

| Area | Current behavior |
| --- | --- |
| App Sandbox | Enabled |
| Hardened Runtime | Enabled in Xcode build settings |
| User-selected files | Read/write entitlement; access is scoped to selected URLs |
| Source processing | Local AVFoundation/Core Video/CPU/Metal/Apple-framework processing |
| Output publication | Temporary sibling file, validation, then move/replace |
| Backend fallback | Explicit choices do not silently fall back |
| Direct app networking | No active direct <code>URLSession</code> or Network-framework client found |
| Analytics | No active analytics SDK or event upload |
| Apple model acquisition | User-triggered, system-managed VideoToolbox model download may use networking |
| External links | User clicks can open ASH website/repository links in the system browser |
| Mounted/cloud-backed files | macOS or a filesystem provider may transfer selected file-URL contents even though Mirmir has no media-upload client |
| Telemetry | Local process sampling and OSLog; no upload path |
| General repository policies | No root <code>PRIVACY</code>, <code>SECURITY</code>, <code>NOTICE</code>, or general <code>LICENSE</code> file currently exists |

## Sandbox and entitlements

The application entitlement file enables:

- <code>com.apple.security.app-sandbox</code>;
- <code>com.apple.security.files.user-selected.read-write</code>.

The Xcode application configurations also enable the App Sandbox and Hardened Runtime. The minimum declared system version is macOS 15.4.

The user-selected-files entitlement is deliberately narrower than broad filesystem access. It allows Mirmir to work with files and directories that the user chooses through macOS panels or drag and drop, subject to the security-scoped URL supplied by the system.

These settings are build-time controls. They do not, by themselves, prove that a particular distributed binary was signed, notarized, or packaged correctly; release packaging and notarization remain manual.

## Security-scoped resource lifecycle

<code>SecurityScopedAccess</code> records whether <code>startAccessingSecurityScopedResource()</code> succeeded. Its <code>stop()</code> method is lock-protected and idempotent:

- a successful start is stopped at most once;
- a failed start is never paired with a stop;
- deinitialization calls <code>stop()</code> as a final cleanup guard.

The view model retains access objects while the selected input/output is needed and releases them when work is cleared or replaced. The coordinator also creates scoped access for the concrete processing request and releases it with <code>defer</code>.

The active lightweight workspace states that source URLs are not persisted without security-scoped bookmarks. Users should not interpret a recent filename in the interface as proof that Mirmir can silently reopen a file after relaunch.

Unit tests verify both the successful exactly-once stop path and the failed-start/no-stop path.

## Local media boundaries

The coordinator rejects non-file input or output URLs and rejects a request that would use the same standardized file URL for source and destination. Target dimensions must be positive even numbers because the output is 4:2:0 video.

Media probing and processing use Apple media frameworks on user-selected file URLs. A file URL can identify physically local storage, a network-mounted volume, or a cloud/file-provider-backed item. The product:

- decodes into backend-compatible pixel buffers;
- keeps explicit backend selection and exact availability reasons;
- preserves supported timing, orientation, SDR color attachments, and a compatible audio track;
- does not silently tone-map unsupported HDR;
- does not silently deinterlace an interlaced source;
- does not silently replace an explicitly selected backend.

Fail-closed behavior is part of the security and integrity model. An output produced by an undisclosed fallback would be difficult to audit and could violate the user’s intent.

## Atomic output publication

<code>AtomicOutputFile</code> creates a hidden sibling temporary file named like:

<code>.mirmir-&lt;UUID&gt;.partial.mov</code>

The final path is not published until processing and validation succeed. Before publication, <code>OutputMediaValidator</code> checks:

- the file exists and is nonempty;
- AVFoundation reports it as readable and playable;
- duration is positive;
- a video track exists;
- encoded dimensions match the requested output;
- audio exists when preservation requires it;
- a sample near the beginning and a sample near the end can be read.

Publication then moves the temporary item into place or uses <code>replaceItemAt</code> when overwrite was explicitly enabled. Cancellation, validation failure, writer failure, or object destruction discards an unpublished temporary file. A pre-existing destination is not truncated without overwrite consent.

Atomic publication limits the chance that another application or the user mistakes a partial movie for a completed result. It is not a backup system: an explicitly authorized replacement still replaces the destination.

## Backend integrity

The backend catalog resolves a request to a concrete backend and checks availability before preparation. For explicit selections, the requested backend ID is also the resolved backend ID. After preparation, the coordinator verifies that the adapter reports the same actual identity; a mismatch stops the job.

This prevents an adapter from quietly substituting another implementation. Automatic mode is different by design: it selects the first available backend in a fixed policy order, then reports the actual concrete ID in progress and results.

The deterministic CPU and Metal adapters wrap failures with backend and frame context. The Metal preview does not retry on CPU. Apple-native backends likewise retain their identities.

## Networking: precise scope

The active application source has no direct general-purpose networking client and no analytics upload. Searches of the product source show no active <code>URLSession</code> or Network-framework request path.

There are three important boundaries to a simplistic “never uses the network” statement:

### Apple-managed model download

VideoToolbox quality super resolution can report that a configuration model is required. The application shows that state and offers a **Download Apple Model** action. Only after that explicit action does it call Apple’s model-download API. macOS and Apple’s framework control the acquisition endpoint, transport, cache, and model lifecycle.

Mirmir reports download progress and readiness, but the absence of a Mirmir <code>URLSession</code> does not mean the operating system will avoid network access during model acquisition.

### User-opened links

The About Mirmir and acknowledgment interfaces include links to the ASH website, the ASH reference repository, and local license material. Clicking an HTTPS link hands the URL to the system’s link-opening behavior, normally the default browser. Browser privacy policy, extensions, cookies, DNS, and network traffic are outside the Mirmir process.

Simply displaying About Mirmir does not fetch those web pages.

### Network-mounted and cloud-backed file URLs

The coordinator requires `URL.isFileURL`; it does not prove that the file's bytes live on a physically local disk. A user can select a file URL on a mounted network volume or one managed by iCloud Drive or another file provider. Reading the source, creating the sibling temporary output, or publishing the result can then cause macOS, the mount, or the provider to transfer data over a network.

That transfer is mediated by the filesystem/provider rather than a Mirmir upload client. Availability, latency, disconnection, conflict, quota, and atomic-replacement semantics can differ from a local APFS destination. For sensitive or reliability-critical work, materialize the source locally and choose a local destination.

## Telemetry and logs

Dashboard telemetry calls <code>proc_pid_rusage</code> for Mirmir’s own process. It records CPU-time counters, memory counters, disk-I/O counters, and a monotonic timestamp in memory. The Dashboard does not persist a time series and does not upload samples.

The GPU card reports explicit route state and device name, not GPU utilization. The ASH product adapters use a no-op internal recorder. OSLog categories include application and dashboard telemetry messages. Telemetry sampling failures log an errno and human-readable description once until recovery.

Logs can still be visible to local users or administrators with access to the macOS unified logging system. Avoid treating local logging as secret storage, and do not add source paths or media content to public log messages without a deliberate privacy review.

## Data-handling inventory

| Data | Why Mirmir needs it | Lifetime/handling |
| --- | --- | --- |
| Selected source URL | Read and probe the video | Held for the active selection/job; scoped access is released |
| Selected output URL/directory | Write the result | Held for the active selection/job |
| Decoded frames | Upscaling and encoding | In memory/pixel-buffer pools during processing |
| Temporary movie | Safe staged output | Deleted on failure/cancellation; moved/replaced on success |
| Media metadata | Compatibility, display, preservation | Held in the view model and processing request/result |
| Process counters | Live Dashboard cards | Latest sample/baseline in memory |
| Apple model status | Show availability/download state | Managed through VideoToolbox/system APIs |
| Website URLs | User-requested documentation navigation | Opened externally only after a click |

## What is not claimed

The repository currently does **not** provide:

- an independent security audit;
- a formal threat model covering every legacy or experimental module;
- a vulnerability disclosure policy at root;
- a general privacy policy at root;
- a general repository license or NOTICE file at root;
- automatic signing, notarization, release packaging, or distribution;
- end-to-end encryption implemented by Mirmir;
- secure deletion of source, destination, temporary filesystem blocks, or system caches;
- a guarantee that Apple framework internals perform no network access;
- a guarantee that a selected file URL is physically local or that its filesystem provider performs no network transfer;
- a guarantee that external browsers or linked sites collect no data.

The absence of root policy files is a documentation and governance gap, not permission to assume unrestricted use or a particular disclosure process.

## Operational recommendations

- Use only media you are authorized to process.
- Review the selected output path before authorizing overwrite.
- Keep macOS current, especially when relying on VideoToolbox or Metal.
- Treat the deterministic Metal route as a development preview.
- Inspect availability reasons instead of forcing unsupported media.
- For sensitive media, review local backup, indexing, log, and browser policies in addition to Mirmir itself.
- Before distribution, verify signing identity, entitlements, Hardened Runtime, notarization, bundled license notices, and the final archive—not only Debug build settings.

## Source map

- [Mirmir/Mirmir.entitlements](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Mirmir.entitlements)
- [Mirmir/Info.plist](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Info.plist)
- [Mirmir/Platform/SecurityScopedAccess.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Platform/SecurityScopedAccess.swift)
- [Mirmir/Upscaling/UpscaleCoordinator.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/UpscaleCoordinator.swift)
- [Mirmir/Upscaling/UpscaleBackendCatalog.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/UpscaleBackendCatalog.swift)
- [Mirmir/MediaIO/AtomicOutputFile.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/AtomicOutputFile.swift)
- [Mirmir/MediaIO/OutputMediaValidator.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/OutputMediaValidator.swift)
- [Mirmir/MediaIO/VideoProcessingSession.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/VideoProcessingSession.swift)
- [Mirmir/Upscaling/Backends/VTHighQualitySuperResolutionScaler.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/Backends/VTHighQualitySuperResolutionScaler.swift)
- [MirmirTests/SecurityScopedAccessTests.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/MirmirTests/SecurityScopedAccessTests.swift)

For licensing boundaries, see [Legal, Licensing, and Notices](Legal-Licensing-and-Notices). For resource-measurement scope, see [Dashboard Telemetry](Dashboard-Telemetry).
