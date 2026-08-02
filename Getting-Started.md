# Getting Started

Mirmir is a native, sandboxed macOS video upscaler for local files. A job combines one source video, an exact output size, one disclosed processing method, an output codec, and a destination folder. Mirmir inspects the source before enabling processing, validates method availability against the current Mac and target, then verifies the finished movie before publishing it.

![Mirmir Dashboard in Arctic Indigo](images/dashboard-light.png)

> [!IMPORTANT]
> Mirmir requires **macOS 15.4 or later** to run. Building the current source requires **Xcode 26 or later**. Some VideoToolbox enhancement methods use APIs that require **macOS 26 or later**, even though the rest of the app can run on macOS 15.4.

## Before you begin

| Requirement | What it means |
| --- | --- |
| macOS 15.4+ | Minimum version for launching Mirmir. |
| Xcode 26+ | Required only when building from source. The project uses current SDK declarations for newer VideoToolbox APIs. |
| User-selected source video | The active workflow accepts a movie through a file URL supplied by macOS. Protected media is rejected. A network-mounted or cloud-backed file URL must remain available through its filesystem provider. |
| Metal-capable Mac | Required for MetalFX, MPS, and Mirmir's deterministic Metal preview. CPU and framework availability varies by method. |
| Free destination space | Mirmir creates a sibling temporary movie before publishing the validated result. Allow room for that temporary output and the final file. |

Mirmir's currently implemented frame-processing contract is progressive SDR **8-bit NV12**: video-range `420v` or full-range `420f`, subject to method-specific constraints. There is no end-to-end P010/10-bit HDR path and no silent HDR-to-SDR tone mapping. Read [Media Format Support](Media-Format-Support) before preparing a large batch or uncommon source format.

## Build and launch from source

Clone the repository, then open `Mirmir.xcodeproj` in Xcode and run the shared **Mirmir** scheme. From Terminal, the repository helper builds into a local derived-data directory and launches the debug app:

> [!CAUTION]
> Every helper mode begins with `pkill -x Mirmir`. It terminates any running Mirmir process before building, including an instance you are actively using. Save or finish work in Mirmir before running the helper. Use the direct `xcodebuild` command below when you need a background build that does not launch or terminate the app.

```bash
./script/build_and_run.sh
```

Useful helper modes are:

| Command | Purpose |
| --- | --- |
| `./script/build_and_run.sh` | Build and launch a new app instance. |
| `./script/build_and_run.sh --verify` | Build, launch, and confirm that Mirmir remains running. |
| `./script/build_and_run.sh --logs` | Build, launch, and stream process logs. |
| `./script/build_and_run.sh --telemetry` | Build, launch, and stream logs for the `com.mirmir.app` subsystem. |
| `./script/build_and_run.sh --debug` | Build and start the executable under LLDB. |

To build without launching:

```bash
xcodebuild \
  -project Mirmir.xcodeproj \
  -scheme Mirmir \
  -configuration Debug \
  -destination 'platform=macOS' \
  build
```

For source layout and compiled-file boundaries, see [Active Source Boundary](Active-Source-Boundary). The active Xcode target is authoritative; retained experimental or remediation code outside that target does not add product behavior.

## Your first upscale

Open **Upscale** in the sidebar. The empty workspace accepts a file through **Choose Source**, the standard **File → Open Video…** command (`⌘O`), or drag and drop.

![Empty Upscale workspace](images/upscale-empty-light.png)

1. **Choose a source.** Select one local movie. Mirmir requests precise timing and checks that the asset is readable, playable, unprotected, decodable, and contains exactly one enabled video track.
2. **Review the initial target.** Mirmir starts at 2× the encoded raster unless a previously selected VideoToolbox Quality method requires a different supported integral scale. The 1.5×, 2×, 3×, and 4× buttons are convenient target setters, not guarantees that every method accepts that scale.
3. **Keep or change the aspect lock.** With the lock closed, editing width updates height and vice versa. Mirmir rounds calculated 4:2:0 dimensions to even values.
4. **Choose a method.** Automatic is selected initially. Open **Browse all methods** to see availability for the exact source, target, OS, and hardware. An explicit method never silently falls back to another method.
5. **Choose an output codec.** Select HEVC, H.264, or Apple ProRes 422. All three are written in a QuickTime `.mov` container.
6. **Select a destination.** Mirmir proposes a filename containing the target size and method. If the proposed name exists, it adds a numeric suffix. Use **Replace existing file** only when you intend to replace an existing destination.
7. **Choose the audio policy.** Leave **Preserve audio** enabled to retain one compatible audio track. If direct passthrough is not compatible, Mirmir attempts PCM decode and AAC encode. Disable it to create video-only output.
8. **Start the job.** The **Start Upscale** button becomes available only when the source, even target dimensions, destination, and method availability are valid.

```mermaid
flowchart LR
  S["Choose user-selected source"] --> P["Probe media facts"]
  P --> T["Set exact even target"]
  T --> M["Resolve method availability"]
  M --> O["Choose codec and destination"]
  O --> R["Process one bounded job"]
  R --> V["Validate temporary movie"]
  V --> U["Publish and review output"]
```

After a source is ready, the viewer exposes its draggable split immediately; until output exists, the right half is labeled **After preview pending**, as shown below.

![Upscale workspace with a source loaded and After preview pending](images/upscale-split-light.png)

During processing, Mirmir reports the active phase, frame count, and progress when the backend can provide it. **Cancel** returns the workspace to the ready source state and removes unpublished temporary output. After completion, the processed preview replaces the pending half; use the divider to compare source and output, then choose **Open Output**, **Reveal in Finder**, or **Process Another**.

## Choosing a method safely

The **Methods** page keeps every method visible and gives one of three results:

- **Available** — the method can run for the current source and target.
- **Model download required** — the VideoToolbox Quality configuration is compatible, but Apple reports that its system model is not ready. Use **Download Apple Model** explicitly.
- **Unavailable** — Mirmir states the exact reason, such as OS version, GPU support, dimensions, scale factor, range, color metadata, or an unimplemented adapter boundary.

![Method availability catalog](images/methods-availability-light.png)

Automatic is a transparent selection policy, not a processing algorithm. It considers available Apple-native spatial methods in a fixed order and shows which one it would use. It excludes both Mirmir deterministic previews and Smooth Motion. Once a job begins, a failure does not cause Automatic—or an explicit selection—to retry through another scaler. See [Backend Catalog and Selection](Backend-Catalog-and-Selection).

## First-run checks

Before committing to a long source, confirm:

- The source summary shows the expected encoded dimensions, frame rate, and duration.
- The target dimensions are positive and even.
- The selected method reads **Available**, not merely selectable.
- The destination is on a writable volume with sufficient space.
- The output codec is appropriate for your downstream application.
- **Preserve audio** reflects your intent; only one audio track is currently supported for preservation.
- HDR, interlacing, non-square pixels, and explicit clean-aperture constraints are not being silently ignored. Mirmir reports them as limitations or method-unavailability reasons.

## What the sidebar does—and does not store

The current product presents **Library** and **Queue** for orientation during the active session:

- Library shows the one currently selected source. It is not a persistent media database.
- Queue shows the one bounded live job or the most recent in-memory state. It is not a persistent multi-job scheduler.
- Source and destination URLs are not restored across launches. The app does not create persistent security-scoped bookmarks in this active workspace.
- Appearance is the one active persisted preference. Output choices and job state are current-session state.

See [User Workflow and Interface](User-Workflow-and-Interface) for a complete tour.

## If the first job cannot start

Read the validation text directly below **Start Upscale**. It identifies the missing requirement: source, positive even dimensions, destination folder, availability check, model state, or an unsupported method. For symptom-oriented recovery, see [Troubleshooting](Troubleshooting). For the exact input and output contract, see [Media Format Support](Media-Format-Support).

---

**Next:** continue to [User Workflow and Interface](User-Workflow-and-Interface), or review [Media Format Support](Media-Format-Support) before selecting production media.
