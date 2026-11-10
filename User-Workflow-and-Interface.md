# User Workflow and Interface

Mirmir exposes media facts, backend identity, preservation decisions, durable
job state, and output verification as one explicit workflow. Deterministic
ASH routes keep method identity visible from selection through publication—
see [ASH and Mirmir](ASH-and-Mirmir).

```mermaid
flowchart TD
  A["Choose source"] --> B["Inspect probed facts"]
  B --> C["Set target + method"]
  C --> D["Review preservation plan"]
  D --> E["Choose codec + destination"]
  E --> F["Run / queue"]
  F --> G["Sampled progress · pause/resume"]
  G --> H["Semantic verify"]
  H -->|ok| I["Atomic publish"]
  H -->|fail| J["Contain or authenticated resume"]
  I --> K["Compare review optional"]
```

## Reopen the workspace

Choose **Window > Show Main Window** or press **Command-0** after closing the
main window. The action also brings an existing workspace forward. Closing the
window leaves the application running. See [Window Lifecycle](Window-Lifecycle)
for native verification results and the manual input checks not exercised.

## Typical job

1. **Choose source.** Mirmir stores a security-scoped bookmark and probes the
   complete media asset.
2. **Inspect facts.** Review raster, timing, range, transfer, HDR, scan, alpha,
   geometry, and track information.
3. **Set target and method.** Enter integral upscale dimensions and choose an
   Available backend. Unavailable choices remain explainable.
4. **Review preservation plan.** Every enabled video and associated media track
   receives a process, transcode, pass-through, or consent-bound drop action.
5. **Choose output.** Select the codec and destination; replacement requires
   explicit consent.
6. **Run or queue.** The durable queue records request, plan/runtime identity,
   priority, attempts, history, bookmarks, and artifacts.
7. **Watch sampled progress.** Upscale displays one live processing preview.
   It may wait for the first sample and is not the completed comparison player.
8. **Pause, resume, or cancel.** Pause closes a supported segment boundary;
   resume revalidates identity; cancel is a distinct terminal action.
9. **Verify and publish.** Completion appears only after deterministic
   assembly, reopen, semantic validation, and atomic publication.

## Job and cache cleanup

An inactive queue row exposes a confirmed Delete action. Finished and
unfinished inactive jobs can also be deleted in bulk from Settings, and Clear
Cache removes all inactive jobs plus recognized queue-owned working artifacts.
Active probing, planning, processing, pausing, verification, commit, and
recovery states reject deletion until paused or cancelled.

The cache location can change only when its queue is empty; existing jobs are
never migrated silently. Completed output movies live at their selected
destinations, outside the cache deletion namespace. See
[Cache Management](Cache-Management).

## Relaunch behavior

Launch recovery reconciles jobs and registered/legacy partial artifacts.
Compatible work may resume. A failed job can re-enter recovery only from an
authenticated, compatible, nonterminal checkpoint. Corrupt or foreign state is
contained and reported rather than adopted silently.

## Explicit backend identity

The selected and actual backend identities must match. An explicit failure is
reported under the selected method. Automatic resolves one eligible route
before processing and does not retry another method after failure.

## Result review

Compare is a primary destination separate from Upscale. Its Original and
Upscaled pickers accept any two readable movies; Use Last Completed Job fills
both selections when the current completed job provides them. Compare supplies
play, pause, replay, scrub, drift correction, an adjustable split, and one
audio stream defaulting to the Upscaled file. Playback remains informational;
the reopened semantic media verifier is the product completion gate.

See [Getting Started](Getting-Started),
[Backend Catalog and Selection](Backend-Catalog-and-Selection), and
[Atomic Output and Failure Safety](Atomic-Output-and-Failure-Safety).
