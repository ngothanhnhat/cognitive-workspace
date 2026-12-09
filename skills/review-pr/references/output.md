# Review output contract

## Findings for an AI coding agent

Use one issue per comment and retain IDs across rounds. Omit fields only when doing so loses no actionable information.

```text
[R1][P2][Issue] <Actionable title>

Location: <file, line range, symbol, reviewed commit>
Problem: <trigger, actual behavior, impact>
Evidence: <implementation, caller, or observed check>
Required outcome: <desired behavior>
Constraints: <behavior to preserve and scope>
Acceptance checks: <observable conditions that establish correctness>
```

No separate Test cases section is required. Acceptance checks can describe regression scenarios. Do not prescribe an implementation unnecessarily.

| Level | Meaning | Default treatment |
| --- | --- | --- |
| P0 Critical | Severe widespread outage, data loss, or critical security impact | Block; immediate attention |
| P1 High | Main functionality broken, serious regression, or major realistic risk | Fix before merge |
| P2 Medium | Narrower defect or evidenced maintainability impact | Fix by default; defer only with explicit acceptance |
| P3 Low | Small clarity, organization, or consistency improvement | Nonblocking |

Severity reflects impact, not repair effort or uncertainty. `Issue` is evidenced; `Suggestion` is optional; `Question` seeks missing information. Use `[R2][Question]` without a speculative severity. Reuse suggestions are not automatically P2: justified equivalent code can be left alone, or discussed as a nonblocking P3 suggestion.

The implementing agent's response contract is `R1 -> change -> verification result -> status`. Record `Not run` when a check was not executed. Reviewing does not authorize the reviewer to implement the fix.

## PR summary

Include:

- Repository/PR and reviewed base/head commits.
- Requested/effective mode, reason, and completed reviewers.
- Scope, exclusions, and findings by priority.
- Recommended PR action and rationale referencing finding IDs.
- Actual verification and outstanding limitations.

| Action | Recommendation condition |
| --- | --- |
| Request changes | Verified findings require correction before merge |
| Comment | Important clarification, incomplete evidence, or scope prevents a conclusive approval |
| Approve | Scope is sufficiently reviewed and no unresolved blocking issues remain |

These are recommendations until the user authorizes publication. P3 suggestions do not by themselves block approval. A question is not a verified bug. `Approve` never authorizes merging.

Show the exact publication-language summary and inline comments before sending. The explanation-language digest may be shorter, especially on mobile, but is not a substitute for the outgoing preview.
