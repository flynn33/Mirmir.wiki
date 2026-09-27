# Frequently Asked Questions

## Is version 1.3.3 publicly released?

No release or publication is asserted here. The current source identity is
1.3.3 build 7. A historical signed universal Developer ID archive for version
1.3.0 build 3 and source commit `36b749d` is prepared and audited.
A local build 7 TestFlight handoff archive also exists on the owner's Desktop
and is excluded from Git. It has not been uploaded. Notarization, shipping, and
distribution are outside the completed M7 scope and remain separate owner
decisions.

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

No. Automatic considers a fixed order of spatial-only Apple backends. It does
not choose either deterministic route or Smooth Motion.

For opaque H.264 input, Automatic does not select deterministic v4.

## Is Smooth Motion's geometry limit a display limit?

No. Mirmir queries VideoToolbox for the 2× frame-interpolation processor's
maximum source-frame dimension and pixel count. Those limits are independent
of the connected display's resolution.

## What media does deterministic v4 handle?

The P06 contract includes opaque NV12 and P010/HDR, progressive and explicitly
identified interlaced video, rational sample-aspect/clean-aperture geometry,
and typed straight or premultiplied alpha with ProRes 4444/4444 XQ delivery.
See [Media Format Support](Media-Format-Support) for exact boundaries.

## Does Mirmir preserve more than the first video and audio track?

The whole-asset planner represents every enabled video and associated media
track with an explicit process, transcode, pass-through, or consent-bound drop
action. When audio preservation is enabled, every source audio track receives
a non-drop action in conventional and Deterministic v4 jobs. Output validation
checks audio identity-bearing topology, not only track count. Unsupported loss
cannot be reported as successful preservation.

## Is the original 1:43 Deterministic v4 beta failure fixed?

It is not verified closed. Build 7 accepts legal 90 kHz NTSC quantization and
adds a stable site identifier to every error-16 timing throw, but the original
asset has not been rerun. A long-lattice regression does not substitute for
that reproduction.

## Are jobs durable?

Yes. Requests, plan/runtime identities, bookmarks, attempts, history,
checkpoints, and registered artifacts are persisted. Resume revalidates input
and runtime compatibility; recovery quarantines or reports foreign/corrupt
work rather than adopting it.

## Does Mirmir upload telemetry or media?

Normal processing is local. Dashboard statistics describe local process and
route state. Apple-managed model acquisition for eligible VideoToolbox routes
is a platform operation, not a Mirmir media upload.
