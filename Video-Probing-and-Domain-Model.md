# Video Probing and Domain Model

Mirmir separates **what a source reports** from **what a processing method supports**. `VideoProbe` turns one local movie into a stable `VideoInfo` value. The view model then combines that value with an exact target and runtime environment to build a method-availability snapshot. Unsupported facts remain visible as unavailable reasons instead of being normalized away.

For user-facing format guidance, see [Media Format Support](Media-Format-Support). For concurrency and service ownership, see [Architecture Overview](Architecture-Overview).

## Probe sequence

`VideoProbe` creates an `AVURLAsset` with precise duration and timing enabled, then loads the relevant asset and track properties asynchronously.

```mermaid
flowchart TD
  URL["User-selected file URL"] --> ASSET["AVURLAsset<br/>precise timing requested"]
  ASSET --> AG["Asset gates<br/>unprotected · readable · playable"]
  AG --> TG["Track gates<br/>video exists · exactly one enabled · decodable"]
  TG --> FF["Consistent format descriptions"]
  FF --> GEO["Encoded, presentation, and display geometry"]
  FF --> COL["Color, range, bit depth, field metadata"]
  TG --> TIM["Duration, frame-rate, timing, data-rate facts"]
  GEO --> INFO["VideoInfo"]
  COL --> INFO
  TIM --> INFO
  INFO --> CAT["Availability snapshot for exact target"]
```

The probe rejects a source when any of these conditions is true:

- the URL is not a file URL;
- the asset is protected, unreadable, or unplayable;
- no video track exists;
- video tracks exist but none is enabled;
- more than one video track is enabled;
- the enabled video track is not playable or decodable;
- natural, presentation, or transformed display geometry is invalid; or
- format descriptions change codec, geometry, or color facts over time.

Audio is counted during probing, but audio-track compatibility is decided later when the media session creates a passthrough or transcode path.

## `VideoInfo`

`VideoInfo` is an immutable, sendable snapshot of source facts.

| Field group | Captured information | How Mirmir uses it |
| --- | --- | --- |
| Identity | File URL and filename | File access, UI summary, output-name proposal. |
| Timing | Duration, nominal frame rate, minimum frame duration, estimated frame count | Progress display, sample timing, output validation. Frame count is explicitly an estimate when derived from rate × duration. |
| Geometry | Encoded, natural, presentation, and display sizes; preferred transform; clean aperture; pixel aspect ratio | Target setup, method constraints, orientation retention, availability reasons. |
| Format | Codec FourCC and estimated data rate | Diagnostics and source characterization. Input acceptance still depends on AVFoundation decoding. |
| Tracks | Total video-track count, audio presence, audio-track count | Exactly one enabled video track is required; one audio track can be preserved. |
| Readiness | Asset readable/playable flags | Source admission. |
| Storage | File size when available | Presentation and diagnostics. |
| Color | Primaries, transfer, YCbCr matrix, bit depth, range, field metadata, HDR metadata flags, dynamic range | NV12 range selection, HDR refusal, backend color contracts, output metadata. |

Unknown metadata remains unknown. Mirmir does not invent a frame rate, range, bit depth, or color identity merely to make a backend appear available.

## Geometry vocabulary

Video files can describe several valid sizes at once. Mirmir keeps them separate:

| Term | Meaning |
| --- | --- |
| Encoded size | Pixel raster stored by the video format description. Target dimensions and most backend contracts are based on this size. |
| Natural size | AVFoundation track size before applying presentation metadata. Used as a fallback if an encoded size is unavailable. |
| Presentation size | Format-description dimensions after considering pixel aspect ratio and clean aperture. |
| Display size | Presentation bounds after the preferred transform. This is the useful visible orientation for portrait, landscape, or square classification. |
| Preferred transform | Track matrix retained on output so a portrait source remains portrait without rotating the encoded raster during scaling. |
| Clean aperture | A visible sub-rectangle inside the encoded raster. Current adapters do not perform explicit clean-aperture rescaling. |
| Pixel aspect ratio | Horizontal:vertical pixel spacing. Current supported processing requires square pixels. |

`VideoGeometry.orientation` classifies display size as landscape, portrait, square, or unknown. The classification is descriptive; it does not change the target raster.

## Color and scan facts

`VideoColorInfo` keeps the compressed track's declarative metadata:

- color primaries;
- transfer function and alternative transfer characteristics;
- YCbCr matrix;
- bits per component when present;
- full-range/video-range flag;
- field count and field detail;
- mastering-display and content-light-level metadata presence; and
- dynamic range: SDR, HDR, or Unknown.

HDR classification is conservative. A source is classified as HDR when the asset advertises the HDR media characteristic, uses PQ or HLG transfer, or carries mastering-display/content-light-level metadata. A recognized SDR transfer produces SDR; otherwise the result is Unknown.

The active probe does not claim that a compressed source is already an in-memory NV12 pixel buffer. Backend preparation requests a decoded 8-bit NV12 contract from AVFoundation based on the explicit range and validates actual pixel buffers at runtime. See [Media Format Support](Media-Format-Support).

## Domain state machine

`AppState` has six user-visible cases:

| State | Associated value | Meaning |
| --- | --- | --- |
| `empty` | None | No active source. |
| `probing` | Source URL | Mirmir is inspecting a newly selected file. |
| `ready` | `VideoInfo` | Source facts are available; target and method can be configured. |
| `processing` | `VideoInfo`, `UpscaleProgress` | One job is running. |
| `completed` | `VideoInfo`, `UpscaleResult` | Output passed validation and was published. |
| `failed` | `MirmirError` | Probe, request, backend, media, or publication failed. |

```mermaid
stateDiagram-v2
  Empty --> Probing: selectVideo
  Probing --> Ready: VideoInfo
  Probing --> Failed: MirmirError
  Ready --> Processing: valid UpscaleRequest
  Processing --> Completed: validated UpscaleResult
  Processing --> Ready: cancellation
  Processing --> Failed: error
  Failed --> Ready: source still present
  Completed --> Empty: processAnother
```

This state is intentionally in memory. It does not represent a persistent queue or media library.

## Request, progress, and result contracts

### `UpscaleRequest`

An immutable request contains:

- input and output URLs;
- requested backend identity;
- exact target width and height;
- output codec;
- preserve-audio intent; and
- overwrite-existing-file intent.

The UI's `canStart` gate requires a source, destination, positive even target, available method, and no active/completed job. The coordinator validates correctness-sensitive conditions again at job time, including file access and backend identity.

### `UpscaleProgress`

Progress contains the current phase, optional fraction, processed frame count, optional processed time and duration, and the actual backend identity. The phases are Probing, Preparing backend, Preparing media, Processing video, Processing audio, Finalizing, Validating output, and Completed.

The `actualBackendID` is more than display text: it lets the coordinator and UI verify that an explicit selection remained the same method through preparation and processing.

### `UpscaleResult`

A result exists only after output validation and atomic publication. It records the final URL, actual backend, encoded dimensions, duration, codec, audio result, processed frame count, and processing duration. Audio result is one of Preserved, Transcoded, Absent, or Not requested.

## Availability is derived, not stored

`BackendAvailability` has three states:

- `available`;
- `modelDownloadRequired(progress:)`; or
- `unavailable(reason:)`.

Availability reasons carry structured context for old OS versions, SDK adapter absence, unsupported Apple APIs, missing Metal devices, source or target dimensions, scale factors, pixel format/bit depth, HDR preservation, model state, deterministic asset state, unimplemented adapters, and the absence of an Automatic candidate.

When the target changes, the view model discards the previous catalog snapshot and evaluates every method again. The result is scoped to that source URL and target size. A green result for one target is not evidence that another target will work.

Automatic uses the same snapshot. It proposes the first **Available** method in a fixed seven-method order; `modelDownloadRequired` is not treated as available. Explicit methods resolve to themselves even when unavailable, so the UI can preserve identity and report the reason.

## Error model

`MirmirError` turns implementation failures into direct user guidance. Major groups include:

- **Source admission:** unreadable, unplayable, protected, missing/disabled/multiple video tracks, undecodable track, invalid geometry.
- **Request and access:** invalid request, input access denied, output access denied, output already exists.
- **Backend:** unavailable or failed processing, including method and optional frame index.
- **Media session:** reader failure, writer failure, unsafe finalization.
- **Cancellation:** explicit cancellation with no output retained.

The error surface does not trigger a fallback. A failure under an explicit backend names that backend and remains a failure under that identity.

## Source-of-truth cautions

The repository retains older domain, queue, history, diagnostics, and release types that are outside the active target. Do not merge their behavior into the current `AppState`, `VideoInfo`, or workspace. See [Active Source Boundary](Active-Source-Boundary) for the compiled inventory.

---

**Next:** read [Media Format Support](Media-Format-Support) for operational constraints or [Backend Catalog and Selection](Backend-Catalog-and-Selection) for method resolution.
