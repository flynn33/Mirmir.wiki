# Architecture Overview

Mirmir v4 is organized around an immutable, hash-addressed execution plan.
Media facts are observed once, canonicalized into typed state, planned before
processing, executed by one declared backend, semantically verified, and only
then published.

```mermaid
flowchart LR
  A["Media probe + request"] --> B["CanonicalMediaState"]
  B --> C["Pure v4 planner"]
  R["Verified P06 RuntimeManifest"] --> C
  C --> P["Hashed ASHExecutionPlan"]
  P --> J["Durable job reducer"]
  J --> X{"Declared executor"}
  K["Shared fixed-point kernel IR"] --> X
  H["Bounded temporal history"] <--> X
  X --> V["Pixel + semantic verifier"]
  V --> O["Atomic segment assembly + commit"]
  J <--> D["Events + checkpoints + artifacts"]
```

## Core boundaries

1. **Observe.** AVFoundation supplies ordered track, timing, geometry, color,
   field, alpha, and metadata facts without inventing missing declarations.
2. **Canonicalize.** `CanonicalMediaState` preserves those facts as stable,
   typed values.
3. **Plan.** The v4 planner binds source facts, target, explicit backend,
   verified P06 runtime, track actions, temporal/reset rules, and verifier
   obligations into a canonical plan identity.
4. **Execute.** CPU and Metal consume the same coefficients, rounding, clamps,
   temporal policy, and plan. Executors do not invent fallback policy.
5. **Persist.** The durable reducer records jobs, events, bookmarks, segment
   checkpoints, runtime identity, and registered artifacts.
6. **Verify and publish.** Output is reopened and compared with the plan before
   an atomic destination update.
7. **Recover.** Relaunch reconciles the durable ledger and owned artifacts,
   resuming only identity-compatible work.

## Determinism boundary

The P06 bundle authenticates the measurement contract, branch program,
operator controls, fixed-point kernel, Metal library, algebra certificate,
corpora, and builder/source provenance. Missing, stale, or modified assets fail
engine preparation.

The release contract requires byte-identical visible CPU/Metal planes for the
admitted conformance matrix. Container bytes may differ when a system encoder
writes non-semantic data; semantic media equality remains mandatory.

## Current qualification boundary

The implementation is in version 1.3.0. A signed universal Developer ID
archive for commit `36b749d` is prepared and audited, but notarization,
distribution, and the complete frozen-candidate M7 evidence set remain open.

Source: [v4 roadmap](https://github.com/flynn33/Mirmir/blob/b5a5261d4b1b30b383cb7733f6d1fe2ffa7e5315/DETERMINISTIC_ENGINE_V4_ROADMAP.md).
