# 05 — Risk Register

> **Authority tier: 5 (Milestone Gate / Risk).** Risks that may block or degrade the
> P0 claim. Each risk has an ID, likelihood, impact, severity (P0/P1/P2), and
> mitigation/owner. Severity P0 = blocks the milestone; P1 = materially degrades;
> P2 = acceptable/monitored.

| ID | Risk | Likelihood | Impact | Sev | Mitigation | Owner |
|----|------|-----------|--------|-----|------------|-------|
| R1 | AIST++ licence does not permit this use, or provenance cannot be established | Low | High | **P0** | Confirm licence before P0-A (open decision O-006). If blocked, use a licence-clear synthetic reference and document the substitution as a scope change. | human |
| R2 | Anti-cheat (P0-G) cannot reject a sophisticated static-pose attack | Med | High | **P0** | This is the hypothesis itself. If VM-2 cannot be rejected after O-004 calibration, the hypothesis is *falsified* — record evidence and report at the gate, do not silently weaken the check. | P0-G |
| R3 | DTW alignment fails or misaligns on realistic capture noise / fast motion | Med | Med | P1 | Validate on VM-4 speed-perturbed cases first; add cost-function iteration (O-002). If persistent, document alignment limits as a P0 boundary. | P0-D |
| R4 | Score thresholds calibrated on one motion do not generalise | High | Low | P2 | P0 validates on a single motion subset by design (in-scope). Generalisation is explicitly post-P0. Document as a known P0 boundary. | P0-F |
| R5 | Proxy user capture (transforms of reference) does not represent real capture quality | Med | Med | P1 | Acceptable for P0 hypothesis (assessment, not capture). If O-005 decides a real estimator is needed, escalate as a scope change. Capture realism is a post-P0 concern. | P0-C / human |
| R6 | Scope creep into product features (UI, genres, coaching) | Med | Med | P2 | Governance guards: authority order + `00-FOUNDING.md` non-goals + change-request process. Any agent implementing a non-goal without approval is in violation. | governance |
| R7 | Normalization invariance leaks (e.g., facing ambiguity, root-frame choice) | Med | Med | P1 | P0-B invariance unit tests on synthetic perturbations (scale/translation/rotation/fps) must pass before exit. | P0-B |
| R8 | Continuity feature (windowed energy) confuses intentional musical pauses with cheating | Med | Med | P1 | Distinguish *brief* intentional pauses (within tolerance) from *unnatural* gaps (VM-2). Calibrate via O-004; document the threshold rationale. | P0-G |
| R9 | Single-agent markdown state kernel has no lease/quota enforcement → concurrent-write corruption if multi-agent introduced | Low | Med | P2 | P0 is single-agent. If multi-agent arrives, migrate to a real LoopX kernel (ADR-003) before parallel execution. | governance |
| R10 | Evidence artifacts (plots, npz) bloat the repo or contain private paths | Low | Low | P2 | `.gitignore` excludes large data/arrays; `docs/evidence/README.md` defines a small-artifact convention; public/private boundary check before commit. | governance |

## Risk review cadence
- Reviewed at each node exit (node owner checks for new/changed risks).
- P0/P1 risks blocking a node are escalated per `AGENTS.md` stop conditions.
- New risks discovered during execution are appended here with an ID.

---

_Created: P0 bootstrap. Status: ACTIVE._
