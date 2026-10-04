# Dashboard Telemetry

The Dashboard reports local, app-specific operational state. It does not send
media or usage analytics to a remote service and it does not present inferred
hardware utilization as a measured fact.

![Dashboard](images/dashboard-light.png)

_Historical dashboard capture. It does not show the current Settings,
Diagnostics, Upscale, or Compare surfaces._

## Cards

- **Mirmir CPU:** process CPU observations derived from local counters.
- **Memory:** the application's physical-memory footprint.
- **Disk I/O:** process-scoped read/write activity derived from successive
  counter samples.
- **Metal route:** unavailable, ready, idle, preparing, active, or selected
  during concurrent media work. This is route activity, not GPU utilization.
- **Job and video progress:** durable job state, phase, processed media, and
  available fractions.

Rate values require a prior sample. After launch, a sampling error, or a
counter reset, the Dashboard establishes a new baseline before displaying a
rate.

## Sampling and units

The Dashboard refreshes once per second. Version 1.5.0 converts process resource
counters from Mach ticks to nanoseconds before calculating CPU percentages.
One fully occupied core is 100%; a process using multiple cores can exceed
100%. Earlier exports on the investigated M4 Pro understated CPU by about
41.67 times, so a reported 2.4% represented roughly one busy core.

The journal records the first CPU-bearing sample during active processing and
then at most once per minute. Each saved CPU value describes the latest sampling
interval, not a minute average. Idle dashboard observations are not journaled.
Metal device identity is recorded once with the session. Disk counters describe
physical process I/O; cached logical reads such as repeated source hashing do
not necessarily appear as equivalent physical read bytes.

## Qualification distinction

Dashboard timing and progress are user-facing diagnostics. They are not the
locked Release benchmark samples used for the 20% processing-time gate, and a
healthy Dashboard does not itself prove the 5% quality gate or M7 simulator
selection. The completed M7 result comes from the sealed candidate evidence,
not Dashboard observations.

## Privacy

Telemetry is collected from the local Mirmir process and current job state.
Source content is not sampled for analytics. Apple-managed model acquisition
for eligible VideoToolbox routes remains a platform operation.

For job-correlated failures, persistence health, actual resource high-water
counters, and export, use [Settings and Diagnostics](Settings-and-Diagnostics).
Its **JSON…** and **Markdown…** controls export the persistent diagnostic
journal; **App Logs…** exports the unified-log entries still available for the
current process.
