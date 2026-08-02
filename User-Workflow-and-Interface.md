# User Workflow and Interface

Mirmir organizes one local upscaling job into eight destinations. The sidebar remains the navigation anchor; the header reports the current screen and processing readiness; the main workspace changes with the selected destination. All screens observe the same in-memory `MirmirViewModel`, so a source or job state selected in one screen is immediately reflected in the others.

![Mirmir Dashboard in Arctic Indigo](images/dashboard-light.png)

## Navigation map

| Destination | Primary purpose | Current-state boundary |
| --- | --- | --- |
| Dashboard | Summarize source, target, method, live process telemetry, and progress. | Live session only. |
| Library | Show or choose the one active source. | Not a persistent media-history database. |
| Upscale | Configure, run, cancel, and review one job. | One bounded job at a time. |
| Queue | Show the active or most recent job state. | Not a persistent queue or batch scheduler. |
| Methods | Explain every method and its source/target-specific availability. | Recomputed when source or target changes. |
| Settings | Choose appearance and current output preferences. | Appearance persists; job/output state does not. |
| About Mirmir | Show version, legal acknowledgement, publisher, and product context. | Informational. External links open only when selected. |
| Diagnostics | Show the current source, target, selected method, and availability. | Current product state, not a stored diagnostics archive. |

At widths below 1120 points, the sidebar collapses to icons. The app window has a minimum size of 960 × 680 and a default size of 1180 × 780. Hover help and accessibility labels retain destination names in compact mode.

## Dashboard

Dashboard is the at-a-glance operating surface. It groups information into **Job Configuration**, **Live Telemetry**, and **Progress**.

![Mirmir Dashboard in Midnight Nordic](images/dashboard-dark.png)

### Job Configuration

The three status cards show:

- **Source** — selected filename and encoded size.
- **Output** — exact target width × height and selected codec.
- **Method** — selected backend and its current availability.

**Open Workspace** takes you directly to Upscale without clearing the current state.

### Live Telemetry

| Card | Meaning | Important qualification |
| --- | --- | --- |
| Mirmir CPU | Process CPU use sampled on Activity Monitor's scale. | It can exceed 100% on multicore work. |
| Memory | Physical footprint and resident memory for the Mirmir process. | It is not total system memory use. |
| GPU Route | Whether an explicit Metal-backed method is preparing, active, selected, or idle. | It is not system GPU utilization or a percentage. |
| Disk I/O | Mirmir process read/write throughput over the sampling interval. | It is not volume-wide throughput. |

The telemetry badge normally reads **Live · 1 second** after sampling begins. A telemetry sampling failure changes the cards to an unavailable state but does not by itself change backend availability.

### Progress

**Queue Progress** describes the single current job: zero waiting, one active while processing, or one of one completed. **Video Progress** uses the backend's fraction when available and falls back to processed time against duration. Finalization and validation are shown as post-frame phases.

## Library

![Current-session Library view](images/library-light.png)

Library is a convenience view over `currentVideoInfo`. Use **Choose Video…** to replace the current source or **Open in Upscale** to continue configuration.

> [!NOTE]
> The active Library does not persist media history, thumbnails, source URLs, or completed jobs. Selecting another source replaces the one current source; relaunching Mirmir starts without that source.

## Upscale workspace

Upscale is the core workflow. Its full-width layout places the viewer beside a 310-point settings inspector. When the sidebar is compact, the inspector moves below the viewer so controls remain reachable.

### 1. Source strip

Use **Choose Source**, drag a file onto the empty viewer, or press `⌘O`. After probing, the source strip reports filename, encoded dimensions, nominal frame rate, and duration. The Finder button reveals the selected source.

![Empty source state](images/upscale-empty-light.png)

The source moves through these visible states:

```mermaid
stateDiagram-v2
  [*] --> Empty
  Empty --> Probing: Choose or drop source
  Probing --> Ready: Probe succeeds
  Probing --> Failed: Probe fails
  Ready --> Processing: Start valid job
  Processing --> Ready: Cancel
  Processing --> Completed: Validate and publish
  Processing --> Failed: Read, backend, write, or validation failure
  Failed --> Ready: Return to Settings
  Completed --> Empty: Process Another
```

### 2. Before / After Viewer

In the empty state, the viewer is a drop target. Once a source is ready, Mirmir loads a representative frame at approximately the middle of the video and presents it in both halves while **After preview pending** remains on the right. During processing, the right half reads **Building after view**. After completion, the output frame replaces that placeholder.

Drag anywhere in the viewer to move the split divider between 8% and 92%. The lower labels distinguish source display size from output encoded size. This is a review aid; it does not alter the encoded output.

![Upscale workspace showing the source preview on both sides while the processed preview is pending](images/upscale-split-light.png)

### 3. Target dimensions

Target width and height describe the encoded output raster. Mirmir initializes them to 2× the source encoded raster in the normal flow. Use the lock to preserve source aspect ratio while editing one field, or unlock it for an intentional custom target.

The preset buttons calculate 1.5×, 2×, 3×, or 4× from the source raster. All targets must remain positive and even because current output paths use 4:2:0 chroma. A valid dimension does not imply that every method accepts the same scale; availability refreshes after target changes.

When a VideoToolbox Quality or Low Latency selection requires a different supported uniform scale, Mirmir asks before changing the target. The confirmation names both the current and proposed dimensions.

### 4. Method

The method menu groups selections by processing family. The inspector shows the selected method's summary and status. **Browse all methods** opens the complete catalog without losing the source or target.

![Methods and availability reasons](images/methods-availability-light.png)

Availability is evaluated using the current:

- source raster, format, range, dynamic range, color, scan, and geometry facts;
- exact output width and height;
- macOS version and SDK-compiled adapter surface;
- Metal and framework capabilities; and
- Apple-managed model state where applicable.

Explicit selection is identity-preserving. Mirmir does not run a different scaler if the selected method becomes unavailable or fails. Automatic resolves its documented policy before preparation and likewise does not switch methods after processing starts. See [Backend Catalog and Selection](Backend-Catalog-and-Selection).

### 5. Output

Choose HEVC, H.264, or Apple ProRes 422. **Choose destination folder…** creates a proposed `.mov` filename using a sanitized source stem, target dimensions, and method token. Mirmir adds `-2`, `-3`, and so on when that proposed name is already present.

**Preserve audio** is enabled only when the source has audio. Current preservation supports one audio track: direct passthrough when the reader/writer accept it, otherwise PCM decode and AAC encode. **Replace existing file** supplies explicit overwrite intent; without it, an existing destination is rejected.

### 6. Start, cancel, and complete

**Start Upscale** is disabled until every presentation-layer gate passes. The text below the button states the first unmet condition. During processing, **Cancel** replaces Start and is also bound to the cancel action.

The possible phase labels are:

1. Probing
2. Preparing backend
3. Preparing media
4. Processing video
5. Processing audio
6. Finalizing
7. Validating output
8. Completed

These labels are not a strictly serial audio/video timeline. Audio copying or transcoding runs concurrently with the sequential video loop, so processing-video and processing-audio progress events can overlap. Finalizing begins only after the video backend is finished, the video input is marked finished, and the audio task has completed.

A completed job offers **Open Output**, **Reveal in Finder**, and **Process Another**. Processing another clears the active source and returns the state machine to Empty.

## Queue

![Queue showing No active job in the current session](images/queue-light.png)

Queue gives the one active job a dedicated status view. It reports one of four practical conditions: no active job, one job processing, the last job completed, or the last job needs attention. During processing, it offers **Cancel**.

> [!IMPORTANT]
> Queue is not a durable batch system. It does not contain multiple waiting items, resume jobs after relaunch, or imply that retained release/persistence code elsewhere in the repository is active.

## Methods

Methods is both a selector and an explanation surface. Every descriptor stays visible even when unavailable. Each row contains the product title, method summary, operation class, selected state, and one actionable status.

Automatic rows additionally disclose **Would use _method_** when a proposal exists. A model-download-required method remains distinct from Available and cannot start until the model becomes ready.

## Settings

![Mirmir Settings](images/settings-light.png)

Settings contains:

- **Appearance** — System, Midnight Nordic, or Arctic Indigo. This is stored through the `mirmir.appearance` app preference.
- **Current output preferences** — HEVC, H.264, or ProRes 422 and the current Preserve Audio choice. These update the active workspace but are not a durable job preset system.

The footer states two core boundaries: source URLs are not persisted without security-scoped bookmarks, and explicit backend selection never silently falls back.

## About Mirmir

About Mirmir presents the approved Mirmir icon and wordmark, version/build, Raven Forge Software identity, minimum macOS version, sandbox status, ASH model acknowledgement link, product explanation, and user-initiated external links.

![About Mirmir in Arctic Indigo](images/about-light.png)

![About Mirmir in Midnight Nordic](images/about-dark.png)

At a content width of 800 points or greater, the identity and story panels sit side by side. Narrower content stacks them vertically. Text selection is enabled in the story panel.

The About Mirmir story describes temporal concepts in the broader ASH framework. This build does not substantiate cross-frame ASH temporal persistence in the active deterministic CPU route: version 1.2.0 passes both `history` and `temporalEvidence` as `nil` and is documented here as frame-local spatial processing.

## Diagnostics

Diagnostics exposes four current facts: source, target, selected method, and availability. It also states the deterministic Metal preview boundary: its P05 runtime ABI is created in memory, compiled with precise FP32 functions, does not substitute the CPU backend, and is not a release-locked artifact.

![Current-state Diagnostics view](images/diagnostics-light.png)

For local OSLog streaming, use the source helper's `--logs` or `--telemetry` mode. For diagnostic interpretation, see [Troubleshooting](Troubleshooting) and [Dashboard Telemetry](Dashboard-Telemetry).

## Interface behavior to rely on

- Controls that can mutate a job are disabled while processing.
- Status colors supplement text and symbols; they are not the only availability cue.
- Every primary navigation item has a text or accessibility label.
- The viewer split exposes an accessibility value for divider percentage.
- Failure text names the selected backend when processing fails under that identity.
- Cancelled, failed, or unvalidated work is not published as a final output.

---

**Next:** use [Getting Started](Getting-Started) for a first job, [Media Format Support](Media-Format-Support) for source constraints, or [Brand and Visual System](Brand-and-Visual-System) for visual tokens and responsive rules.
