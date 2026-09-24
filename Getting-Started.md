# Getting Started

Mirmir 1.4.0 requires macOS 15.4 or later. A Metal-capable Mac is required for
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
3. For a deterministic job, choose the future-job resource level in Settings:
   Efficient, Balanced, High, or Maximum. The app may clamp it for processor,
   memory, Metal, or thermal safety. Apple routes are framework-scheduled.
4. Set integral target dimensions. Deterministic v4 upscales only; neither axis
   may be smaller than its source raster.
5. Choose a backend deliberately. Read any unavailable or model-download
   reason rather than assuming every method supports the same media.
6. Select an output codec and destination. Existing files require explicit
   replacement consent.
7. Start the job. The split view displays bounded matched production-frame
   samples as they become available; it is a live sampled view, not continuous
   playback. You may pause at a supported segment boundary, resume from a
   verified checkpoint, or cancel.
8. Open the result only after Mirmir reports completion. Completion means the
   output passed semantic validation and was atomically published. The split
   view then provides synchronized source/output playback and scrubbing.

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
for resource-level and diagnostic-export behavior.
