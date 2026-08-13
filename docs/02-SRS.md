# 02 — SRS: P0 Software Requirements & Acceptance Criteria

> **Authority tier: 3 (SRS / Acceptance Criteria).** Derived from `01-P0-SCOPE.md`.
> Defines testable requirements and the validation matrix that the milestone gate
> checks against. Implementation must satisfy these; architecture must support these.

## Requirements overview

P0 is decomposed into requirements grouped by capability. Each requirement has an ID,
a statement, and maps to one or more P0 DAG nodes (see `03-ARCHITECTURE.md`).

### R1 — Reference ingestion (node P0-A)
The system SHALL load an AIST++ reference motion into an in-memory motion
representation with recorded provenance (source file, motion ID, genre, frame rate,
joint count).

### R2 — Canonical skeleton & normalization (node P0-B)
The system SHALL define a canonical skeleton and a normalization procedure that
produces a scale-, translation-, orientation-, and frame-rate-invariant
representation of any motion (reference or user). Normalization MUST be deterministic
and reversible-in-spirit (documented transforms, no hidden state).

### R3 — User capture (node P0-C)
The system SHALL accept a user pose-sequence capture (for P0: synthetic/recorded
proxy acceptable) and convert it to the same canonical representation as the
reference.

### R4 — Temporal alignment (node P0-D)
The system SHALL produce a temporal alignment between reference and user sequences
that is robust to a *reasonable* overall speed difference. Alignment failure on
grossly different content is acceptable and expected.

### R5 — Motion-feature extraction (node P0-E)
The system SHALL extract time-varying motion features including, at minimum,
velocity and acceleration (time-derivative features) and a continuity/phase
representation. Pose-only features are insufficient.

### R6 — Continuous motion quality assessment (node P0-F)
The system SHALL produce a continuous quality score/judgement over the full aligned
sequence that reflects movement quality across the dimensions in `01-P0-SCOPE.md`,
not isolated pose similarity.

### R7 — Anti-pose-cheating / continuity validation (node P0-G)
The system SHALL include a mechanism that explicitly detects static-pose
reproduction with gaps and rejects it. This mechanism MUST cause case VM-2 to FAIL.

### R8 — End-to-end validation matrix (node P0-H)
The system SHALL execute the validation matrix below and record reproducible
evidence for each case.

## Validation matrix (binding)

The P0 validation matrix. Each case has an input, a constructed condition, and an
**expected** outcome. The system's actual outcome is recorded as evidence; a case is
PASS only if actual == expected.

| ID | Condition | Expected outcome |
|----|-----------|------------------|
| VM-1 | Correct continuous execution of the reference motion | **PASS** |
| VM-2 | Correct key poses separated by unnatural pauses (static reproduction) | **FAIL** |
| VM-3 | Correct sequence with materially reduced amplitude | **Score degradation / FAIL** |
| VM-4 | Correct motion performed at a reasonable different overall speed | **Alignable; potentially PASS** |
| VM-5 | Incorrect movement order | **FAIL** |
| VM-6 | Jerky / discontinuous execution | **Continuity degradation / FAIL** |

### Notes on expected outcomes

- **VM-2 is the keystone.** If VM-2 ever passes, P0 fails regardless of every other
  case. The entire hypothesis rests on rejecting static-pose reproduction.
- **VM-3 / VM-6** specify *degradation*, not necessarily hard fail. The acceptance
  criterion is that the score is materially and reproducibly lower than VM-1, and
  that the mechanism can distinguish "reduced amplitude" from "full amplitude".
- **VM-4** must remain alignable. A user dancing correctly but at 0.8x or 1.2x speed
  should not be failed purely for speed. This validates the temporal alignment
  requirement (R4). Whether it PASSES depends on residual quality after alignment;
  the binding part is that alignment succeeds and the system does not hard-fail on
  speed alone.
- **VM-5** validates movement-order sensitivity. The set of poses may be identical
  to VM-1; only the order differs. A system that scores VM-5 the same as VM-1 fails
  R6/R7.

## Acceptance criteria for the P0 milestone

P0 is ACCEPTED at the gate only if ALL hold:

1. R1–R8 are implemented and each has recorded evidence (tests / experiment outputs).
2. All six VM cases have reproducible evidence with actual outcome matching expected.
3. VM-2 is demonstrably FAILED by the system (anti-cheat works).
4. VM-5 is demonstrably FAILED / discriminated (order sensitivity works).
5. VM-4 is alignable (speed-robustness works).
6. Evidence includes reproducible commands, input sample identifiers, and commit SHA.
7. No unresolved P0/P1 risk blocks the claim (see `05-RISKS.md`).
8. The founding hypothesis is either supported or falsified — explicitly stated with
   evidence, not left ambiguous.

A "we think it works" without the matrix executed is NOT acceptance.

## Evidence requirements (per `AGENTS.md` evidence rules)

- Every VM case records: input sample IDs, the transform applied (for constructed
  cases), the command to reproduce, the raw output, and the verdict.
- Failed experiments that informed a design pivot are preserved in `docs/evidence/`
  with a note on what was learned.
- No node is VERIFIED on agent judgement alone.

---

_Created: P0 bootstrap. Status: ACTIVE. Derives from `01-P0-SCOPE.md`._
