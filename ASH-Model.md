# ASH Model

The **Adinkra-Stabilized Hypercube Model (ASH)** is a deterministic reference framework for a 9-bit hypercube, doubly-even code actions, Adinkra quotients, bounded branching, and image/video state mapping.

Authoritative source: [flynn33/ASH-Model](https://github.com/flynn33/ASH-Model) (reference implementation 1.1.0). Full research wiki: [ASH-Model wiki](https://github.com/flynn33/ASH-Model/wiki).

This page summarizes ASH for Mirmir readers. Normative formulas, thresholds, and artifacts live in the ASH-Model repository.

## What ASH is

ASH is an exploratory simulation-theory and computational-ontology framework that the repository splits into three claim kinds:

```mermaid
flowchart TB
  subgraph proved ["1. Proved finite mathematics"]
    S512["F₂⁹ · 512 vertices"]
    E256["256 parity-valid states"]
    CODE["[9,4,4] doubly-even code"]
    ADK["Adinkra / Garden algebra"]
  end
  subgraph specified ["2. Specified deterministic computation"]
    MAP["Image/video feature mapping"]
    HYST["Hysteresis + temporal state"]
    BR["Bounded branch program"]
    REC["Reconstruction · score · prune"]
  end
  subgraph interpretive ["3. Interpretive research"]
    PHYS["Finite-observer physics layer"]
    COSMO["Cosmology / ontology hypotheses"]
  end
  proved --> specified
  specified -.->|"does not automatically validate"| interpretive
```

| Claim kind | Status in ASH-Model | Role in Mirmir |
| --- | --- | --- |
| Proved finite mathematics | Verified by exhaustive proof suite and certificates | Algebra, integrity, decoder policy that product runtimes must honor |
| Specified deterministic computation | Normative mapping + CPU reference pipeline | Semantics behind P06 measurement, branch, temporal, and recovery contracts |
| Interpretive research | Hypotheses and scoped finite-observer workbenches | **Not** a Mirmir product claim |

Earlier overstatements (nine-dimensional self-duality, simulation error-correction as automatic effect, ASH-specific Gaussian convergence) were remediated in ASH 1.1.0. See [audit resolution](https://github.com/flynn33/ASH-Model/blob/main/docs/audit-resolution.md).

## Structure and principles

### State space

```mermaid
flowchart LR
  V["V = F₂⁹<br/>512 states"] --> E["E = parity hyperplane<br/>x₉ = x₁ ⊕ … ⊕ x₈<br/>256 states"]
  E --> APP["Application-valid<br/>image/video states"]
  V --> OUT["Outside E<br/>corrupt / unvalidated"]
```

| Fact | Value |
| --- | --- |
| State space | `F_2^9`, 512 vertices, degree-9 hypercube `Q9` |
| Application integrity states | 256 states with `x9 = x1 xor … xor x8` |
| Canonical code | Rank-4 doubly-even linear `[9,4,4]` |
| Code size / weights | 16 codewords; `{0:1, 4:14, 8:1}` |
| Coordinate 9 | Active parity / integrity coordinate |
| Coordinate 8 under code actions | Invariant; available as temporal-change bit |
| Nine-dimensional self-duality | **False** (`dim(C)=4`, `dim(C⊥)=5`) |
| Punctured code | Removing coordinate 8 → self-dual doubly-even `[8,4,4]` |
| Guaranteed correction | Every one-bit corruption of a codeword or known affine-orbit state; two-bit corruptions rejected by policy |

Proof certificate: [`proofs/computational-certificate.md`](https://github.com/flynn33/ASH-Model/blob/main/proofs/computational-certificate.md).

### Canonical measurement coordinates

Coordinates 1–8 are deterministic measurements in `[0,1]`, thresholded with fixed hysteresis. Coordinate 9 is recomputed as parity.

| Bit | Measurement |
| ---: | --- |
| 1 | Mean luminance |
| 2 | RMS contrast |
| 3 | Edge energy |
| 4 | Texture residual energy |
| 5 | Chroma energy |
| 6 | Horizontal-gradient energy |
| 7 | Vertical-gradient energy |
| 8 | Temporal change |
| 9 | Parity / integrity of bits 1–8 |

Normative detail: [canonical computational specification](https://github.com/flynn33/ASH-Model/blob/main/docs/canonical-computational-specification.md) · [`config/ash_mapping_v1.json`](https://github.com/flynn33/ASH-Model/blob/main/config/ash_mapping_v1.json).

### Reference pipeline

```mermaid
flowchart TD
  A["Source patch / frame pair"] --> B["Eight normalized measurements"]
  B --> C["Hysteretic 8-bit payload"]
  C --> D["Coordinate-9 parity"]
  D --> E["Depth-bounded branch messages"]
  E --> F["[9,4,4] codeword encoding"]
  F --> G["Affine branch states"]
  G --> H["Decoded reconstruction operators"]
  H --> I["Source / edge / temporal score"]
  I --> J["Deterministic top-k pruning"]
  J --> K["Selected reconstruction"]
```

Pipeline order (from the [Mirmir integration contract](https://github.com/flynn33/ASH-Model/blob/main/docs/mirmir-integration.md)):

`measure → threshold/hysteresis → parity state → code-orbit branches → reconstruction operators → source-consistency scoring → deterministic top-k pruning`

The Python pipeline is a **CPU reference for validating semantics** before a production GPU or Metal implementation. It does not claim state-of-the-art reconstruction quality by itself.

### Stable ABI concepts a production app must preserve

From the ASH ↔ Mirmir integration contract:

- Coordinate order and integer serialization
- Four-row generator matrix and 16 message/codeword pairs
- Coordinate-9 parity relation
- Strict correction radius one
- Branch action-to-message toggle rule
- Deterministic tie-breaking by message integer
- Configuration version in output metadata

Decoder statuses: `exact` · `corrected` · `uncorrectable`. Distance-two guesses are forbidden. Unknown affine anchors must not be invented.

### Temporal state

Each patch or tile carries the previous parity-valid state. Temporal-change uses the previous source patch; hysteresis uses previous state bits. Coordinate 9 is recomputed, not carried forward. Scene cuts or invalid history reset to non-hysteretic thresholding.

### Candidate budget

Depth four yields 81 semantic leaves but only **16 unique messages**. Aggregate by message before operators; top-k after scoring.

## Visual atlas (ASH-Model figures)

These figures are generated evidence from the ASH-Model repository:

| Figure | Meaning |
| --- | --- |
| [Hypercube 3D projection](https://github.com/flynn33/ASH-Model/blob/main/figures/hypercube-3d-projection.png) | Finite state geometry |
| [Adinkra graph](https://github.com/flynn33/ASH-Model/blob/main/figures/adinkra-graph-colored.png) | Quotient / coloring structure |
| [Branch topology](https://github.com/flynn33/ASH-Model/blob/main/figures/branch-topology.png) | Depth-bounded branch program |
| [Single-bit error](https://github.com/flynn33/ASH-Model/blob/main/figures/single-bit-error.png) | Decoder neighborhood |

![Hypercube projection](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/hypercube-3d-projection.png)

![Branch topology](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/branch-topology.png)

## How ASH informs software development

ASH is not only a math notebook. Its engineering posture—**fail closed**, **authenticate artifacts**, **separate claim kinds**, **hash-bound evidence**, **CPU reference before accelerated executors**—is the development method Mirmir uses for deterministic media software.

| ASH principle | Software consequence |
| --- | --- |
| Explicit integrity coordinate | Corrupt or unvalidated state fails preparation / recovery |
| Versioned mapping config | Runtime manifests and operator specs are authenticated |
| CPU reference before GPU | P06 CPU and Metal share one fixed-point plan |
| Bit-exact conformance vectors | CPU/Metal visible-plane parity on the admitted matrix |
| Claim-kind separation | Product docs do not smuggle cosmology validation |
| Sealed evidence | M7 and v4 receipts are identity-bound artifacts |

See [ASH and Mirmir](ASH-and-Mirmir) for the concrete mapping into Mirmir modules and workflows.

## Finite-observer physics (research boundary)

ASH-Physics adds a conservative finite-observer layer over the verified kernel (pair-flip dynamics, bridge observables, roadmap R-007–R-016 workbenches). That layer is **repository science work**. It is documented in the [ASH-Model wiki](https://github.com/flynn33/ASH-Model/wiki) and is **outside** Mirmir’s product verification claims.

## Further reading

| Resource | Link |
| --- | --- |
| ASH-Model README | https://github.com/flynn33/ASH-Model/blob/main/README.md |
| Canonical computational specification | https://github.com/flynn33/ASH-Model/blob/main/docs/canonical-computational-specification.md |
| Mirmir integration contract | https://github.com/flynn33/ASH-Model/blob/main/docs/mirmir-integration.md |
| Mathematical proof notes | https://github.com/flynn33/ASH-Model/blob/main/docs/mathematical-proof.md |
| ASH-Model wiki Home | https://github.com/flynn33/ASH-Model/wiki |
| Roadmap tracker | https://github.com/flynn33/ASH-Model/blob/main/ROADMAP.md |

Next: [ASH and Mirmir](ASH-and-Mirmir) · [Architecture Overview](Architecture-Overview)
