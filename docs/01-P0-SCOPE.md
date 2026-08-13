# 01 — P0 Scope: Continuous Motion Assessment Feasibility

> **Authority tier: 2 (P0 Scope).** Bounds what the P0 milestone may and may not
> touch. Derived from `00-FOUNDING.md`. The SRS (`02-SRS.md`) refines this into
> testable acceptance criteria.

## P0 objective

Prove — with reproducible evidence — that the founding hypothesis is technically
feasible: a continuous-motion assessment pipeline that takes a reference motion
(AIST++-derived) and a user-captured sequence, and produces a quality judgement that
**cannot be defeated by static-pose reproduction**.

P0 is a **technical validation milestone only**. It is not a product. It does not
ship to users.

## In scope for P0

- Ingestion of AIST++ reference motion into a usable canonical representation.
- A canonical skeleton definition and a normalization procedure (retargeting,
  scale, translation, orientation, frame-rate).
- A user pose-sequence capture path (synthetic/recorded proxies are acceptable for
  P0; a live capture device is not required).
- Temporal alignment between reference and user sequences (robust to overall speed
  differences).
- Motion-feature extraction capturing the *time-varying* character of motion
  (velocity, acceleration, trajectory, phase, continuity — not just joint angles).
- A continuous motion quality assessment that produces a score/judgement over the
  full sequence.
- An anti-pose-cheating / continuity validation mechanism that explicitly detects
  "static key poses with gaps" and rejects it.
- An end-to-end validation matrix with the six mandated test cases.

## Out of scope for P0 (binding)

Per `00-FOUNDING.md`. Repeated here for operational clarity — an agent encountering
any of these should treat them as forbidden unless a change request is approved:

- production UI · authentication · social features · subscriptions
- skill trees · digital-avatar product experiences
- multiple dance genres (P0 targets a single genre/motion subset)
- LLM coaching
- large-scale model training (P0 uses classical / lightweight methods or small
  pretrained components; no large-scale training runs)

## The critical assessment requirement

This is the single most important constraint in P0. It is non-negotiable.

> The system must assess a **time-varying motion sequence**, not a collection of
> isolated poses.

A candidate implementation that can be defeated by reproducing a small number of
static key poses **does NOT satisfy P0**, regardless of how well it scores on other
dimensions.

The assessment design must consider, where appropriate:

| Dimension | Why it matters for continuous motion |
|-----------|--------------------------------------|
| geometry | spatial correctness of posture over time |
| trajectory | the path joints/limbs trace, not just endpoints |
| timing | when movements occur relative to the reference |
| velocity | how fast motion happens — distinguishes motion from stillness |
| acceleration | the dynamics of onset/cessation; jerk signatures |
| amplitude | full extent of movement — catches reduced-effort mimicry |
| phase | where in the motion cycle the user is |
| continuity | whether motion flows or stalls into freezes |
| pauses | detecting unnatural stillness between poses |
| movement order | sequence of movements must match, not just the set |

A design that weights only geometry/pose will fail the anti-cheat requirement by
construction. The feature set MUST include time-derivative and continuity features.

## P0 success (summary)

P0 succeeds when the validation matrix (`02-SRS.md`) is satisfied with recorded
evidence, AND the anti-pose-cheating mechanism demonstrably rejects the
"key-poses-with-pauses" attack. Detailed acceptance criteria live in the SRS; the
milestone gate lives in `docs/gates/P0-GATE.md`.

## Dependencies & assumptions

- AIST++ data is available and its licence permits this use (open item, see
  `04-DECISIONS.md` and `05-RISKS.md`).
- A single dance genre / motion subset is sufficient to validate the hypothesis.
- Capture quality sufficient to extract a skeleton is assumed available via proxy
  for P0.

---

_Created: P0 bootstrap. Status: ACTIVE. Derives from `00-FOUNDING.md`._
