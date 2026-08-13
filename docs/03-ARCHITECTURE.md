# 03 — Architecture & P0 Execution DAG

> **Authority tier: 4 (Architecture Decisions).** Derived from `02-SRS.md`. Defines
> the system architecture for P0 and the dependency-aware execution graph (DAG). ADRs
> live in `04-DECISIONS.md`; this document records the architecture that those
> decisions produce.

## System overview

P0 is a **batch assessment pipeline** (no real-time, no UI). It takes two motion
sequences — a reference and a user capture — and emits a quality judgement plus the
evidence needed to trust it.

```
                AIST++ reference                user capture (proxy)
                       │                                │
                  P0-A ingest                    P0-C capture
                       │                                │
                       └──────────┬─────────────────────┘
                                  │  both normalized via P0-B
                                  ▼
                          P0-D temporal alignment (DTW)
                                  │
                                  ▼
                  P0-E motion-feature extraction
                  (velocity, accel, trajectory, phase, continuity)
                                  │
                          ┌───────┴────────┐
                          ▼                ▼
                    P0-F quality      P0-G anti-pose-cheat
                    assessment         / continuity validation
                          │                │
                          └────────┬───────┘
                                   ▼
                          P0-H validation matrix
                          (VM-1..VM-6, evidence)
```

## Technology posture (P0)

P0 favours **classical, training-free, inspectable methods**:

- Python + NumPy/SciPy for linear algebra and signal processing.
- **DTW** (dynamic time warping) for temporal alignment — handles VM-4 (speed
  variation) by construction, no model training required.
- Finite-difference velocity/acceleration, windowed motion-energy for continuity.
- Weighted feature-distance scoring with an explicit continuity penalty for
  anti-cheat.

No large-scale training. This is deliberate: P0 must be *inspectable* and
*falsifiable*. A trained black box would obscure whether the hypothesis holds.
Learned components are deferred past P0.

## Component responsibilities

| Node | Component | Responsibility |
|------|-----------|----------------|
| P0-B | `skeleton` + `normalize` | canonical skeleton spec; normalization transforms (scale, translation, orientation, frame-rate) |
| P0-A | `ingest.aistpp` | load AIST++ motion (SMPL params) → canonical reference |
| P0-C | `capture.user` | accept user sequence (proxy) → canonical user seq |
| P0-D | `align.dtw` | temporal alignment / warping path |
| P0-E | `features.motion` | time-varying feature extraction |
| P0-F | `assess.quality` | continuous quality score over aligned seq |
| P0-G | `assess.anticheat` | continuity validation; static-pose reproduction detection |
| P0-H | `validate.matrix` | run VM-1..VM-6, record evidence |

## Data flow & canonical representation

- **Canonical motion frame**: per-frame array of 3D joint positions (and optionally
  rotations) in the canonical skeleton, normalized to a canonical scale, root at
  origin, canonical facing, canonical frame rate.
- A **motion sequence** is `(T, J, 3)` plus metadata (provenance, fps, source ID).
- All downstream nodes consume canonical sequences only — normalization is the
  contract boundary.

---

## P0 Execution DAG

Dependency graph (arrows = "depends on"). Roots at top.

```
P0-B  (canonical skeleton & normalization)
 │
 ├──> P0-A  (AIST++ reference ingestion)
 │
 └──> P0-C  (user pose-sequence capture)
          │
          └──> P0-D  (temporal alignment)  [needs P0-A + P0-C]
                   │
                   └──> P0-E  (motion-feature extraction)
                            │
                            ├──> P0-F  (continuous quality assessment)
                            │            │
                            │            └──┐
                            ├──> P0-G  (anti-pose-cheat) ──┐
                            │                              ▼
                            └───────────────────────> P0-H  (validation matrix)
```

Topological order (one valid schedule): **P0-B → P0-A → P0-C → P0-D → P0-E → P0-F →
P0-G → P0-H**. P0-A and P0-C are parallelizable once P0-B exits; P0-F and P0-G are
parallelizable once P0-E exits.

### Per-node specifications

Each node carries: objective · dependencies · acceptance criteria · verification ·
required evidence · exit condition.

---

#### P0-A — AIST++ reference-motion ingestion
- **Objective:** Load an AIST++ reference motion into the canonical representation
  with full provenance.
- **Dependencies:** P0-B (needs canonical skeleton + normalization to produce the
  canonical reference).
- **Acceptance criteria:** A reference motion loads from an identified AIST++ sample;
  output is a canonical sequence `(T, J, 3)` + metadata (source file, motion ID,
  genre, original fps); provenance recorded.
- **Verification:** unit test loads a pinned sample, asserts shape/range/fps; load is
  deterministic across runs.
- **Required evidence:** test output, source sample identifier, load command.
- **Exit condition:** at least one reference motion ingested to canonical form with a
  passing unit test.

#### P0-B — Canonical skeleton & normalization
- **Objective:** Define the canonical skeleton and a deterministic normalization
  producing a scale/translation/orientation/frame-rate-invariant representation.
- **Dependencies:** none (root).
- **Acceptance criteria:** skeleton spec documented; normalization implemented and
  tested for invariance (a sequence rescaled/translated/rotated/resampled normalizes
  to within tolerance of the original's normalized form).
- **Verification:** invariance unit tests (scale, translation, rotation, fps) — each
  perturbation must yield ≈ identical normalized output.
- **Required evidence:** invariance test results, skeleton spec doc/figure.
- **Exit condition:** normalization invariance tests pass on synthetic perturbations.

#### P0-C — User pose-sequence capture
- **Objective:** Accept a user-captured sequence (P0: proxy/synthetic acceptable) and
  convert to canonical representation.
- **Dependencies:** P0-B.
- **Acceptance criteria:** a user sequence (real recording or constructed proxy) is
  accepted and normalized to canonical form, same contract as P0-A.
- **Verification:** unit test on a proxy input asserts canonical output shape +
  metadata.
- **Required evidence:** test output; description of capture source (proxy or real).
- **Exit condition:** at least one user sequence captured to canonical form with a
  passing test.

#### P0-D — Temporal alignment
- **Objective:** Produce a temporal alignment (warp path) between reference and user
  sequences, robust to reasonable overall speed differences.
- **Dependencies:** P0-A, P0-C (both normalized sequences).
- **Acceptance criteria:** DTW (or equivalent) returns a warping path; a
  speed-perturbed copy of the reference (≈0.8x/1.2x) aligns successfully; grossly
  different content fails gracefully (not a crash).
- **Verification:** alignment test on speed-perturbed sequence succeeds; warping path
  length/shape is sane.
- **Required evidence:** alignment test output, warping-path plot on a perturbed case.
- **Exit condition:** speed-perturbed alignment test passes (validates VM-4 prereq).

#### P0-E — Motion-feature extraction
- **Objective:** Extract time-varying features including velocity, acceleration, and a
  continuity/phase representation (pose-only features are insufficient).
- **Dependencies:** P0-D (features computed on aligned sequences).
- **Acceptance criteria:** features include at least velocity + acceleration +
  continuity measure; feature extraction is deterministic; features distinguish a
  moving segment from a frozen one.
- **Verification:** unit test asserts a frozen segment yields ≈0 velocity/accel and a
  low continuity score vs. a moving segment.
- **Required evidence:** feature test output; example feature plot (velocity over
  time) for a moving vs. frozen segment.
- **Exit condition:** feature-extraction tests pass; frozen-vs-moving
  distinguishability demonstrated.

#### P0-F — Continuous motion quality assessment
- **Objective:** Produce a continuous quality score/judgement over the full aligned
  sequence reflecting movement quality (not isolated pose similarity).
- **Dependencies:** P0-D, P0-E.
- **Acceptance criteria:** produces a scalar score + per-dimension breakdown; the
  score for a correct continuous execution (VM-1) is materially higher than for a
  degraded execution (VM-3 amplitude, VM-6 jerk).
- **Verification:** score-discrimination test: VM-1 score > VM-3 score and > VM-6
  score by a documented margin.
- **Required evidence:** score table across constructed cases; score-discrimination
  test output.
- **Exit condition:** assessment discriminates VM-1 from VM-3/VM-6.

#### P0-G — Anti-pose-cheating / continuity validation
- **Objective:** Detect static key-pose reproduction with gaps and reject it. **This
  is the keystone of the hypothesis.**
- **Dependencies:** P0-E, P0-F (needs features + score to confirm rejection).
- **Acceptance criteria:** given VM-2 (correct key poses, unnatural pauses), the
  mechanism returns a REJECT / fail verdict; given VM-1, it does not reject.
- **Verification:** anti-cheat test: VM-2 → FAIL, VM-1 → not-rejected; the decision is
  driven by continuity/pause features, not pose similarity.
- **Required evidence:** anti-cheat test output on VM-2 vs VM-1; pause/continuity
  feature trace on VM-2.
- **Exit condition:** VM-2 is demonstrably rejected; VM-1 is not. **If this node
  cannot reject VM-2, P0 fails the hypothesis.**

#### P0-H — End-to-end validation matrix
- **Objective:** Execute VM-1..VM-6 end-to-end and record reproducible evidence for
  each.
- **Dependencies:** P0-F, P0-G.
- **Acceptance criteria:** all six cases run; each records input IDs, applied
  transform, command, raw output, verdict; actual outcome matches the expected
  outcome in `02-SRS.md`.
- **Verification:** matrix run is reproducible (re-run yields same verdicts); evidence
  files exist for every case; commit SHA recorded.
- **Required evidence:** the six evidence artifacts + a matrix summary table mapping
  case → expected → actual → PASS/FAIL.
- **Exit condition:** matrix complete with all verdicts matching expected, OR a
  documented falsification of the hypothesis with evidence.

---

## Schedule & first executable node

- **First executable node: P0-B** (canonical skeleton & normalization). It is the
  sole root; every downstream node consumes its representation. P0-A's *raw parsing*
  sub-step may begin in parallel with P0-B's *spec* sub-step, but P0-A's exit
  condition (normalized reference) requires P0-B. See `04-DECISIONS.md` ADR-002.
- P0-A and P0-C parallelize after P0-B. P0-F and P0-G parallelize after P0-E.

---

_Created: P0 bootstrap. Status: ACTIVE. Derives from `02-SRS.md`._
