# Dashboard Telemetry

Mirmir’s Dashboard combines the current job configuration and progress with a small set of **live, app-process-specific** resource measurements. Its telemetry is intentionally narrow: it reports values the application can sample truthfully and labels route state separately from hardware utilization.

![Mirmir Dashboard in Arctic Indigo](images/dashboard-light.png)

<details>
<summary>Midnight Nordic appearance</summary>

![Mirmir Dashboard in Midnight Nordic](images/dashboard-dark.png)

</details>

## What the Dashboard shows

The screen has three distinct information groups:

1. **Job Configuration** — source filename and encoded dimensions, requested output dimensions and codec, and the selected method with its availability.
2. **Live Telemetry** — Mirmir CPU, physical footprint, resident memory, process disk read/write rates, and explicit Metal-route state.
3. **Progress** — the single-job queue state and video timeline/frame progress.

These groups come from different sources. Media and backend state comes from <code>MirmirViewModel</code>. Process counters come from <code>proc_pid_rusage</code>. Metal-route state is derived from the actual backend and processing phase; it is not derived from a utilization counter.

## Sampling lifecycle

<code>MirmirDashboardTelemetry</code> is a main-actor observable object owned by the workspace root view. A SwiftUI task starts its monitor with the view lifecycle:

- reset the previous counter baseline;
- sample immediately;
- sleep for approximately one second;
- sample again and calculate deltas;
- repeat until the view task is cancelled.

Cancellation of the SwiftUI task breaks the sleep loop and stops sampling. The sampler does not create a detached background daemon or persist samples.

The first successful sample can immediately publish current memory and cumulative I/O counters, but it cannot calculate CPU or byte-per-second rates until a second sample establishes an elapsed interval. The UI renders those fields as **Sampling…** rather than inventing a zero.

## Process counters

The system sampler asks <code>proc_pid_rusage(getpid(), RUSAGE_INFO_V2, …)</code> for the current Mirmir process. Each sample contains:

| Counter | Meaning in the Dashboard |
| --- | --- |
| <code>ri_user_time</code> | Cumulative user CPU time for Mirmir |
| <code>ri_system_time</code> | Cumulative system CPU time for Mirmir |
| <code>ri_resident_size</code> | Current resident bytes |
| <code>ri_phys_footprint</code> | Physical-memory footprint |
| <code>ri_diskio_bytesread</code> | Cumulative process disk bytes read |
| <code>ri_diskio_byteswritten</code> | Cumulative process disk bytes written |
| <code>mach_continuous_time()</code> | Monotonic sample timestamp used for the interval |

The timestamp delta is converted to nanoseconds using <code>mach_timebase_info</code>. Counter regressions, non-finite calculations, or a non-positive interval invalidate only the affected rate.

## CPU calculation

The CPU card uses the change in Mirmir’s cumulative user and system CPU time divided by the elapsed continuous wall time:

$$
\text{CPU percent} =
\frac{\Delta \text{user ns} + \Delta \text{system ns}}
     {\Delta \text{wall ns}}
\times 100
$$

This follows the familiar Activity Monitor process scale. A multithreaded process can consume more than one logical core during the interval, so the value may exceed 100%. The implementation deliberately does not clamp the numeric result to 100%.

The small visual progress indicator saturates at its display range, while the textual percentage remains the authoritative value. The Dashboard does not report whole-system CPU utilization.

## Memory values

The card’s primary value is **physical footprint**, formatted with <code>ByteCountFormatter</code>. Physical footprint is the process-accounting measure used to represent Mirmir’s effective physical-memory impact.

The secondary value is **resident memory**. Resident size and physical footprint answer related but different questions and may differ substantially. Neither value is:

- total physical memory installed in the Mac;
- system-wide memory pressure;
- peak memory;
- GPU-only allocation size;
- a promise about memory available to another process.

Both are point-in-time values from the latest successful sample.

## Disk I/O rates

Read and write cards show per-second rates calculated independently:

$$
\text{bytes per second} =
\frac{\text{current cumulative bytes} - \text{previous cumulative bytes}}
     {\text{elapsed seconds}}
$$

Read and write counter regressions are handled separately, so one invalid delta does not erase a valid rate for the other direction. Values below half a byte per second format as 0 B/s. A first sample or invalid delta shows **Sampling…**.

These counters are process disk I/O reported by Darwin. They are not the selected media file’s bitrate, storage-device throughput, network traffic, or a prediction of remaining work.

## GPU Route: state, not percentage

Mirmir does not expose a system GPU-utilization API in this Dashboard. The **GPU Route** card therefore reports only what the application knows from explicit routing:

| Situation | Displayed state | Interpretation |
| --- | --- | --- |
| No Metal device | Unavailable | No default Metal device was reported |
| No active job | Ready | A Metal device exists; this does not mean it is busy |
| Active non-Metal backend | Idle | The current method is not an explicit Metal route |
| Explicit Metal backend, pre-video phase | Preparing | The selected route is being prepared |
| Explicit Metal backend, video phase | Active | Mirmir is processing video through that explicit Metal route |
| Audio-copy phase | Selected | The Metal method remains selected; audio can overlap video, so no false completion claim is made |
| Finalizing, validating, or completed | Idle | The video pass is complete |

The explicit Metal set is:

- Mirmir Deterministic Metal;
- MetalFX Spatial;
- MPS Lanczos;
- MPS Bilinear.

The actual backend ID from progress takes precedence over the requested selection. This matters for the explicit **Automatic** choice, which resolves to one concrete backend before processing. The Dashboard still does not report a GPU percentage, command-processor occupancy, system GPU load, frame-time estimate, energy value, or GPU memory figure.

> If a future implementation adds GPU utilization, it must come from a documented measurement source and be labeled with its exact scope. The current card must not be interpreted as such a measurement.

## Progress semantics

The application supports one active job. Queue detail therefore reports one active job and zero waiting while processing, or a corresponding ready, stopped, completed, or empty state.

The domain progress fraction is driven by processed video presentation time when available. The Video Progress row uses that fraction, shows processed time and frame count, and becomes 100% during finalization and validation because the video pass has completed. Audio copying may run concurrently with video processing; when its event is current, the UI avoids fabricating a video time or frame count and waits for the next video update.

Final job completion is distinct from reaching the end of the video pass. The output must still finish writing, pass media validation, and publish atomically before the application enters the completed state.

## Failure and recovery

If <code>proc_pid_rusage</code> fails:

- the current snapshot and previous baseline are cleared;
- cards show telemetry as unavailable;
- a single error is logged with the errno number and <code>strerror</code> description;
- repeated failures are not logged every second;
- the next successful sample clears the error and logs one recovery notice;
- rate fields wait for another baseline before resuming.

Telemetry failure does not cancel an upscale. It affects only the dashboard resource cards.

## Privacy properties

Dashboard sampling stays within the process:

- no telemetry sample is sent to a server;
- no analytics SDK is used;
- no sample history is persisted by <code>MirmirDashboardTelemetry</code>;
- filenames shown in Job Configuration come from the active local selection and are not included in process-counter logs;
- the default ASH product adapters use no-op ASH instrumentation.

The application can still initiate an Apple-managed VideoToolbox model download after the user clicks **Download Apple Model**, and clicked website/repository links open outside Mirmir. Those behaviors are discussed in [Security and Privacy](Security-and-Privacy); they are not Dashboard analytics.

## Interpretation checklist

Use the cards as follows:

- **Mirmir CPU** — process CPU consumption during the last interval.
- **Memory** — current Mirmir physical footprint, with resident size as context.
- **Disk I/O** — recent process read/write byte rates.
- **GPU Route** — whether an explicit Metal method is selected and in the video phase.
- **Queue/Video Progress** — current application job state and media timeline progress.

Do not use the cards as system-wide performance counters, benchmark certification, GPU utilization, thermal status, or a substitute for Instruments, Activity Monitor, or Metal System Trace.

## Source map

- [Mirmir/App/MirmirWorkspaceSupport.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/App/MirmirWorkspaceSupport.swift)
- [Mirmir/App/MirmirWorkspaceRootView.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/App/MirmirWorkspaceRootView.swift)
- [Mirmir/Support/Log.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Support/Log.swift)
- [MirmirTests/MirmirTests.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/MirmirTests/MirmirTests.swift)
- [Mirmir/Domain/UpscaleProgress.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Domain/UpscaleProgress.swift)
- [Mirmir/MediaIO/VideoProcessingSession.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/MediaIO/VideoProcessingSession.swift)

See [Testing and Verification](Testing-and-Verification) for the telemetry calculator tests and the [Glossary](Glossary) for metric definitions.
