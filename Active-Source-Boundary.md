# Active Source Boundary

The running product is defined by `Mirmir.xcodeproj`, its `Mirmir` target,
the resources copied into that target, and the code reached by the shared
`Mirmir` scheme. A tracked file is not product evidence unless the project
includes it or a compiled source reaches it.

## Version 1.4.2 boundary

The active project includes the v4 application bootstrap, deterministic CPU
and Metal engine, P06 runtime loader and bundled assets, media/track planning,
AVFoundation migration and assembly, durable queue and recovery workflow,
semantic output verification, separate Upscale and Compare surfaces,
persistent diagnostic export, selectable durable-cache storage, inactive-job
deletion, owned cache cleanup, and supporting Apple-native adapters.

Important current settings are:

- canonical `VERSION` 1.4.2 and `BUILD_NUMBER` 11, synchronized with the Xcode
  marketing and current-project versions;
- macOS deployment target 15.4;
- application bundle identifier `com.mirmir.app`;
- App Sandbox and Hardened Runtime;
- user-selected file read/write access;
- Debug and Release configurations for the app and `MirmirTests`; the shared
  `Mirmir` scheme covers the app and unit-test target. There is no separate UI
  test target in the current project.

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

The current source checkpoint is recorded in
[Versioning and Release Workflow](Versioning-and-Release-Workflow). Its source
and test corrections are newer than the sealed M7 evidence commit, but do not
alter that evidence's candidate ranking or measured thresholds. Version 1.4.1
adds shared exact/admitted source-clock conversion. Historical Ferris evidence
recorded 148,140 committed frames and a 36-frame terminal remainder before
the owner-authorized October 1 cache clear. It is not completion evidence.
Version 1.4.2 repairs cache-confirmation actions without changing that engine
or its qualified simulator selection.

## Published source boundary

- [Xcode project](https://github.com/flynn33/Mirmir/blob/main/Mirmir.xcodeproj/project.pbxproj)
- [Application source](https://github.com/flynn33/Mirmir/tree/main/Mirmir)
- [Tests](https://github.com/flynn33/Mirmir/tree/main/MirmirTests)
- [Qualification contracts](https://github.com/flynn33/Mirmir/tree/main/docs/v4)
- [Completed M7 evidence](https://github.com/flynn33/Mirmir/tree/main/docs/v4/evidence/m7-simulation-selection-2026-09-21)
