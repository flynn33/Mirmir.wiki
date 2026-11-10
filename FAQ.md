# Frequently Asked Questions

## What is the ASH Model, and how does it relate to Mirmir?

ASH (Adinkra-Stabilized Hypercube Model) is a deterministic finite-state
framework for 9-bit hypercube mathematics, a `[9,4,4]` code, and image/video
state mapping. Mirmir is a macOS video product that implements those
deterministic semantics as authenticated P06 CPU and Metal executors, plus the
planning, durability, and verification shell around them.

In short: **ASH specifies the semantic kernel; Mirmir proves that kernel can
drive real software.** See [ASH Model](ASH-Model) and
[ASH and Mirmir](ASH-and-Mirmir). Cosmology / interpretive ASH-Physics claims are
research work in the ASH-Model repository and are not Mirmir product claims.

## What is the current source version?

Current source identity is **1.7.1 (19)**. It adds **Window > Show Main Window**
(**Command-0**) to reopen or focus the workspace. See
[Window Lifecycle](Window-Lifecycle) for native verification results and scope.

The historical October 7 readback confirmed the signed universal **1.7.0 (17)**
finish-stage repair installed and launched on the host. Native About readback
confirmed the version and build, and its executable matched the verified signed
build. Source publication, host
installation, and public binary distribution remain separate actions. No
public 1.7.1 binary distribution is asserted here.

An earlier candidate run retained a strict
Release decoded H.264 parity failure whose cause remains unknown; the source
retains the open incident and runtime source-identity
gate. Earlier spatial-publication Debug passed 635 tests and Release passed 630, each
with zero failures and six skips; both report no runtime warnings. These passing
runs do not identify or repair the earlier incident. Exact spatial parity and
the isolated 8.91× spatial-stage measurement do not establish whole-movie
performance. See
[Testing and Verification](Testing-and-Verification).

Historical 1.6.0 source was published on `main` at [817f1f2](https://github.com/flynn33/Mirmir/commit/817f1f2f56f5b59a5d36818505c368e12069bf48).
The historical signed 1.5.0 source was published at
[`cc0f9b2e47e212d9a98c7b28dad906ed2ec0e0ea`](https://github.com/flynn33/Mirmir/commit/cc0f9b2e47e212d9a98c7b28dad906ed2ec0e0ea).
The earlier October 7 **1.6.0 (16)** readback and October 6 **1.5.0 (15)**
check remain historical. The finish-stage repair replaced the installed app
with verified **1.7.0 (17)** and preserved the original app/cache backups.
Source publication and binary distribution are separate actions. A historical
1.4.2 build-11 universal Apple Distribution archive is signed and verified, but has not been uploaded or installed. A
historical 1.4.1 build-10 local universal archive is signed
with Apple Distribution and passes strict signature verification, but it has
not been uploaded, notarized,
or installed over `/Applications`. Shipping and distribution remain separate
actions. A historical signed universal Developer ID archive also exists for
version 1.3.0 build 3 and source commit `36b749d`.

## Was the deterministic Metal end-of-job failure fixed?

Yes. Reproduced finish-stage failures were corrected in durable video assembly
and whole-asset migration. The complete saved job finalized and independently
passed checks for 148,176 video frames, both audio tracks, their Stereo labels,
all 14 chapters, exact stored timing, and complete decoded audio. The historical
queue entry remains contained; the recovered destination movie is separately
verified. Recovery reused completed GPU frames, so a fresh full GPU render was
not repeated. See [Deterministic Finalization Repair](Deterministic-Finalization-Repair).

## Have the 5% quality and 20% processing-time targets passed?

Yes, for the revised headless XCTest frame-simulator M7 contract. The run for
source commit
`ce780af87107d90142d860f328dca4a72fea3047` selected `candidate_v4`. It
recorded a quality index of 122.792052 with a paired 95% lower bound of
122.312761, plus total/median/p95 processing-time ratios of
0.025213/0.026859/0.030117 and a 97.478689% total processing-time reduction.
Those results clear the 105 quality minimum and 0.80 timing maximum. The
manifest seals 1,372 artifacts. See the
[full evidence](https://github.com/flynn33/Mirmir/tree/ced723ef7f2304083356d41e14b3cd58d89f55d9/docs/v4/evidence/m7-simulation-selection-2026-09-21).

This proves the simulator comparison only; no physical-hardware,
notarization, shipping, distribution, or public-release claim follows.

## Are the deterministic routes still previews?

No. Version 1.3.0 replaced the P05 CPU reference and Metal preview routes with
P06 deterministic CPU and Metal routes. Both consume the same canonical
fixed-point semantic plan. The completed M7 decision selected the
`candidate_v4` simulator policy; physical-device parity is outside that
qualification scope.

## Does Mirmir silently fall back?

No. An explicit method remains explicit. If it is unavailable or fails, the
job reports that condition under the same identity.

## Does Automatic include deterministic or Smooth Motion routes?

Automatic never chooses Smooth Motion. For opaque sources it considers the
fixed order of spatial-only Apple backends. For alpha-bearing sources, where
those opaque routes cannot preserve alpha, Automatic tries Deterministic —
Metal Accelerated and then Deterministic — CPU Reference. Once a route is
selected, a later preparation or processing failure stops the job instead of
silently choosing another route.

## Does version 1.4.0 include a deterministic resource slider?

No. Deterministic resource allocation is not part of version 1.4.0 because it
is a post-first-release target. Apple-native scheduling remains
framework-controlled.

## Does first release adapt unsupported VideoToolbox geometry automatically?

No. Version 1.4.0 reports the selected method as unavailable when the Mac
rejects the exact geometry. It does not silently substitute another backend.
Automatic pre-scale and post-scale geometry adaptation is post-first-release
work.

## Are the Deterministic v4 site-054 and site-057 defects resolved in source?

The shared 1.4.3 source policy returns every exactly representable rational
directly. Only an incommensurate rational may use an independently admitted
adjacent floor or ceiling tick. The Raven Forge fixture binds the site-057
case: its exact 241-frame nominal end is `123392/12288`, while the container
boundary is `123396/12288`; the exact end is accepted without treating the
four-tick difference as adjacent. The durable coordinator separately compares
the encoded primary-video sample inventory with the terminal decoded ordinal,
so accepting the exact timestamp does not accept a missing final sample.

These source and fixture checks do not establish a completed large-media job.
The historical Ferris job had 148,140 committed frames and a 36-frame remainder;
its cached data was removed in the owner-authorized October 1 clear.

## Is the Upscale processing preview the completed split player?

No. Upscale displays one rate-limited sampled processing preview. Compare is a
separate primary destination that opens any two selected movies, or the last
completed job, for synchronized playback, scrubbing, replay, and split review.

## Can I export diagnostics?

Yes. Diagnostics exposes recent events and persistence health. **JSON…** and
**Markdown…** export the persistent journal through the native save panel with
a 256 MiB limit; **App Logs…** exports current-process unified logs with a
64 MiB limit. Development exports keep privacy-permitted local paths and
ordinary forensic error prose while rejecting credential-shaped values,
security bookmarks, and media bytes. See
[Settings and Diagnostics](Settings-and-Diagnostics).

## What changed in 1.5.0 efficiency diagnostics?

Validated diagnostic history is reused while the journal revision is unchanged.
Duplicate checkpoint successes are omitted, and active progress/process records
are sparse. Failures retain detailed context. Summaries split source
authentication, engine processing, and checkpoint time; process CPU uses the
correct Mach units. NV12/P010 validation is cheaper and source hashing avoids
buffer copies, but the full-source read and SHA-256 hash still repeat at each
segment boundary. A restored one-hour full-movie runtime has not been verified.

## What changed in 1.7.0 spatial processing?

Both deterministic routes condition large planes in bounded CPU row stripes.
Workers write disjoint ranges and read their own rows or immutable snapshots
of the original boundary rows. The serial stencil, ties-to-even rounding,
gains, clamps, and output pixels are unchanged; small planes retain serial
execution. At 3840×1632, five alternating pairs after warmup measured an
8.91× stage improvement with 14 workers. Full-movie runtime remains unqualified.
See [Deterministic Spatial Parallelism](Deterministic-Spatial-Parallelism).

## What changed in 1.6.0 motion processing?

Independent blocks share immutable input and run in bounded parallel batches.
Their motion vectors and integer evidence are combined in fixed row-major
order; candidate ties, rounding, and temporal history retain the serial
contract. Scoped user-initiated process activities protect active work from
App Nap while allowing the display to sleep. Pausing or finishing ends the
activity; resume starts a new one. See
[Deterministic Motion Parallelism](Deterministic-Motion-Parallelism) for current
verification and limits. Higher worker counts do not imply proportional
speedup or a prescribed CPU clock.

The same feature update recognizes exact NTSC cadence from narrowly qualified
rounded metadata on short tracks. Strict decoded cadence validation still
rejects nonadjacent timestamps and genuine gaps; the planner correction does
not relax terminal source completeness.

## What media does deterministic v4 handle?

The P06 contract includes opaque NV12 and P010/HDR, progressive and explicitly
identified interlaced video, rational sample-aspect/clean-aperture geometry,
and typed straight or premultiplied alpha with ProRes 4444/4444 XQ delivery.
See [Media Format Support](Media-Format-Support) for exact boundaries.

## Does Mirmir preserve more than the first video and audio track?

The whole-asset planner represents every enabled video and associated media
track with an explicit process, transcode, pass-through, or consent-bound drop
action. Unsupported loss cannot be reported as successful preservation.

## Are jobs durable?

Yes. Requests, plan/runtime identities, bookmarks, attempts, history,
checkpoints, and registered artifacts are persisted. Resume revalidates input
and runtime compatibility; recovery quarantines or reports foreign/corrupt
work rather than adopting it.

## Can I move or clear the workflow cache?

Yes. Settings selects one bookmark-backed cache root and can return to internal
storage. The queue must be empty before changing locations; existing jobs are
never migrated silently. Inactive jobs may be deleted individually or in
finished/unfinished groups, while active jobs reject deletion. Clear Cache
removes only inactive durable jobs and Mirmir-owned working artifacts, never a
completed destination movie. See [Cache Management](Cache-Management).

## Does Mirmir upload telemetry or media?

Normal processing is local. Dashboard statistics describe local process and
route state. Apple-managed model acquisition for eligible VideoToolbox routes
is a platform operation, not a Mirmir media upload.
