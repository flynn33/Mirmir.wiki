# Remaining shipment requirements

**Shipment qualification is blocked** by required capacity/hardware and unresolved admission/incident evidence. Version 1.7.2 (20) remains buildable; no release approval is claimed. [Handoff and exact gates](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/QUALIFICATION_HANDOFF.md).

Candidate **1.7.2 (20)** is buildable, but required acceptance remains open.
Production source is `6c4aa50d`, runtime `5d85865a`; historical results retain
their own source identities. This is a list of missing evidence and unresolved
failures, not a count of diagnosed application bugs.

| Requirement | Observed state and next decisive evidence |
| --- | --- |
| Physical test startup and integrated case closure | All original 1,223 cases are accounted for: 1,197 pass, 18 skip, eight image-mount failures. The exact eight pass separately in the qualified guest. Later physical startup stalls in native filesystem calls before the runner connects; one sample stops before app code. One original HFS case also fails mount admission outside MirmirApp; the supported-tool alternative has not produced a qualified mount. [Native fixture control](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/native-filesystem-admission-6c4-76/REPORT.md). Preserve those failures and identify the external boundary before changing app behavior. [Coverage](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-case-coverage-6c4-66/REPORT.md), [startup](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/native-startup-observer-69/REPORT.md). |
| Required opt-ins | The 18 skips remain listed, with required cases unfinished. The Metal8K frame/allocation assertions and three coupled cases now pass physically through the strictly verified native XCTest runner. Original application-host startup and native Contacts4097 diagnostics remain open. [Physical execution](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/physical-metal8k-native-6c4-75/REPORT.md). [Exact list](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-case-coverage-6c4-66/skipped-cases.json), [8K boundary](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/metal8k-guest-and-startup-6c4-68/REPORT.md). |
| Current-source UHD and resources | The 129,600-frame current-source run has not executed. Its 846,773,024,148-byte capacity floor remains unchanged; observed DockCase free space is approximately 164 GiB. The preceding a7 default Release 213,617-frame 4× movie/recovery and older UHD pass retain their own source boundaries. Preserve originals and do not lower the floor to force admission. |
| Minimum OS and physical Intel | The prepared 15.4 guest has not executed the current matrix; its existing 352 GiB setup capacity guard remains unmet. Physical Intel GPU evidence is unavailable. Rosetta and the 26.0 guest do not substitute for either requirement. |
| Strict default Release performance | The calibration repair passes unchanged numerical optimized-development bounds, but the exact default shipping performance producer remains unqualified. Legacy observer/path assumptions and permissions remain recorded. No additional private debugger argument-projection attempts are planned. [Calibration](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/calibration-reuse-6c4-58/REPORT.md). |
| Customer error 11 and original failed lineage | Actual customer build, domain, operation, underlying error and source remain unbound. Numeric 11, a private QA crash or an older fixed fractional-width failure cannot close this incident. The exact historical audio replay artifact is also still missing; equivalent fixtures are separate evidence. |

Current Apple quality tests and complete readback of 483 output frames pass;
the ready-model guest refusal and platform scopes remain separate.
[Current media readback](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/evidence/current-quality-readback-6c4-65/REPORT.md).
No required failure or skipped acceptance case is reclassified as an allowed
product limitation. Continue from the [requirements ledger](https://github.com/flynn33/Mirmir/blob/hrafen/export-readiness/docs/stabilization/requirements.json)
and exact observations. Notarization, App Store Connect and release remain Jim's
operations. No launch date is supported by the outstanding evidence.
