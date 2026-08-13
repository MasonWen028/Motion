# 00 — Founding & Product Hypothesis

> **Authority tier: 1 (Founding/Product Hypothesis).** This is the highest authority
> document in the repository. No lower layer may silently contradict it. Any change
> to the hypothesis or non-goals requires an explicit, documented change request and
> human approval.

## What Fenric Motion is

Fenric Motion is an independent research/engineering project investigating whether a
reference dance motion and a user-captured motion sequence can be compared on the
basis of **continuous movement quality** — not isolated pose similarity.

The motivating failure mode is explicit: a system that scores "did the user hit the
key poses" can be defeated by a user who freezes into each pose and skips the motion
in between. That is the failure this project exists to prevent.

## Product hypothesis (the founding claim under test)

> Given a reference dance motion derived from AIST++ and a user's captured motion
> sequence, the system can evaluate **continuous movement quality** rather than
> isolated pose similarity, and can reliably **reject attempts that merely reproduce
> key poses without performing the motion continuously**.

Everything in this repository exists to validate, refine, or falsify that claim. If
a design choice does not serve this hypothesis, it does not belong in P0.

## Founding principles

1. **Motion is a time-varying signal, not a set of snapshots.** Any assessment that
   reduces a sequence to a handful of frame-level pose comparisons is structurally
   incapable of satisfying the hypothesis and is rejected by default.
2. **Evidence over assertion.** No claim of capability is accepted without
   reproducible evidence. Agent judgement is not verification.
3. **Lower layers obey higher layers.** The authority order (see `AGENTS.md`) is
   enforced. Implementation never silently overrides scope or architecture.
4. **P0 is validation, not product.** The milestone exists to prove the assessment
   approach works. Productisation is explicitly deferred.
5. **Provenance matters.** AIST++ has a licence; data lineage is recorded. Unresolved
   licensing risk is a stop condition, not a footnote.

## Non-goals (explicitly out of scope for the founding phase)

These are deferred unless a documented change request is approved AND they become
strictly necessary to validate P0:

- production UI
- authentication
- social features
- subscriptions
- skill trees
- digital-avatar product experiences
- multiple dance genres
- LLM coaching
- large-scale model training

This list is binding. An agent that begins implementing any of the above without an
approved change request is in violation of the founding authority.

## Relationship to other work

This is an **independent** project. It does not reuse or modify any existing Fitness
project. Cross-pollination of ideas is fine; code/state reuse is not, unless
explicitly approved.

## Change control

Amendments to this document require:

1. A filed change request (recorded in `docs/04-DECISIONS.md`).
2. Human approval at a gate.
3. A cascade check: any downstream document (scope, SRS, architecture) that the
   amendment invalidates must be updated in the same change set.

---

_Created: P0 bootstrap. Status: ACTIVE._
