# Legal, Licensing, and Notices

Mirmir includes separately governed deterministic ASH model material. The
required license is bundled at:

```text
Mirmir/Resources/Legal/ASH-Model-LICENSE.txt
```

That notice must remain in application archives and distributions containing
the ASH material. Removing or replacing it is not a valid packaging step.

## Bundled FFmpeg component

The current 1.7.2 (20) project links and embeds FFmpeg **8.1.3** for ordinary
software input decoding. Matching universal arm64/x86_64 libraries and headers
are under `Vendor/FFmpeg/strict-scalar-8.1.3/`. The corresponding unmodified
upstream source archive, detached signature/public key, source verification,
configuration, build recipes and license texts are included in
`Mirmir/Resources/Legal/FFmpeg/`, which the Xcode project copies as a resource.
Normal project builds use the contained libraries without downloading dependencies.

This strict scalar configuration is **LGPL 2.1 or later**. GPL, version-3-only
and nonfree components, assembly, network protocols, hardware acceleration,
encoders, muxers, devices and filters are disabled. Decoder/container availability
and system zlib, bzip2 and iconv linkage are described by the checked-in package.
The bundled license set must remain intact; Mirmir's notices do not replace
third-party licenses or grant media/codec patent rights.

See the [library package](https://github.com/flynn33/Mirmir/blob/main/Vendor/FFmpeg/strict-scalar-8.1.3/README.md)
and [corresponding source and notices](https://github.com/flynn33/Mirmir/blob/main/Mirmir/Resources/Legal/FFmpeg/README.md)
for the exact contained files and offline rebuild command. The rebuild operates
on a new output directory and is separate from normal application builds.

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

Current source version **1.7.2 (20)** remains a local stabilization candidate;
final acceptance, source/wiki publication and fresh GitHub download verification
are pending. Jim handles notarization and Store operations.

The current build, the historical 1.4.2 build-11 and 1.4.1
build-10 Apple Distribution archives, and the historical signed 1.3.0 build 3
archive do not by themselves constitute a public release. The historical Apple
Distribution archives have not been uploaded or installed over
`/Applications`. Distribution is a separate action. M7 is complete under
its headless XCTest frame-simulator scope: source
commit `ce780af87107d90142d860f328dca4a72fea3047` selected `candidate_v4` after
passing the quality and processing-time gates. Physical hardware, notarization,
shipping, and distribution were not required and are not established by that
evidence.

Source: [bundled legal notice](https://github.com/flynn33/Mirmir/blob/ce780af87107d90142d860f328dca4a72fea3047/Mirmir/Resources/Legal/ASH-Model-LICENSE.txt).
