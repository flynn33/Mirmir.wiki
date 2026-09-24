# User Workflow and Interface

Mirmir exposes media facts, backend identity, preservation decisions, durable
job state, and output verification as one explicit workflow.

## Typical job

1. **Choose source.** Mirmir stores a security-scoped bookmark and probes the
   complete media asset.
2. **Inspect facts.** Review raster, timing, range, transfer, HDR, scan, alpha,
   geometry, and track information.
3. **Choose deterministic resources if applicable.** Settings persists an
   Efficient, Balanced, High, or Maximum preference for new deterministic
   jobs. Running/queued jobs keep their requested level, the effective budget
   is fixed at execution start after safety clamps, and Apple-native methods
   remain framework-scheduled.
4. **Set target and method.** Enter integral upscale dimensions and choose an
   Available backend. Unavailable choices remain explainable.
5. **Review preservation plan.** Every enabled video and associated media track
   receives a process, transcode, pass-through, or consent-bound drop action.
6. **Choose output.** Select the codec and destination; replacement requires
   explicit consent.
7. **Run or queue.** The durable queue records request, plan/runtime identity,
   priority, attempts, history, bookmarks, and artifacts.
8. **Watch sampled progress.** The split view periodically displays the
   corresponding source and processed production frame. This is live sampled
   progress rather than continuous playback.
9. **Pause, resume, or cancel.** Pause closes a supported segment boundary;
   resume revalidates identity; cancel is a distinct terminal action.
10. **Verify and publish.** Completion appears only after deterministic
   assembly, reopen, semantic validation, and atomic publication.

## Relaunch behavior

Launch recovery reconciles jobs and registered/legacy partial artifacts.
Compatible work may resume. Corrupt or foreign state is contained and reported
rather than adopted silently.

## Explicit backend identity

The selected and actual backend identities must match. An explicit failure is
reported under the selected method. Automatic resolves one eligible route
before processing and does not retry another method after failure.

## Result review

The completion surface reports the destination and loads synchronized
source/output playback with play, pause, replay, scrub, drift correction, and
an adjustable split. If a media asset cannot be reopened, the view provides
retry and source-reauthorization guidance. Playback remains informational; the
reopened semantic media verifier is the product completion gate.

See [Getting Started](Getting-Started),
[Backend Catalog and Selection](Backend-Catalog-and-Selection), and
[Atomic Output and Failure Safety](Atomic-Output-and-Failure-Safety). Resource
and export controls are documented in
[Settings and Diagnostics](Settings-and-Diagnostics).
