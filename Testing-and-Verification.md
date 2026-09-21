# Testing and Verification

Mirmir separates implementation tests, archive audit, eight release-evidence
lanes, and the final aggregate decision. Passing an earlier layer does not
silently satisfy a later one.

## Current-project verification

At repository commit `d5ee344681776973a2197de49c0f7cb612298302`, the
shared Xcode project suite completed **472 passed, 0 failed, and 3 skipped**.
The three skips are expected opt-in evidence-capture cases, not product-test
failures. The independent version-tool suite completed **9 of 9 tests**.

A clean unsigned Release build also read back marketing version 1.3.0, build
number 3, and both `arm64` and `x86_64` executable slices. This verifies the
current project and documentation alignment; it is not the signed archive and
does not replace candidate-bound qualification.

## Prepared-candidate control snapshot

For source commit `36b749d20b173eb324385cdae552a9698d5d74b9`, the focused
qualification suites completed **205 of 205 tests**:

| Suite | Result |
| --- | ---: |
| Candidate provenance | 39/39 |
| Media | 44/44 |
| Recovery | 11/11 |
| Release runner | 2/2 |
| Packaged-candidate support | 3/3 |
| Evidence assembler | 17/17 |
| Central release qualifier | 58/58 |
| Performance unit tests | 31/31 |

Repository identity, semantic self-test, trust-root regeneration, and policy
scans also passed. These results verify code and evidence
machinery; they do not prove final candidate metrics.

## Archive audit

The 1.3.0 build 3 archive is universal arm64/x86_64, Developer ID signed,
Hardened Runtime enabled, sandboxed, and bound specifically to source commit
`36b749d20b173eb324385cdae552a9698d5d74b9`. Strict signature and
packaged-source identity checks passed. It is intentionally in a
pre-notarization state.

## Final M7 lanes

One frozen candidate must supply sealed evidence for exactly these roles:

1. locked natural-corpus quality;
2. paired P05/P06 performance;
3. CPU/Metal pixel, semantic, checkpoint, and resume parity;
4. whole-asset media preservation;
5. two-process packaged recovery;
6. two independent clean P06 reproductions;
7. operator-observed support matrix; and
8. notarized-and-stapled application smoke.

The evidence index then proves closure, candidate membership, contract
identity, and role separation before the independent aggregator recomputes its
decision.

## Open release gates

- Quality index at least 105 with the paired 95% bootstrap lower bound also at
  least 105, plus cohort and temporal non-regression constraints.
- Aggregate wall median, engine-frame median, and engine-frame p95 ratios no
  greater than 0.80 of the locked P05 baseline.
- Final archived-executable parity, media, recovery, reproduction, and support
  results from the same candidate.
- Apple acceptance, stapling, Gatekeeper, launch/process/output/recovery smoke.
- Complete eight-lane assembly and aggregate M7 decision.

Notarization and distribution are owner-deferred, so the notarized-smoke lane
and aggregate result are currently open.

Contracts: [docs/v4](https://github.com/flynn33/Mirmir/tree/b5a5261d4b1b30b383cb7733f6d1fe2ffa7e5315/docs/v4).
