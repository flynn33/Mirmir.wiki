# Frequently Asked Questions

## Is version 1.3.4 publicly released?

No release or publication is asserted here. The current source identity is
1.3.4 build 8. A historical signed universal Developer ID archive for version
1.3.0 build 3 and source commit `36b749d` is prepared and audited.
Notarization, shipping, and distribution are outside the completed M7 scope and
remain separate owner decisions.

## Have the 5% quality and 20% processing-time targets passed?

Yes, for the revised headless XCTest frame-simulator M7 contract. The run for
source commit
`ce780af87107d90142d860f328dca4a72fea3047` selected `candidate_v4`. It
recorded a quality index of 122.792052 with a paired 95% lower bound of
122.312761, plus total/median/p95 processing-time ratios of
0.025213/0.026859/0.030117 and a 97.478689% total processing-time reduction.
Those results clear the 105 quality minimum and 0.80 timing maximum. The
manifest seals 1,372 artifacts. See the
[full evidence](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/m7-simulation-selection-2026-09-21).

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

## Does version 1.3.4 include a deterministic resource slider?

No. Deterministic resource allocation is not part of version 1.3.4 because it
is a post-first-release target. Apple-native scheduling remains
framework-controlled.

## Does first release adapt unsupported VideoToolbox geometry automatically?

No. Version 1.3.4 reports the selected method as unavailable when the Mac
rejects the exact geometry. It does not silently substitute another backend.
Automatic pre-scale and post-scale geometry adaptation is post-first-release
work.

## Is the Deterministic v4 error-16 defect resolved?

Yes. The planner now uses exact `1001/24000` cadence for 24000/1001 sources,
the legal 90 kHz timestamp lattice is accepted without adjacent-tick slack,
and a production run passed the timing path that previously failed through
frame 8,760. That run then stopped under ENOSPC. Further testing on large media
files remains extended qualification; the full Ferris movie did not complete.

## Is the Upscale processing preview the completed split player?

No. Upscale displays one rate-limited sampled processing preview. Compare is a
separate primary destination that opens any two selected movies, or the last
completed job, for synchronized playback, scrubbing, replay, and split review.

## Can I export diagnostics?

Yes. Diagnostics exposes recent privacy-filtered events and persistence health
and exports JSON or Markdown through the native save panel. Paths, localized
error prose, credentials, and media content are not part of the diagnostic
contract. See [Settings and Diagnostics](Settings-and-Diagnostics).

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

## Does Mirmir upload telemetry or media?

Normal processing is local. Dashboard statistics describe local process and
route state. Apple-managed model acquisition for eligible VideoToolbox routes
is a platform operation, not a Mirmir media upload.
