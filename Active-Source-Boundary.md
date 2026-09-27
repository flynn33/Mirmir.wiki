# Active Source Boundary

The running product is defined by `Mirmir.xcodeproj`, its `Mirmir` target,
the resources copied into that target, and the code reached by the shared
`Mirmir` scheme. A tracked file is not product evidence unless the project
includes it or a compiled source reaches it.

## Version 1.3.3 boundary

The active project includes the v4 application bootstrap, deterministic CPU
and Metal engine, P06 runtime loader and bundled assets, media/track planning,
AVFoundation migration and assembly, durable queue and recovery workflow,
semantic output verification, and supporting Apple-native adapters.

Important current settings are:

- canonical `VERSION` 1.3.3 and `BUILD_NUMBER` 7, synchronized with the Xcode
  marketing and current-project versions;
- macOS deployment target 15.4;
- application bundle identifier `com.mirmir.app`;
- App Sandbox and Hardened Runtime;
- user-selected file read/write access;
- Debug and Release targets for the app and `MirmirTests`.

## Evidence order

When documentation disagrees, evaluate it in this order:

1. active Xcode build phases, build settings, and bundled resources;
2. compiled source and tests;
3. the current `PRODUCT_SUPPORT.md`, `README.md`, `CHANGELOG.md`, `VERSION`,
   and `BUILD_NUMBER`;
4. observed runtime behavior and candidate-bound evidence;
5. planning or historical material.

The v4 roadmap marks M0–M7 complete. M7 was closed by the sealed
headless XCTest frame-simulator five-candidate comparison for source commit
`ce780af87107d90142d860f328dca4a72fea3047`, which selected `candidate_v4`.
That result is bounded to the simulator contract and must not be expanded into
a physical-device, notarization, shipping, distribution, or public-release
claim.

Version 1.3.3 starts from source checkpoint
`5addbee99674c08869ab010dec3d4c6988c40549` and adds the qualified hard-link
source admission and Smooth Motion source-geometry preflight. These corrections
are newer than the sealed M7 evidence commit but do not alter its candidate
ranking or measured thresholds. Build 7 additionally preserves every source
audio track when requested, accepts legal 90 kHz NTSC timestamp quantization,
and gives every error-16 timing throw a stable site identifier. The original
1:43 beta asset has not been rerun, so its reported failure remains open. The
resource-allocation control is deferred.

## Stable source snapshot

- [Xcode project](https://github.com/flynn33/Mirmir/blob/main/Mirmir.xcodeproj/project.pbxproj)
- [Application source](https://github.com/flynn33/Mirmir/tree/main/Mirmir)
- [Tests](https://github.com/flynn33/Mirmir/tree/main/MirmirTests)
- [Qualification contracts](https://github.com/flynn33/Mirmir/tree/main/docs/v4)
- [Completed M7 evidence](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/m7-simulation-selection-2026-09-21)
