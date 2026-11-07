# Getting Started

The Apple silicon-only stabilization candidate is **Mirmir 1.7.2 (21)**; release acceptance
is unfinished. Mirmir requires macOS 15.4 or later. A Metal-capable Mac is required for
GPU-backed routes. VideoToolbox enhancement routes require macOS 26 or later
and may require an Apple-managed model download.

## Build from source

The current candidate is verified with Xcode 27. Clone or download the repository
and open `Mirmir.xcodeproj`. The project includes its deterministic runtime assets
and FFmpeg 8.1.3 libraries, matching headers, source archive, recipes and notices;
normal project builds do not require a dependency download or package manager.
The current Xcode project selects arm64 for Debug, Release and Archive. Fresh GitHub source `37971d08c` verifies all 14,639 files/modes and builds default Apple silicon Release **1.7.2 (21)** in 104.49 seconds with zero compiler warnings/errors. Dependencies are contained and development observers are excluded. Shipment acceptance remains unfinished.

Select the `Mirmir` scheme and run it, or use:

```bash
./script/build_and_run.sh
```

For a non-launching Apple silicon Release build using the bundled dependencies:

```bash
xcodebuild \
  -project Mirmir.xcodeproj \
  -scheme Mirmir \
  -configuration Release \
  -destination 'generic/platform=macOS' \
  -disableAutomaticPackageResolution \
  -skipPackageUpdates \
  CODE_SIGNING_ALLOWED=NO \
  build
```

This command checks buildability with signing disabled. Select your development
team and use the appropriate signing configuration for a signed application.
A successful build does not complete the remaining [acceptance checks](Testing-and-Verification).

## Process media

1. Choose a local source and allow sandbox access.
2. Review the probed raster, timing, color, field, alpha, geometry, and track
   facts.
3. Set integral target dimensions. Deterministic v4 upscales only; neither axis
   may be smaller than its source raster.
4. Choose a backend deliberately. Read any unavailable or model-download
   reason rather than assuming every method supports the same media.
5. Select an output codec and destination. Existing files require explicit
   replacement consent.
6. Start the job. Upscale displays one sampled processing preview as frames
   become available; it is not the completed split player. You may pause at a
   supported segment boundary, resume from a
   verified checkpoint, or cancel.
7. Open the result only after Mirmir reports completion. Completion means the
   output passed semantic validation and was atomically published. Use Compare
   to select the original and upscaled movies for synchronized playback and
   split review.

## Important limits

- Deterministic targets are bounded to 32,768 samples per axis.
- Unknown or contradictory range, transfer, field, alpha, or pixel-layout
  declarations fail closed.
- Packed-alpha interlaced normalization is outside the admitted contract.
- Apple-native routes have their own narrower requirements and do not inherit
  deterministic P06 format support.

See [Media Format Support](Media-Format-Support) and
[Backend Catalog and Selection](Backend-Catalog-and-Selection) before choosing
a production route. See [Settings and Diagnostics](Settings-and-Diagnostics)
for diagnostic-export behavior, and [Cache Management](Cache-Management) for
cache-location selection and safe job/cache deletion.
