# Glossary

### ASH

**Adinkra-Stabilized Hypercube Model.** A deterministic reference framework for
a 9-bit hypercube, doubly-even `[9,4,4]` code actions, Adinkra quotients,
bounded branching, and image/video state mapping. In Mirmir, ASH names the
finite algebra, measurement projection, branch program, scoring, and recovery
vocabulary used by the deterministic P06 engine.

Authoritative research repository: [flynn33/ASH-Model](https://github.com/flynn33/ASH-Model).
Product framing: [ASH Model](ASH-Model) · [ASH and Mirmir](ASH-and-Mirmir).

### ASHExecutionPlan

The canonical, hash-addressed plan that binds media facts, P06 runtime
identity, geometry, track actions, temporal policy, and verification
obligations for a deterministic job.

### Application integrity hyperplane

The 256-state subset of `F_2^9` where coordinate 9 equals the XOR of
coordinates 1–8. Image/video mapping targets this hyperplane; states outside it
fail integrity.

### Automatic

A fixed policy that resolves one eligible Available spatial backend before
processing. It is not permission for mid-job fallback.

### Canonical media state

The immutable typed description of tracks, geometry, pixel layout, color, HDR,
field structure, alpha, timing, edits, and metadata used by the v4 planner.

### Candidate

One locked simulator policy variant evaluated against the same frozen P05
baseline, corpus, build identity, and measurement contract during M7. The
selected candidate is `candidate_v4`.

### Checkpoint

A durable segment-boundary record containing media progress, track state, ASH
measurement/hysteresis, temporal history, alpha state, and identity bindings.

### Deterministic CPU / Metal

The explicit P06 executors that consume one canonical fixed-point plan. Metal
failure does not authorize CPU substitution.

### Developer ID archive

An archive signed for distribution outside the Mac App Store. Signature audit
does not by itself prove notarization, stapling, Gatekeeper acceptance, or
publication.

### Execution plan

See **ASHExecutionPlan**. The canonical, hash-addressed record binding source
semantics, target, runtime, geometry, track actions, executor, temporal policy,
and verification obligations.

### Fixed-point parity

The implementation conformance property that CPU and Metal visible output
planes are byte-identical across the admitted deterministic conformance matrix.

### M7

The headless XCTest frame-simulator selection milestone. It runs five locked
candidates, applies the quality-index minimum of 105 and processing-time ratio
maximum of 0.80, then deterministically selects the best eligible candidate
from sealed evidence. Physical hardware, notarization, shipping, and
distribution are not part of M7.

### Live processing sample

A rate-limited matched source/processed frame pair captured from the production
processing path. It updates during a job but is not continuous playback or
semantic-verification evidence.

### P05

The frozen prior deterministic engine used as the quality and performance
baseline. It is not the current 1.7.1 product route.

### P06

The current verified deterministic runtime contract: authenticated artifacts,
shared fixed-point CPU/Metal semantics, arbitrary scale, temporal state, and
expanded media preservation.

### Semantic verification

Reopening an output and checking planned tracks, timing, geometry, metadata,
and content obligations rather than accepting a successful writer close alone.

### Resource budget

The immutable CPU, Metal, decoder, pixel-buffer-pool, and memory limits captured
by a new deterministic job from the user's requested level and current host
safety conditions. It changes scheduling resources, not output semantics.

### Diagnostic journal

The bounded local JSONL record of stable lifecycle, failure, and resource
events. Its Diagnostics controls export **JSON…**, **Markdown…**, or current
process **App Logs…**. Privacy-permitted local paths and error prose are kept
for development forensics; credential-shaped values and secret-bearing keys
are rejected.

### Terminal source completeness

The durable coordinator's independent check that the terminal decoded ordinal
accounts for the full encoded primary-video sample inventory. It is separate
from exact rational clock conversion.

### Spatial fallback

The declared deterministic behavior used when temporal evidence is invalid or
reset. It is not a switch to another backend.

### Track graph

The ordered whole-asset plan in which every enabled video and associated media
track receives an explicit action.

### Trust root

External qualification-control data that pins candidate, contracts, tools,
corpus, runtime, and evaluator identities so self-consistent substitutions
fail.

### Whole-asset preservation

Migration and verification of the planned video, audio, subtitle, caption,
chapter, timecode, timed-metadata, auxiliary, grouping, timing, and asset-level
semantics.
