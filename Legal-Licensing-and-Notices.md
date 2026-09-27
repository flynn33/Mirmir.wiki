# Legal, Licensing, and Notices

Mirmir includes separately governed deterministic ASH model material. The
required license is bundled at:

```text
Mirmir/Resources/Legal/ASH-Model-LICENSE.txt
```

That notice must remain in application archives and distributions containing
the ASH material. Removing or replacing it is not a valid packaging step.

## Apple frameworks

Mirmir integrates public macOS frameworks including AVFoundation,
VideoToolbox, Metal, MetalFX, Metal Performance Shaders, Core Image, and
Accelerate/vImage. Availability varies by macOS release, hardware, API
capability, media, and system-managed model state.

Names and trademarks belong to their respective owners. Technical support in
this wiki is a product contract, not a grant of third-party patent, trademark,
codec, media, or redistribution rights.

## Media responsibility

Users are responsible for having permission to read, transform, and distribute
their source and output media. Codec availability and successful local
processing do not establish rights to the underlying content.

## Release status

Current repository version 1.3.3 build 7 and the historical signed 1.3.0 build
3 archive do not by themselves constitute a public release. Notarization,
stapling, and distribution are separate owner decisions. M7 is complete under
its headless XCTest frame-simulator scope: source
commit `ce780af87107d90142d860f328dca4a72fea3047` selected `candidate_v4` after
passing the quality and processing-time gates. Physical hardware, notarization,
shipping, and distribution were not required and are not established by that
evidence.

The local build 7 TestFlight handoff archive is excluded from Git and has not
been uploaded. Its existence does not constitute distribution. The original
1:43 Deterministic v4 error-16 failure also remains open because the beta asset
has not been rerun.

Source: [bundled legal notice](https://github.com/flynn33/Mirmir/blob/ce780af87107d90142d860f328dca4a72fea3047/Mirmir/Resources/Legal/ASH-Model-LICENSE.txt).
