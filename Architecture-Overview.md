# Architecture Overview

Mirmir is a sandboxed SwiftUI macOS application that probes one local video, resolves one explicitly disclosed processing backend, processes frames through AVFoundation, validates the resulting movie, and publishes it atomically. The current architecture is deliberately compact: the active Xcode target, rather than the much larger retained source tree, defines the product.

For the exact compilation boundary, see [Active Source Boundary](Active-Source-Boundary). For method-specific behavior, see [Backend Catalog and Selection](Backend-Catalog-and-Selection), [Apple-Native Backends](Apple-Native-Backends), and the deterministic ASH pages.

## Runtime at a glance

```mermaid
flowchart TD
  UI["SwiftUI workspace"] --> VM["MirmirViewModel<br/>@MainActor"]
  VM --> CO["UpscaleCoordinator<br/>actor"]
  VM --> CAT["UpscaleBackendCatalog<br/>actor"]
  CO --> PROBE["VideoProbe"]
  CO --> CAT
  CO --> SESSION["VideoProcessingSession"]
  CAT --> PREP["PreparedFrameUpscaler<br/>one per job"]
  SESSION --> PREP
  SESSION --> AV["AVAssetReader / AVAssetWriter"]
  CO --> SCOPE["SecurityScopedAccess"]
  CAT --> ENV["RuntimeEnvironment<br/>capability probes"]
  PREP --> APPLE["Apple-framework adapters"]
  PREP --> ASH["ASH CPU or Metal adapter"]
```

The arrows show ownership and calls, not inheritance. Apple-native methods and Mirmir's ASH methods are peer backend choices behind the same preparation and frame-processing contracts. Apple backends are **not** stages inside ASH, and ASH does not govern their algorithms.

## Application entry and presentation

`MirmirApp` is the `@main`, `@MainActor` application entry. It creates a `WindowGroup` containing `RootView` and registers the standard **Open** command. `RootView` directly presents `MirmirWorkspaceRootView`; there is no active bootstrap framework, dependency graph builder, module host, or alternative production root.

The workspace presents eight destinations:

- Dashboard
- Library
- Upscale
- Queue
- Methods
- Settings
- About Mirmir
- Diagnostics

These destinations are views over one in-memory workspace. Library is not a media-history database, and Queue is not a persistent multi-job scheduler. The application permits one bounded live processing job at a time.

`MirmirViewModel` is the presentation-state owner. Because it is `@MainActor` and `@Observable`, UI mutations remain on the main actor while expensive probing, availability checks, and processing are delegated to asynchronous services and actors. It owns:

- The selected source and its probed `VideoInfo`.
- The requested target dimensions and output settings.
- The selected backend and its current availability snapshot.
- Quality-model download state when Apple reports a model is required.
- Progress, completion, failure, and cancellation state.
- In-memory security-scoped access associated with user-selected URLs.

The view model's `canStart` calculation is the final presentation-layer gate. It requires a ready source, a valid even target, a concrete writable output choice, an available method, and no active job or model download. The coordinator repeats security- and correctness-critical validation rather than trusting UI state alone.

## Application state machine

The domain state has six cases: `empty`, `probing`, `ready`, `processing`, `completed`, and `failed`.

```mermaid
stateDiagram-v2
  [*] --> Empty
  Empty --> Probing: Choose source
  Probing --> Ready: Probe succeeds
  Probing --> Failed: Probe fails
  Ready --> Processing: Valid request and available backend
  Ready --> Probing: Choose another source
  Processing --> Completed: Validate and publish succeeds
  Processing --> Ready: Cancel
  Processing --> Failed: Processing or finalization fails
  Failed --> Ready: Return to settings
  Failed --> Probing: Choose another source
  Completed --> Empty: Process another
```

This state is user-visible workflow state, not a persisted job record. Appearance is the only active `@AppStorage` preference. Selected source/destination URLs, queue contents, completed jobs, and diagnostics samples are not stored as an application library.

## Domain contracts

The small domain layer keeps UI, coordination, and adapters aligned:

| Type | Responsibility |
| --- | --- |
| `AppState` | User-visible lifecycle state. |
| `VideoInfo` | Probed media facts used for validation and availability. |
| `UpscaleRequest` | Immutable job request: input, output, requested method, target size, codec, audio preservation, and overwrite intent. |
| `UpscaleResult` | Completed-job facts returned only after validation and publication. |
| `UpscaleProgress` | Phase, fraction, timing, frame count, and actual backend identity. |
| `BackendDescriptor` | Stable method identity, title, summary, group, operation class, and Automatic eligibility. |
| `BackendAvailability` | `available`, `modelDownloadRequired`, or `unavailable` with an actionable reason. |
| `MirmirError` | Typed, user-facing failures for request, source, backend, processing, writer, access, and publication faults. |

Target dimensions are encoded-raster dimensions. Current 4:2:0 output contracts require positive even width and height. Display orientation is handled by retaining the source track's preferred transform rather than rotating the encoded raster during scaling.

## Coordination and concurrency

`UpscaleCoordinator` is an actor and owns the single active `ProcessingCancellation`. Its processing sequence is intentionally strict:

1. Reject a second job while one is active.
2. Validate local, distinct input/output URLs and positive even target dimensions.
3. Acquire security-scoped access for input and output.
4. Probe the source again for job-time truth.
5. Build a fresh availability snapshot for the exact source, target, and runtime.
6. Resolve Automatic or preserve the explicit backend identity.
7. Require `available`; a model-download-required state is not runnable.
8. Prepare exactly the resolved backend.
9. Verify that `prepared.actualBackendID` equals the resolved ID.
10. Run `VideoProcessingSession` and release all access and active-job state in `defer` paths.

The identity check is a correctness boundary. If an adapter reports another identity, Mirmir finishes that adapter and fails the job. It never treats a different method as a successful fallback.

Cancellation is cooperative at both Swift task and processing-loop levels. `ProcessingCancellation` uses a lock-protected flag and also checks `Task.checkCancellation()`. The media session checks it between significant operations and discards unpublished temporary output on every exit path.

## Backend abstraction

`UpscaleBackend` represents availability, preparation, and optional model-download behavior. Preparation returns a job-scoped `PreparedFrameUpscaler`. This separation matters because availability is a lightweight, repeatable question while preparation may allocate queues, caches, pools, model sessions, LUTs, or Metal pipelines.

Prepared implementations share these invariants:

- They disclose an `actualBackendID`.
- They consume and produce pixel buffers under a declared source/destination contract.
- They are used sequentially by a processing job unless their own implementation proves otherwise.
- They can finish/reset job-specific resources.
- Temporal implementations separately disclose their multi-output behavior.

The active catalog has 13 concrete implementations plus the Automatic selection policy. See [Backend Catalog and Selection](Backend-Catalog-and-Selection) for the complete matrix.

## Media I/O boundary

`VideoProbe` and `VideoProcessingSession` isolate AVFoundation behavior from the UI and backend algorithms.

`VideoProbe` requests precise timing and accepts only a readable, playable, unprotected asset with exactly one enabled video track. It derives raster size, transform, frame-rate/timing information, color characteristics, bit depth, range, clean aperture, pixel aspect ratio, and format consistency. Backends with a chroma-siting requirement validate it later from decoded `CVPixelBuffer` attachments during frame processing. Unsupported facts do not trigger silent conversion; they become availability or request failures.

`VideoProcessingSession` creates a sibling temporary QuickTime movie, an `AVAssetReader`, an `AVAssetWriter`, a pixel-buffer adaptor, and an optional audio path. Video samples are processed sequentially with strictly increasing presentation timestamps. Spatial methods emit one frame at the source PTS. The Smooth Motion temporal method may emit midpoint and current-frame outputs while retaining normal playback duration.

Writer completion is not success by itself. The session validates readability, playability, positive duration, expected encoded dimensions, requested audio presence, and readable first and tail video samples before publishing. See [AVFoundation Media Pipeline](AVFoundation-Media-Pipeline) and [Atomic Output and Failure Safety](Atomic-Output-and-Failure-Safety).

## Platform and security boundaries

The active app uses App Sandbox, hardened runtime, and the user-selected read/write file entitlement. `SecurityScopedAccess` pairs every successful `startAccessingSecurityScopedResource()` call with exactly one stop, including deinitialization protection.

The active application has no direct network or analytics client. Dashboard telemetry samples the Mirmir process's CPU, memory, and disk activity and logs through local `OSLog`. Network activity can still occur outside that client boundary through an Apple-managed VideoToolbox model download, an external link selected in About Mirmir, or macOS/filesystem-provider access to a user-selected network-mounted or cloud-backed file URL.

## Failure philosophy

Mirmir prefers a disclosed stop to an undisclosed substitution:

- Unsupported source, target, OS, GPU, SDK symbol, format, or model state is an availability result.
- An explicit method remains that method from selection through progress, processing, and failure.
- Automatic is a documented policy, not permission to change methods after processing begins.
- A processing failure never invokes another scaler.
- Input is never the output destination.
- Existing output requires explicit replacement intent.
- Unvalidated temporary output is never published.

## Source map

The implementation details above are anchored in the active repository at:

- [Mirmir/App/MirmirApp.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/App/MirmirApp.swift), lines 3–21.
- [Mirmir/App/RootView.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/App/RootView.swift), lines 4–9.
- [Mirmir/App/MirmirViewModel.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/App/MirmirViewModel.swift), lines 117–216 and 472–680.
- [Mirmir/App/MirmirWorkspaceRootView.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/App/MirmirWorkspaceRootView.swift), lines 74–218 and 780–1184.
- [Mirmir/Domain/AppState.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Domain/AppState.swift), lines 3–10.
- [Mirmir/Domain/UpscaleRequest.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Domain/UpscaleRequest.swift), lines 3–16.
- [Mirmir/Upscaling/FrameUpscaler.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/FrameUpscaler.swift), lines 40–117.
- [Mirmir/Upscaling/UpscaleCoordinator.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Upscaling/UpscaleCoordinator.swift), lines 3–158.
- [Mirmir/MediaIO/VideoProbe.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/VideoProbe.swift), lines 9–288.
- [Mirmir/MediaIO/VideoProcessingSession.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/VideoProcessingSession.swift), lines 6–566.
- [Mirmir/Platform/SecurityScopedAccess.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Platform/SecurityScopedAccess.swift), lines 11–47.

Next: [Active Source Boundary](Active-Source-Boundary) · [Backend Catalog and Selection](Backend-Catalog-and-Selection) · [AVFoundation Media Pipeline](AVFoundation-Media-Pipeline)
