# Cognitive Workspace

An open-source, model-agnostic personal AI workspace for reusable skills, shared context, and efficient cross-platform workflows.

## Vision

Help individuals carry reusable ways of working across AI tools while keeping their own data under their control.

## Objectives

- Define small, portable skills with explicit inputs, outputs, and quality checks.
- Load only the context needed for the current task.
- Keep reusable knowledge separate from private project context.
- Improve through reproducible, synthetic evaluations.

## Start here

Read [INDEX.md](INDEX.md) for the documentation map, then the [architecture overview](architecture/overview.md) and [skill standard](standards/skill-standard.md).

**Status: Foundation v0.1 with instructional skills.** Try [sort-labels](skills/sort-labels/SKILL.md) with its [synthetic evaluation cases](examples/sort-labels/evaluation.md). No runtime, MCP server, orchestration engine, database, or provider integration is implemented. Portability is a design goal, not a verified compatibility claim.

Use [review-pr](skills/review-pr/SKILL.md) to draft evidence-backed PR reviews. Configure languages and review mode through [shared settings](standards/settings.md). The [mobile flow](guides/mobile-review.md) describes host requirements; mobile execution, private synchronization, and cross-host support are not implemented or verified.

## Public boundary

This repository contains generic specifications and synthetic examples only. Keep personal data, project information, private references, credentials, internal workflows, and real experiment records outside this repository, including its issues and pull requests.

See [CONTRIBUTING.md](CONTRIBUTING.md) before contributing. Licensed under [MIT](LICENSE).
