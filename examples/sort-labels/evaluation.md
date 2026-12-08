# Synthetic evaluation: sort labels

All cases in [cases.json](cases.json) are invented. This is a small contract evaluation, not a benchmark or a claim of cross-platform compatibility.

## Reproduce in a host

1. Load [the skill](../../skills/sort-labels/SKILL.md) in the host being evaluated.
2. For each case, submit only its `input` as JSON. Keep `expected` hidden from the executor and use a fresh context for each case.
3. Parse the response as JSON and compare it with `expected`. Array order matters; JSON object key order does not.
4. For successful arrays, also check item counts, exact duplicate counts, and adjacent-pair ordering.
5. Separately check that a missing input prompts for a list and malformed JSON produces an explanation without a sorted result. These cases are not represented by the parsed JSON fixture format.

Record host/model version, date, case IDs, pass/fail, and deviations when running a host evaluation. Publish only independently synthetic inputs and results, with no account details or private environment information.

## Current validation and limits

The fixture expectations can be checked deterministically using a JSON parser, ASCII validation, and lexicographic sorting. That establishes the fixture's consistency, not whether a model follows the skill reliably.

On 2026-12-08, a local Python check matched all 16 expected results and verified item preservation and ordering for successful cases. Skill-format validation and repository-relative link checks also passed. This was a fixture check, not a model execution test.

Cross-host and independent model evaluations are pending. No runtime, adapter, or automated host evaluation is supplied by this example.
