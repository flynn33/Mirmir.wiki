# Getting Started

Mirmir 1.3.3 requires macOS 15.4 or later. A Metal-capable Mac is required for
GPU-backed routes. VideoToolbox enhancement routes require macOS 26 or later
and may require an Apple-managed model download.

## Build from source

Install Xcode 26 or later, clone the repository, and open
`Mirmir.xcodeproj`. Select the `Mirmir` scheme and run it, or use:

```bash
./script/build_and_run.sh
```

For a non-launching build:

```bash
xcodebuild \
  -project Mirmir.xcodeproj \
  -scheme Mirmir \
  -configuration Debug \
  -destination 'platform=macOS' \
  build
```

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
6. Start the job. You may pause at a supported segment boundary, resume from a
   verified checkpoint, or cancel.
7. Open the result only after Mirmir reports completion. Completion means the
   output passed semantic validation and was atomically published.

## Important limits

- Deterministic targets are bounded to 32,768 samples per axis.
- Unknown or contradictory range, transfer, field, alpha, or pixel-layout
  declarations fail closed.
- Packed-alpha interlaced normalization is outside the admitted contract.
- Apple-native routes have their own narrower requirements and do not inherit
  deterministic P06 format support.
- Smooth Motion availability uses VideoToolbox processor limits for source
  geometry; it is unrelated to connected-display resolution.
- The resource-allocation control is deferred and is not included.

See [Media Format Support](Media-Format-Support) and
[Backend Catalog and Selection](Backend-Catalog-and-Selection) before choosing
a production route.
