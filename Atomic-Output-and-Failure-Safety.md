# Atomic Output and Failure Safety

Mirmir does not expose partially processed media at the requested destination.
Work is written to registered sibling artifacts, assembled, reopened, and
semantically verified before publication. Checkpoints retain ASH
measurement/hysteresis state so resume preserves deterministic semantics.

```mermaid
flowchart TD
  W["Registered work artifacts"] --> S["Segment write + ASH checkpoint"]
  S --> A["Assemble planned asset"]
  A --> V["Reopen + semantic verify"]
  V -->|pass| P["Atomic publish"]
  V -->|fail| C["Contain / discard owned work"]
  S -->|pause / crash| R["Resume only if identities match"]
  R --> S
```

## Publication contract

1. Validate source, destination, replacement consent, and plan identities.
2. Register every work artifact before it may be used.
3. Write deterministic segments and checkpoint their media and engine state.
4. Assemble the complete planned asset.
5. Reopen and verify video, tracks, timing, geometry, metadata, and required
   content.
6. Link or replace atomically in the destination directory.

An existing destination is never overwritten without explicit replacement
intent. The source and destination may not resolve to the same file.
Temporary output must also resolve within the destination directory's
filesystem identity. Safe directory aliases are accepted, while path or
filesystem escapes fail before migration.

## Pause and resume

Pause closes a supported segment boundary and persists media progress, ASH
measurement/hysteresis state, temporal history, alpha state, and track
checkpoints. Resume revalidates input, plan, runtime, and artifact ownership.
The final result must be semantically identical to uninterrupted execution.
Durable snapshots retain the authenticated original source basename. A
verified legacy snapshot that cannot prove that name fails before dispatch and
requires explicit re-enqueue; its checkpoint is not reused.

## Crash recovery

At launch, recovery reconciles durable records with registered and legacy
partial files. Compatible work becomes resumable; confirmed orphans may be
removed; corrupt, foreign, or unowned artifacts are quarantined or reported.

Interrupted durable writes, disk-full failures, and faults around checkpoint,
assembly, and commit boundaries must result in either a valid resumable state
or an explicit contained failure. They may not manufacture a successful job or
silently publish an unverified file.

## Additional shipping evidence

M7 is complete through simulator candidate selection and does not require an
archived-executable recovery lane. If the owner later undertakes shipping
qualification, independent archived-executable recovery captures may be useful
additional evidence. Green source tests or the M7 simulator result would not
substitute for that separately scoped evaluation.

See [Testing and Verification](Testing-and-Verification) and
[Troubleshooting](Troubleshooting).
