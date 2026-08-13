# .loopx/backlog.md — P0 Execution DAG (Actionable Backlog)

> The P0 dependency-aware execution graph as an actionable backlog. Each node carries
> its spec summary; full specs live in `docs/03-ARCHITECTURE.md`. Pick the next
> unblocked, non-verified node in topological order.

## DAG (topological order)

```
P0-B → (P0-A ‖ P0-C) → P0-D → P0-E → (P0-F ‖ P0-G) → P0-H
```

## Node cards

### P0-B — Canonical skeleton & normalization  · `READY`
- **Objective:** canonical skeleton spec + deterministic normalization (scale/translation/orientation/fps invariant).
- **Deps:** none (root).
- **Acceptance:** invariance unit tests pass on synthetic perturbations.
- **Verification:** invariance tests (scale/translate/rotate/resample → ≈ identical normalized output).
- **Evidence:** test results, skeleton spec, invariance plot.
- **Exit:** invariance tests pass. (Open: O-001 joint set.)
- **First executable node.**

### P0-A — AIST++ reference-motion ingestion  · `BLOCKED`
- **Objective:** load AIST++ reference → canonical representation + provenance.
- **Deps:** P0-B. **Blocked by O-006 (licence).**
- **Acceptance:** pinned sample loads to canonical `(T,J,3)` + metadata; deterministic.
- **Verification:** unit test asserts shape/range/fps.
- **Evidence:** test output, sample ID, load command.
- **Exit:** ≥1 reference ingested with passing test.

### P0-C — User pose-sequence capture  · `BLOCKED`
- **Objective:** accept user sequence (proxy ok for P0) → canonical representation.
- **Deps:** P0-B. **Open O-005 (proxy vs real estimator).**
- **Acceptance:** proxy/real input normalized to canonical form, same contract as P0-A.
- **Verification:** unit test on proxy input.
- **Evidence:** test output, capture-source description.
- **Exit:** ≥1 user sequence captured with passing test.

### P0-D — Temporal alignment  · `BLOCKED`
- **Objective:** DTW warping path, robust to reasonable speed differences.
- **Deps:** P0-A, P0-C.
- **Acceptance:** speed-perturbed copy (≈0.8x/1.2x) aligns; gross mismatch fails gracefully.
- **Verification:** alignment test on perturbed sequence; warping-path sanity.
- **Evidence:** alignment test output, warping-path plot.
- **Exit:** speed-perturbed alignment passes (VM-4 prereq). (Open: O-002 cost space.)

### P0-E — Motion-feature extraction  · `BLOCKED`
- **Objective:** time-varying features: velocity, acceleration, continuity/phase (pose-only insufficient).
- **Deps:** P0-D.
- **Acceptance:** features include ≥ velocity + acceleration + continuity; deterministic; distinguish moving vs frozen.
- **Verification:** frozen segment → ≈0 velocity/accel + low continuity vs moving.
- **Evidence:** feature test output; velocity-over-time plot (moving vs frozen).
- **Exit:** feature tests pass; frozen-vs-moving distinguishable.

### P0-F — Continuous motion quality assessment  · `BLOCKED`
- **Objective:** continuous quality score + per-dimension breakdown over aligned seq.
- **Deps:** P0-D, P0-E.
- **Acceptance:** VM-1 score materially > VM-3 (amplitude) and > VM-6 (jerk).
- **Verification:** score-discrimination test.
- **Evidence:** score table across cases; discrimination test output.
- **Exit:** assessment discriminates VM-1 from VM-3/VM-6. (Open: O-003 fusion.)

### P0-G — Anti-pose-cheat / continuity validation  · `BLOCKED` · KEYSTONE
- **Objective:** detect static key-pose reproduction with gaps; reject it.
- **Deps:** P0-E, P0-F.
- **Acceptance:** VM-2 → REJECT; VM-1 → not rejected. Driven by continuity/pause features.
- **Verification:** anti-cheat test VM-2 FAIL, VM-1 pass.
- **Evidence:** anti-cheat test output VM-2 vs VM-1; pause/continuity trace on VM-2.
- **Exit:** VM-2 rejected, VM-1 not. **If VM-2 cannot be rejected → hypothesis falsified.** (Open: O-004 threshold.)

### P0-H — End-to-end validation matrix  · `BLOCKED`
- **Objective:** run VM-1..VM-6 end-to-end, record reproducible evidence.
- **Deps:** P0-F, P0-G.
- **Acceptance:** all six cases run; actual == expected (`02-SRS.md`); reproducible.
- **Verification:** re-run yields same verdicts; evidence files complete; commit SHA recorded.
- **Evidence:** six artifacts + matrix-summary table (case→expected→actual→PASS/FAIL).
- **Exit:** matrix complete with verdicts matching, OR documented falsification.

## Validation matrix reference (expected outcomes)

| ID | Condition | Expected |
|----|-----------|----------|
| VM-1 | correct continuous execution | PASS |
| VM-2 | key poses + unnatural pauses | **FAIL** (keystone) |
| VM-3 | correct seq, reduced amplitude | degradation/FAIL |
| VM-4 | correct, different overall speed | alignable; potentially PASS |
| VM-5 | incorrect movement order | FAIL |
| VM-6 | jerky/discontinuous | continuity degradation/FAIL |

---

_Created: P0 bootstrap. Status: ACTIVE. Full specs: `docs/03-ARCHITECTURE.md`._
