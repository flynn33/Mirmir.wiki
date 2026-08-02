# Media Format Support

Mirmir's format contract has two layers:

1. **Source probing:** AVFoundation must be able to read, play, and decode one enabled video track from a local movie.
2. **Processing compatibility:** the selected method must accept the decoded raster, range, color, scan structure, geometry, and exact output target.

A file can pass probing and still make some or all methods unavailable. Mirmir reports that distinction rather than silently converting unsupported media.

> [!WARNING]
> The active product supports progressive SDR **8-bit NV12** (`420v` video range and, where the method permits, `420f` full range). It does **not** preserve P010/10-bit HDR end to end. HDR media is reported as unavailable; Mirmir does not silently tone-map it to SDR.

## Platform support

| Layer | Requirement |
| --- | --- |
| Mirmir application | macOS 15.4 or later. |
| Build from source | Xcode 26 or later. |
| VideoToolbox Quality, Low Latency, and Smooth Motion adapters | macOS 26 or later plus runtime-reported support. Quality can require an Apple-managed model download. |
| Metal-backed methods | A compatible Metal device; MetalFX additionally requires a MetalFX-capable GPU and its exact color/range bridge contract. |

The deployment target and backend API availability are deliberately different. A Mac can run Mirmir on macOS 15.4 while seeing newer VideoToolbox methods marked unavailable.

## Input acceptance

Mirmir's open panel accepts the macOS movie content type rather than maintaining a hard-coded extension whitelist. Practical input acceptance depends on AVFoundation on the current Mac.

For a source to enter the ready state, it must be:

- a file URL selected through the sandbox;
- unprotected;
- readable and playable;
- decodable by AVFoundation;
- backed by at least one video track;
- configured with exactly one enabled video track; and
- consistent in codec, geometry, and color format descriptions over time.

Container recognition alone is not sufficient. An extension such as `.mov` or `.mp4` does not guarantee that the embedded codec, profile, geometry, or metadata can be decoded and processed.

## Active video-frame contract

| Property | Supported contract | Notes |
| --- | --- | --- |
| Chroma layout | 4:2:0 bi-planar NV12 | Two planes: luma plus interleaved chroma. |
| Bit depth | 8-bit | A reported non-8-bit source is unavailable. P010 is not supported. |
| Range | `420v` video range; `420f` full range where supported | Range must be explicit. MetalFX accepts video-range only in the audited bridge. |
| Dynamic range | Explicit SDR | HDR and unknown dynamic range can make methods unavailable. |
| Scan | Progressive | Interlaced sources require a deinterlace stage that is outside the current product contract. |
| Dimensions | Positive, integral, even encoded source and target | Even dimensions are required by the current 4:2:0 paths. |
| Pixel aspect ratio | Square pixels | Non-square pixels are not currently rescaled. |
| Clean aperture | No explicit clean-aperture rescaling | A declared clean aperture makes current general NV12 adapters unavailable. |
| Alpha | Not supported | Current NV12 output has no alpha plane. |
| Chroma siting | Must be recognized where the method requires it | Deterministic routes are stricter than some general resamplers. |

Backend-specific rules can narrow this table. For example, deterministic ASH accepts exact 2× and 3:2 routes only; VideoToolbox Quality requires an integral uniform scale reported by the current API and limits the source initializer to at most 1920 × 1080; Smooth Motion uses its exact 2× spatial and cadence contract.

See [Backend Catalog and Selection](Backend-Catalog-and-Selection), [Apple-Native Backends](Apple-Native-Backends), [Deterministic ASH CPU Reference](Deterministic-ASH-CPU-Reference), and [Deterministic ASH Metal Preview](Deterministic-ASH-Metal-Preview).

## Output formats

Mirmir writes a QuickTime movie (`.mov`) with one of three video codecs:

| Output selection | AVFoundation codec | Typical consideration |
| --- | --- | --- |
| HEVC | HEVC/H.265 | Default, efficient delivery format when downstream compatibility allows it. |
| H.264 | AVC/H.264 | Broad compatibility, generally larger than HEVC at comparable settings. |
| Apple ProRes 422 | ProRes 422 | Editing-oriented output with substantially larger files. |

The codec picker does not bypass writer capability checks. AVFoundation must accept the selected codec at the exact target dimensions. If it does not, Mirmir reports a writer failure and does not publish a partial result.

## Audio

Audio handling is controlled by **Preserve audio**:

| Source / setting | Result |
| --- | --- |
| Preserve audio off | No audio is written; result reports Not requested. |
| Preserve audio on, no audio track | Video-only output; result reports Absent. |
| Preserve audio on, one compatible track | Compressed samples are passed through; result reports Preserved. |
| Preserve audio on, passthrough unavailable | Mirmir attempts PCM decode and AAC encode using the source channel count and sample rate; result reports Transcoded. |
| Preserve audio on, multiple audio tracks | Job is rejected because current preservation supports one track. |

Alternate audio tracks are not selected or mixed. Subtitles, captions, chapters, timecode, and auxiliary tracks are not copied by the active media session.

## Timing and orientation

Spatial methods retain source presentation timestamps, including variable-rate timing. Frames must still arrive in strictly increasing PTS order. The media writer retains the source preferred transform, so portrait display orientation remains correct while the encoded raster is scaled.

VideoToolbox Smooth Motion is a temporal exception: it synthesizes midpoint frames and produces the disclosed 2× cadence while preserving normal playback duration and audio timing. It is explicit-only and excluded from Automatic.

The completed output is checked for positive duration. The basic active validator also reopens the movie, verifies expected encoded dimensions and requested audio presence, and reads samples from the beginning and tail before publication.

## Color metadata

Under supported 8-bit SDR contracts, Mirmir propagates available:

- color primaries;
- transfer function;
- YCbCr matrix;
- pixel range through the selected NV12 format;
- chroma-location attachments where applicable; and
- the source preferred transform.

Metadata propagation is not a promise of code-value identity. Core Image and MetalFX explicitly perform color conversion/resampling; other methods have their own numerical contracts. The deterministic Metal preview is repeatable within its validated matrix but is not advertised as bit-identical to the CPU reference.

## Unsupported or deliberately refused cases

| Case | Current behavior | Why |
| --- | --- | --- |
| P010, 10-bit, PQ, HLG, or other HDR preservation | Methods report unavailable. | No end-to-end HDR/P010 contract; no silent tone map. |
| Multiple enabled video tracks | Probe fails. | Current job model processes exactly one enabled video track. |
| Interlaced video | Unavailable. | Current product has no admitted deinterlace stage. |
| Non-square pixels | Unavailable. | Current adapters do not rescale pixel aspect ratio. |
| Explicit clean aperture | Unavailable for current NV12 adapters. | Raster scaling does not separately rescale or rewrite the aperture. |
| Alpha video | Unsupported. | Active output is two-plane NV12 without alpha. |
| Changing format descriptions within one enabled track | Probe fails. | The job requires stable codec, geometry, and color facts. |
| Protected asset or non-file URL | Probe fails. | Workflow requires an unprotected file URL under user-selected sandbox access. Network-mounted or cloud-backed file URLs can work when their filesystem provider keeps the media available, but may involve provider-mediated network transfer. |
| Multiple preserved audio tracks | Job fails before processing. | The active audio path supports one track. |
| Unsupported explicit method | Selection stays explicit and the job cannot start or fails under that identity. | No silent fallback policy. |

## Output naming and replacement

After a destination folder is chosen, Mirmir proposes:

```text
source-targetWidthxtargetHeight-method.mov
```

The source stem is sanitized and the method is represented by a stable filename token. If the proposed name already exists, Mirmir finds the next available numeric suffix. A separate **Replace existing file** toggle is required to authorize replacement of an explicitly selected existing destination.

## Safe publication

Mirmir never writes directly into the final output as processing proceeds. It creates a sibling temporary file, processes video and audio, finishes the writer, validates the result, and publishes only after those steps succeed.

```mermaid
flowchart LR
  R["Read source"] --> T["Write sibling temporary .mov"]
  T --> F["Finish AVAssetWriter"]
  F --> V["Reopen and validate"]
  V -->|pass| P["Atomic move or replacement"]
  V -->|fail or cancel| D["Discard temporary output"]
```

For implementation details, see [AVFoundation Media Pipeline](AVFoundation-Media-Pipeline) and [Atomic Output and Failure Safety](Atomic-Output-and-Failure-Safety).

---

**Next:** use [Troubleshooting](Troubleshooting) for a rejected source or method, or [Getting Started](Getting-Started) to run a first compatible job.
