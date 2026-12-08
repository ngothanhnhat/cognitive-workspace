# Architecture principles

Status: Foundation v0.1.

1. **Personal-first.** Optimize for an individual's work and control. Multi-user administration is outside the initial scope.
2. **Project-independent.** Define reusable contracts without real project names, repositories, business rules, or operational details.
3. **Model- and platform-independent.** Express core behavior in plain text. Isolate future provider-specific behavior in optional adapters.
4. **Privacy by design.** Keep private context outside the public repository. Publication must never depend on remembering to redact a copied real record.
5. **Progressive context.** Use the index, select a relevant skill, then load only its required references. Avoid loading the entire workspace by default.
6. **Explicit contracts.** State inputs, outputs, dependencies, permitted effects, uncertainty, and completion checks.
7. **Human control.** A skill does not grant credentials or authority. Respect the user's scope and the host's permissions; request missing authorization before consequential actions.
8. **Composable simplicity.** Prefer small skills and readable files. Add infrastructure only when a demonstrated need justifies its cost.
9. **Evidence-led improvement.** Use synthetic, reproducible evaluations with stated limitations. Never present invented measurements as observed results.

When principles compete, preserve privacy and user control first, then choose the smallest design that meets the task.
