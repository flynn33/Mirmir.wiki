# Release gaps


Candidate **1.7.2 (21)** is Apple silicon only; required acceptance remains open.
Production source is `b1a6a694`, runtime `3533f854`; historical results retain
their own source identities. This is a list of missing evidence and unresolved
failures, not a count of diagnosed application bugs.

| Requirement | Observed state and next decisive evidence |
| --- | --- |
| Physical test startup and integrated case closure | All original 1,223 cases are accounted for: 1,197 pass, 18 skip, eight image-mount failures. The exact eight pass separately in the qualified guest. Later physical startup stalls in native filesystem calls before the runner connects; one sample stops before app code. One original HFS case also fails mount admission outside MirmirApp; the supported-tool alternative has not produced a qualified mount. [Native fixture control](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/native-filesystem-admission-6c4-76/REPORT.md). Preserve those failures and identify the external boundary before changing app behavior. [Coverage](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-case-coverage-6c4-66/REPORT.md), [startup](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/native-startup-observer-69/REPORT.md). |
| Required opt-ins | The 18 skips remain listed, with required cases unfinished. The Metal8K frame/allocation assertions and three coupled cases now pass physically through the strictly verified native XCTest runner. Original application-host startup and native Contacts4097 diagnostics remain open. [Physical execution](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/physical-metal8k-native-6c4-75/REPORT.md). [Exact list](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-case-coverage-6c4-66/skipped-cases.json), [8K boundary](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/metal8k-guest-and-startup-6c4-68/REPORT.md). |
| Current-source UHD and resources | The current default Release 129,600-frame job is running: frozen raw progress records 480 video frames/eight segments, with final native/independent movie checks and closed-store authentication pending. The new versioned capture workflow keeps one original image and a shared-block verification clone; its explicit storage guards and historical three-copy plan remain separate. The original job is preserved. No whole UHD or shipment pass is claimed. [Current run](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-uhd-build21-running-85/REPORT.md). |
| Platform qualification boundaries | The selected six-case current default Release macOS15.4 matrix now passes:576 output frames, complete native/independent preservation and native copied-seal authentication. Broader integrated-suite/required-opt-in evidence retains its own source/hardware boundaries; virtual GPU results do not certify physical GPU behavior. Intel/Rosetta remains removed by owner instruction. [Minimum-OS proof](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/minimum-arm64-build21-82/REPORT.md). |
| Strict default Release performance | The calibration repair passes unchanged numerical optimized-development bounds, but the exact default shipping performance producer remains unqualified. Legacy observer/path assumptions and permissions remain recorded. No additional private debugger argument-projection attempts are planned. [Calibration](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/calibration-reuse-6c4-58/REPORT.md). |
| Customer error 11 and original failed lineage | Actual customer build, domain, operation, underlying error and source remain unbound. Numeric 11, a private QA crash or an older fixed fractional-width failure cannot close this incident. The exact historical audio replay artifact is also still missing; equivalent fixtures are separate evidence. |

Current Apple quality tests and complete readback of 483 output frames pass;
the ready-model guest refusal and platform scopes remain separate.
[Current media readback](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-quality-readback-6c4-65/REPORT.md).
No required failure or skipped acceptance case is reclassified as an allowed
product limitation. Continue from the [requirements ledger](requirements.json)
and exact observations. Notarization, App Store Connect and release remain Jim's
operations. No launch date is supported by the outstanding evidence.
