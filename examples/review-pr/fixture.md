# Synthetic PR: normalize imported labels

All names, paths, code, and revisions below are invented. No real repository or PR is referenced. Base: `synthetic-base`; head: `synthetic-head-1` (fixture labels, not Git SHAs).

Requirement: imports must trim surrounding whitespace, lowercase labels, and reject labels empty after normalization. Existing helper callers may intentionally accept an empty normalized string. Sorting is case-sensitive; “Archive” and “archive” are distinct labels.

Existing `src/labels.py` at both revisions:

```python
1 def normalize_label(value):
2     return value.strip().lower()
```

Existing caller `src/preview.py` uses `normalize_label(value)` and renders an empty result as an empty preview. Changing the helper to reject empty strings would break this contract.

Base `src/imports.py`:

```python
1 from .labels import normalize_label
2
3 def import_label(raw):
4     value = normalize_label(raw)
5     if not value:
6         raise ValueError("empty label")
7     return value
```

Proposed head `src/imports.py`:

```python
1 def import_label(raw):
2     if not raw:
3         raise ValueError("empty label")
4     return raw.strip().lower()
```

Proposed new `src/order.py`:

```python
1 def order_labels(labels):
2     return sorted(labels)
```

Proposed tests cover `import_label(" Amber ") == "amber"` and rejection of `""`; no whitespace-only import assertion is present. No CI execution result is supplied.

A subsequent synthetic head, `synthetic-head-2`, restores the base import implementation and adds a whitespace-only rejection assertion. The ordering code is unchanged.
