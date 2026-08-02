# Active Source Boundary

Mirmir's active architecture is the source and resource graph in `Mirmir.xcodeproj`. The repository also retains substantial remediation history, experimental implementations, and a legacy project reference. Those files are useful evidence, but they are not part of the running product unless the active target includes them.

This page prevents a common documentation error: inferring product behavior from every Swift file found on disk.

## Compiled product boundary

```mermaid
flowchart TB
  P["Mirmir.xcodeproj"] --> A["Mirmir app target<br/>69 source entries"]
  P --> T["MirmirTests target<br/>9 source entries"]
  T -->|"test-host dependency"| A
  A --> C["Curated product sources<br/>App · Domain · MediaIO · Upscaling · Platform"]
  A --> E["27 active files under Mirmir/Modules<br/>Theme + 23 ASH + 3 MetalRendering"]
  A --> R["Active resources<br/>Assets.xcassets + ASH-Model-LICENSE.txt"]
  H["260 other tracked Mirmir/Modules files"] -. "excluded from target" .-> A
  L[".codex/Mirmir.legacy.xcodeproj"] -. "ignored, non-active reference" .-> P
```

The current target inventory is:

| Boundary | Active count | Meaning |
| --- | ---: | --- |
| Mirmir app source build phase | 69 | Every Swift/Metal source compiled into the app. |
| MirmirTests source build phase | 9 | Test sources compiled into the test bundle. |
| Active files below `Mirmir/Modules` | 27 | One theme file, 23 ASH files, and three Metal rendering files. |
| Other tracked files below `Mirmir/Modules` | 260 | Retained on disk but absent from the active app source phase. |
| App resources | 2 entries | `Assets.xcassets` and `ASH-Model-LICENSE.txt`. |

The test target depends on the app target. Its resources phase is empty. The shared `Mirmir` scheme builds the app, runs `MirmirTests`, and uses the app for Run, Profile, Analyze, and Archive actions.

## What is active

The curated product sources outside `Mirmir/Modules` implement the application entry, workspace, domain, media I/O, active backend adapters, platform access, and support utilities. The active groups are visible directly in the Xcode project's main group and source build phase.

### Active `Mirmir/Modules` subset

The 27 module files are deliberately narrow:

| Area | Count | Active responsibility |
| --- | ---: | --- |
| `Modules/UI/Theme` | 1 | Shared Mirmir visual theme. |
| `Modules/UpscalerEngine/ASH` | 23 | CPU reference pipeline, NV12 codec, ASH spatial analysis/dispatch/reconstruction types, P05 development runtime, Metal runtime support, and active Metal kernels. |
| `Modules/MetalRendering` | 3 | Rendering-service abstraction, default implementation, and command-buffer completion bridge. |

The ASH subset comprises the active CPU and Metal implementation dependencies—not the entire historical upscaler tree. The project group explicitly enumerates these files. The Metal subset similarly excludes the older module wrapper that is not in the source build phase.

## What is not active

The following retained areas must not be documented as running services merely because their files exist:

- [Mirmir/Runtime](https://github.com/flynn33/Mirmir/tree/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Runtime).
- [Mirmir/Modules/Diagnostics](https://github.com/flynn33/Mirmir/tree/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Modules/Diagnostics).
- [Mirmir/Modules/MediaPipeline](https://github.com/flynn33/Mirmir/tree/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Modules/MediaPipeline).
- [Mirmir/Modules/ModelAssets](https://github.com/flynn33/Mirmir/tree/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Modules/ModelAssets).
- [Mirmir/Modules/Release](https://github.com/flynn33/Mirmir/tree/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Modules/Release).
- [Mirmir/Modules/Telemetry](https://github.com/flynn33/Mirmir/tree/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Modules/Telemetry).
- Older `Mirmir/Modules/UI/**` implementations other than the active theme.
- Older Apple R01/R03–R13 infrastructure and most of `Modules/UpscalerEngine/**` outside the explicitly extracted ASH group.
- Former application roots, bootstrap objects, deployment-mode switches, developer/production roots, and module registries that are not listed in the current build phase.

Their types do not create background services, persistence, alternate UI roots, media history, release enforcement, telemetry upload, or fallback processing in the active application.

### Legacy Xcode project

`.codex/Mirmir.legacy.xcodeproj` is an ignored, non-active reference. It is not a secondary build target, dependency, workspace member, or source of build settings for the current app. Documentation may cite it only as remediation evidence.

### Retained resources

Files below `Mirmir/Resources/ASH` are present on disk but are not in the app resources phase. Current deterministic CPU constants are compiled Swift. The active deterministic Metal preview serializes checked-in P05 definitions into its existing ABI in memory during preparation. Therefore:

- Do not instruct users to install or copy external ASH runtime files.
- Do not say the whole ASH resource directory ships in the app.
- Do not interpret an old resource manifest as a current release lock.

The only legal resource bundled by the target is `Mirmir/Resources/Legal/ASH-Model-LICENSE.txt`.

## Why the boundary is intentionally narrow

The recovery instructions explicitly rejected repairing the old Xcode UUID graph in place. Their strategy was to construct a clean project, keep legacy material outside the active target, and admit only code that could be tied to the stated product mission and current SDK behavior.

The instruction package also defines an authority order: inspected source, actual SDK surface, runtime behavior, and tests outrank aspirational planning text. That rule remains useful. A historical design document can explain intent, but it cannot make an excluded file execute or make an unavailable API exist.

For wiki maintenance, use this evidence order:

1. Active Xcode source/resource build phases and build settings.
2. Active source code and tests.
3. Current `README.md`, `PRODUCT_SUPPORT.md`, `CHANGELOG.md`, and `VERSION`.
4. Observed build/runtime behavior.
5. Remediation instructions and excluded files as historical context only.

If two sources disagree, document the active implementation and separately note the historical or marketing discrepancy.

## Build and product settings

The active project contains two native targets: `Mirmir` and `MirmirTests`. Significant current build settings include:

- macOS deployment target 15.4.
- App Sandbox enabled.
- Hardened runtime enabled.
- User-selected file read/write entitlement.
- Explicit `Info.plist` and entitlements files.
- Bundle identifier `com.mirmir.app`.
- Swift language mode 5 with targeted strict-concurrency checking.
- Metal fast math disabled in project Debug and Release configurations.
- Marketing version synchronized from the repository version workflow.

Some backends require newer runtime APIs even though the application itself supports macOS 15.4. In particular, the current VideoToolbox super-resolution and interpolation adapters require macOS 26. This is a runtime availability distinction, not a change to the app deployment target.

## Documentation admission checklist

Before describing a component as part of Mirmir, verify all applicable items:

- Is the source in the `Mirmir` target's Sources build phase?
- Is a referenced asset in the Resources build phase?
- Does the current source instantiate or call it?
- Does its behavior agree with the active protocol and domain contracts?
- Is the necessary SDK symbol available under the deployed OS guards?
- Is there a test or current support statement for the claimed behavior?
- Would the claim accidentally imply persistence, networking, fallback, release locking, or format support that the active code does not provide?

For proposed future work, label it explicitly as proposed and keep it separate from the current-product description.

## Known documentation traps

### Persistent library or queue

The workspace includes Library and Queue destinations, but their active copy states that they represent one active source and one bounded live job. Excluded R13 persistence code does not turn them into stored histories.

### Cross-frame deterministic history

Some product-facing copy uses temporal language. The current CPU reference calls the ASH analysis path with `history: nil` and `temporalEvidence: nil`; its observed analysis is frame-local. Sequential frame processing is not proof of temporal state.

### Deterministic release lock

The Metal runtime uses deterministic in-memory P05 development input, and its explicit status is `development_only_not_release_locked`. Tests support bounded preview repeatability, not release certification.

### Apple methods as ASH stages

VideoToolbox, MetalFX, MPS, Core Image, vImage, and pixel-transfer adapters are independent backend choices. They share orchestration and media contracts with ASH, but their processing algorithms are Apple framework behavior.

### General licensing

The repository does not currently contain a general root `LICENSE`, `PRIVACY`, `SECURITY`, or `NOTICE` document. The bundled ASH license has use restrictions. Avoid calling the entire repository generally open source or implying unrestricted commercial use.

## Source map

- [Mirmir.xcodeproj/project.pbxproj](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir.xcodeproj/project.pbxproj), groups at lines 225–425.
- [Mirmir.xcodeproj/project.pbxproj](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir.xcodeproj/project.pbxproj), targets at lines 429–505.
- [Mirmir.xcodeproj/project.pbxproj](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir.xcodeproj/project.pbxproj), resources at lines 508–525.
- [Mirmir.xcodeproj/project.pbxproj](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir.xcodeproj/project.pbxproj), app sources at lines 527–603.
- [Mirmir.xcodeproj/project.pbxproj](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir.xcodeproj/project.pbxproj), test sources/dependency at lines 604–628.
- [Mirmir.xcodeproj/project.pbxproj](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir.xcodeproj/project.pbxproj), build settings at lines 631–763.
- [Mirmir.xcodeproj/xcshareddata/xcschemes/Mirmir.xcscheme](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir.xcodeproj/xcshareddata/xcschemes/Mirmir.xcscheme), lines 3–38.
- [.gitignore](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/.gitignore), line 27.

The local remediation instruction package informed the reconstruction history but is not checked into the repository and is therefore not a stable wiki citation. The active project, source, tests, and repository documentation listed above remain the reproducible authority.

Next: [Architecture Overview](Architecture-Overview) · [Backend Catalog and Selection](Backend-Catalog-and-Selection) · [Testing and Verification](Testing-and-Verification)
