# ASH and Mirmir

**Thesis:** Project Mirmir is concrete evidence that the ASH Model’s deterministic semantics can drive the design, implementation, and verification of real software—not only a research notebook.

ASH defines the finite algebra and mapping contract. Mirmir implements that contract as a macOS video product with authenticated runtimes, explicit backends, durable jobs, and semantic publication gates.

```mermaid
flowchart TB
  subgraph ashrepo ["ASH-Model repository"]
    MATH["Verified F₂⁹ algebra"]
    SPEC["Canonical mapping specification"]
    REF["Python CPU reference pipeline"]
    INT["Mirmir integration contract"]
  end
  subgraph mirmir ["Mirmir repository"]
    P06["P06 runtime bundle"]
    CPU["Deterministic CPU executor"]
    MTL["Deterministic Metal executor"]
    PLAN["Hashed ASHExecutionPlan"]
    APP["App · queue · media · diagnostics"]
  end
  MATH --> SPEC
  SPEC --> REF
  SPEC --> INT
  INT --> P06
  REF -.->|"semantics validated before acceleration"| CPU
  P06 --> CPU
  P06 --> MTL
  PLAN --> CPU
  PLAN --> MTL
  CPU --> APP
  MTL --> APP
```

## Proof criteria (what “proves” means here)

Mirmir does **not** claim that ASH validates physical cosmology. The software proof is narrower and checkable:

| Criterion | Evidence in Mirmir |
| --- | --- |
| ASH semantics are executable in production code | `Mirmir/Modules/UpscalerEngine/ASH/` — measurement, code, branch, plan, LUTs, conformance |
| CPU reference and accelerated path share one plan | [CPU Reference](Deterministic-ASH-CPU-Reference) · [Metal Accelerated](Deterministic-ASH-Metal-Accelerated) |
| Artifacts are authenticated | P06 manifest: measurement contract, branch program, operators, kernel, Metal library, algebra certificate, provenance |
| Failures are explicit | No silent backend substitution; unavailable routes report typed reasons |
| Qualification is sealed | M7 simulator selection and v4 evidence trees under `docs/v4/evidence/` |
| Product boundaries stay honest | [Product Support](https://github.com/flynn33/Mirmir/blob/main/PRODUCT_SUPPORT.md) · [Known Issues](https://github.com/flynn33/Mirmir/blob/main/KNOWN_ISSUES.md) |

Integration boundary (normative for production): [ASH-Model `docs/mirmir-integration.md`](https://github.com/flynn33/ASH-Model/blob/main/docs/mirmir-integration.md).

## Concept → component mapping

```mermaid
flowchart LR
  subgraph concepts ["ASH concepts"]
    C1["Measurements 1–8"]
    C2["Parity x₉"]
    C3["[9,4,4] code"]
    C4["Branch program"]
    C5["Temporal hysteresis"]
    C6["Score + top-k"]
    C7["Conformance vectors"]
  end
  subgraph components ["Mirmir components"]
    M1["ASHMeasurementExtractor / image features"]
    M2["Integrity + decoder policy"]
    M3["ASHCode · algebra certificate"]
    M4["ASHDepthFourBranchProgram / branch tree"]
    M5["Temporal reconstruction + checkpoints"]
    M6["Locked operators · LUT runtimes"]
    M7["ASHCoreConformance · P06 admission"]
  end
  C1 --> M1
  C2 --> M2
  C3 --> M3
  C4 --> M4
  C5 --> M5
  C6 --> M6
  C7 --> M7
```

| ASH concept | Mirmir realization | Notes |
| --- | --- | --- |
| Eight measurements + hysteresis | Feature extraction and state bits in the deterministic engine | Thresholds come from versioned mapping / P06 contracts |
| Coordinate-9 parity | Integrity hyperplane enforcement | Invalid parity fails closed rather than inventing a state |
| `[9,4,4]` code + syndromes | `ASHCode`, core certificate, decoder statuses | Distance-two selection forbidden |
| Depth-4 branch messages | Branch program / tree assets in the P06 bundle | 16 unique messages; aggregate before operators |
| Reconstruction operators | Locked operator controls and LUT/compiler paths | Operators may evolve under a **new versioned** operator spec |
| Temporal previous state | Bounded temporal history; reset on cuts/discontinuities | Checkpointed with durable jobs |
| Top-k deterministic pruning | Fixed-point scoring and selection inside the plan | Tie-break by message integer |
| CPU/GPU conformance vectors | Shared fixed-point kernel IR; byte-identical visible planes on the admitted matrix | Container bytes may still differ non-semantically |
| Integration release gates | Preparation admission, XCTest suites, sealed evidence | See Testing page |

Primary source tree: [`Mirmir/Modules/UpscalerEngine/ASH`](https://github.com/flynn33/Mirmir/tree/main/Mirmir/Modules/UpscalerEngine/ASH).

## Architecture mapping

ASH does not only shape pixel math. It shapes the **product control loop**:

```mermaid
sequenceDiagram
  participant User
  participant App as Mirmir app
  participant Plan as ASHExecutionPlan
  participant Runtime as P06 runtime
  participant Exec as CPU or Metal
  participant Verifier as Semantic verifier

  User->>App: Source + target + explicit backend
  App->>App: Probe → CanonicalMediaState
  App->>Runtime: Admit authenticated P06 assets
  App->>Plan: Bind facts + runtime + obligations
  Plan->>Exec: Immutable hashed plan
  Exec->>Exec: Measure · branch · reconstruct · temporal
  Exec->>App: Segments + checkpoints
  App->>Verifier: Reopen + compare to plan
  Verifier->>User: Atomic publish or contained failure
```

| ASH-informed habit | Product mechanism |
| --- | --- |
| Separate observation from interpretation | Probe → `CanonicalMediaState` → pure planner |
| Authenticate the semantic kernel | Verified `RuntimeManifest` / P06 bundle |
| One immutable program | Hashed `ASHExecutionPlan` |
| No silent substitution | Declared executor only ([Backend Catalog](Backend-Catalog-and-Selection)) |
| Recoverable deterministic state | Segment/temporal checkpoints with ASH measurement/hysteresis |
| Evidence before publication | Semantic reopen + atomic commit |

Detail: [Architecture Overview](Architecture-Overview).

## Development workflow shaped by ASH

```mermaid
flowchart TD
  A["1. Specify semantics in ASH-Model"] --> B["2. Fix ABI + conformance vectors"]
  B --> C["3. Implement readable CPU path"]
  C --> D["4. Implement Metal under same plan"]
  D --> E["5. Byte/semantic parity gates"]
  E --> F["6. Seal qualification evidence"]
  F --> G["7. Ship product surfaces around explicit identity"]
  G --> H["8. Keep claim kinds separated in docs"]
```

1. **Specify first** — Normative mapping and integration contract in ASH-Model.
2. **Bind identity** — Generator matrix, messages, parity, config version.
3. **CPU reference path** — Readable P06 CPU executor for semantics.
4. **Accelerate without forking meaning** — Metal consumes the same plan; failure does not authorize CPU substitution.
5. **Conformance** — Admitted matrix requires visible-plane equality; invalid states and two-bit corruptions tested.
6. **Seal evidence** — M7 and v4 receipts under identity-bound manifests.
7. **Productize honesty** — Upscale vs Compare, Diagnostics journal, typed unavailability.
8. **Document claim boundaries** — Software proof ≠ cosmology validation.

Release gates called out by the integration contract (CPU/GPU bit-exact code and branch conformance; feature tolerance across pixel formats; temporal flicker; non-ASH ablations; profiling; invalid-state tests; versioned artifact hashes) map onto Mirmir preparation and test suites. Current open gates remain listed in [Testing and Verification](Testing-and-Verification) and [Known Issues](https://github.com/flynn33/Mirmir/blob/main/KNOWN_ISSUES.md).

## User-visible workflow still carries ASH identity

Even when the user never opens a wiki page, ASH shows up as **explicit method identity**:

```mermaid
flowchart LR
  S["Choose source"] --> F["Inspect probed facts"]
  F --> M["Select backend<br/>Deterministic ASH CPU/Metal<br/>or Apple-native"]
  M --> P["Review whole-asset plan"]
  P --> R["Run with checkpoints"]
  R --> V["Semantic verify"]
  V --> O["Atomic publish"]
  V -->|fail| C["Contain / resume from authenticated checkpoint"]
```

- Choosing **Deterministic — CPU Reference** or **Deterministic — Metal Accelerated** selects the ASH P06 contract.
- Automatic selection does **not** silently pick deterministic v4 for opaque H.264 input (product boundary).
- Progress and Diagnostics retain backend, geometry, timing, and recovery facts for forensics.

See [User Workflow and Interface](User-Workflow-and-Interface) · [Getting Started](Getting-Started).

## What this proof is not

| Not claimed | Why |
| --- | --- |
| ASH cosmology is empirically validated by Mirmir | Product verification does not score survey likelihoods or spacetime dynamics |
| Stage speedups equal whole-movie speedups | Spatial/motion measurements are scoped fixtures |
| Public distribution is complete | Packaging, notarization, and publication remain operator actions |
| Open incidents are closed | Decoded H.264 parity and runtime source-identity gates remain documented |

## Related pages

- [ASH Model](ASH-Model)
- [Architecture Overview](Architecture-Overview)
- [Deterministic ASH CPU Reference](Deterministic-ASH-CPU-Reference)
- [Deterministic ASH Metal Accelerated](Deterministic-ASH-Metal-Accelerated)
- [Testing and Verification](Testing-and-Verification)
- [Glossary](Glossary)

External: [ASH-Model](https://github.com/flynn33/ASH-Model) · [Integration contract](https://github.com/flynn33/ASH-Model/blob/main/docs/mirmir-integration.md) · [Mirmir README](https://github.com/flynn33/Mirmir/blob/main/README.md)
