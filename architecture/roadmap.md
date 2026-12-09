# Roadmap

This is a staged proposal, not a delivery schedule.

## Foundation v0.1 — current

Deliver README, INDEX, architecture principles and overview, this roadmap, an initial skill standard, contribution guidance, and a license.

Completion: documents agree on scope, relative links resolve, examples are synthetic, and publication contains no private context.

## Reusable skills — initial example available

Design one small skill using the standard and a synthetic fixture.

The first example is [sort-labels](../skills/sort-labels/SKILL.md), with [synthetic fixtures and an evaluation procedure](../examples/sort-labels/evaluation.md). The [review-pr skill](../skills/review-pr/SKILL.md) now specifies evidence-based review, shared settings, optional independent review, and an explicit publication boundary. Its [synthetic scenarios](../examples/review-pr/evaluation.md) are available. Independent host evaluation remains pending.

Completion: inputs, outputs, failure behavior, and quality checks are explicit; another reader can reproduce the example without private data or credentials.

## Portability evaluation — proposed

Try the same synthetic task in at least two host environments.

Completion: record reproducible synthetic setup, observed differences, limitations, and any adapter requirements. Do not claim universal compatibility.

## Composition — proposed

Introduce a generic workflow only after individual skills work independently.

Completion: handoffs, stop conditions, user authorization, and recovery behavior are explicit and evaluated with synthetic cases.

## Optional infrastructure — deferred

Consider adapters, automated checks, storage, or orchestration only when prior stages expose a concrete gap.

Completion: a small proposal explains the need, alternatives, privacy boundary, maintenance cost, and evidence for the selected approach.

Real experiments and internal workflows remain private at every stage. Public evaluation fixtures and records must be independently synthetic.
