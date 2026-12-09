# Shared settings contract

Version: 0.1. This defines configuration semantics; no loader or sync service is implemented.

Use the public [example](../settings.example.yaml) as a starting point and validate its parsed YAML object against [the JSON Schema](../settings.schema.json). Keep actual settings outside the public repository in user-controlled private host storage. Never put credentials, personal context, or real repository lists in the sample.

```yaml
language:
  explain: vi
  publish: en
skills:
  review-pr:
    mode: auto
```

`language.explain` applies to chat explanations and digests across skills. `language.publish` applies to outgoing artifacts, comments, and review summaries. Identifiers, paths, code, and error strings remain unchanged. The example language pair is illustrative, not a record of a user's private configuration.

Resolve each field independently: explicit invocation override > private shared setting > skill fallback. Review-pr fallbacks are `explain: vi`, `publish: en`, `mode: auto`. Overrides are `lang` -> explain, `post` -> publish, and `mode` -> review mode. Overrides apply only to the current invocation; do not rewrite private settings implicitly. Reject unknown options, invalid modes, or unsupported language values with a concise clarification rather than silently choosing a different value. An absent private configuration uses fallbacks; an unreadable or invalid one must be reported.

Language values are language tags such as `vi`, `en`, or `en-US`; the schema checks their basic shape, not host translation support. Mode values are `auto`, `solo`, and `duo`.

These settings grant no permissions. In particular, `post: en` is never a send command. The explicit publication boundary cannot be disabled through this schema.
