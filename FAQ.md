# Frequently Asked Questions

## Is version 1.3.0 publicly released?

No release or publication is asserted here. A signed universal Developer ID
archive for build 3 and source commit `36b749d` is prepared and audited.
Notarization and distribution are owner-deferred.

## Have the 5% quality and 20% processing-time targets passed?

Not for the final frozen candidate. Those are release gates and must be proved
from the same candidate, locked corpus, toolchain, hardware/software image,
and sealed evidence set. Source-level tests and earlier measurements do not
close those gates.

## Are the deterministic routes still previews?

No. Version 1.3.0 replaced the P05 CPU reference and Metal preview routes with
P06 deterministic CPU and Metal routes. Both consume the same canonical
fixed-point semantic plan. The final candidate-bound parity lane remains part
of M7 qualification.

## Does Mirmir silently fall back?

No. An explicit method remains explicit. If it is unavailable or fails, the
job reports that condition under the same identity.

## Does Automatic include deterministic or Smooth Motion routes?

No. Automatic considers a fixed order of spatial-only Apple backends. It does
not choose either deterministic route or Smooth Motion.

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
