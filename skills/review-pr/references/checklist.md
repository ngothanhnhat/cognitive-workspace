# Review checklist

Apply checks relevant to the change; record material gaps rather than requiring every category on every PR.

| Area | Questions |
| --- | --- |
| Intent and scope | Does the behavior meet the stated requirement? Are unrelated changes hiding functional changes? |
| Correctness | Main path, boundaries, empty/invalid inputs, errors, retries, state transitions, and existing behavior? |
| Design | Appropriate responsibilities, clear contracts, understandable complexity, and consistency with repository rules? |
| Reuse and extension | Is an existing function suitable in behavior, validation, side effects, and error handling? Which callers would an extension affect? |
| Security/privacy | Authentication, authorization, trust boundaries, input handling, injection, secret exposure, sensitive logs, and business-logic abuse? |
| Concurrency | Races, deadlocks, atomicity, duplicate work, and ordering assumptions? |
| Data/performance | Query plans, N+1, indexes, resource limits, migrations, locking, compatibility, rollback or data recovery where relevant? |
| Tests | Would assertions catch the suspected regression? Are important behaviors verified? CI success alone is insufficient evidence. |
| UI/API | User-visible behavior, accessibility, error states, contract compatibility, and appropriate manual evidence? |
| Dependencies/docs | Manifest and lockfile changes, vulnerable or unnecessary dependencies, configuration and documentation changes? |

## Reuse / extend / create

Search for equivalent implementations and read their callers before proposing reuse. Reuse when contracts align; extend when the responsibility remains coherent and existing callers retain their promised behavior; create a separate function when semantics differ. Similar-looking code alone is not evidence of a defect. Avoid abstractions with unrelated flags or coupling. Identify the existing symbol and specific maintenance or behavioral impact in any finding.

## Public research basis

These are sources of guidance, not host permissions or universal organization-specific thresholds:

- [Google: what to look for](https://google.github.io/eng-practices/review/reviewer/looking-for.html): design, behavior, complexity, tests, and context.
- [Google: review standard](https://google.github.io/eng-practices/review/reviewer/standard.html): evidence and code health over perfection or personal preference.
- [Google: comments](https://google.github.io/eng-practices/review/reviewer/comments.html): explain reasoning and distinguish required changes from suggestions.
- [GitHub: reviewing changes](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request): PR context, dependencies, and review decisions.
- [OWASP: secure review](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html): security and business-logic analysis.
- [GitLab: database review](https://docs.gitlab.com/development/database_review/): migrations, queries, and recovery. Its operational thresholds are specific to GitLab, not defaults here.
