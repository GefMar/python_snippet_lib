---
title: "Diff Flat Records Without Confusing Null and Absence"
snippet_type: recipe
use_cases:
  - data-transformation
  - validation
tags: [joins-and-diffs, missing-values]
tested_python:
  - "3.14"
dependencies: []
related:
  - profile-absent-null-and-populated-fields-in-sparse-records.md
  - ../configuration-serialization/render-a-stable-unified-diff-for-nested-json-values.md
---

# Diff Flat Records Without Confusing Null and Absence

## Idea and Problem

Compare two complete flat records and separate added, removed and changed fields while preserving explicit nulls and scalar types.

Membership, not a default value, identifies whether a field exists.
For a shared key, compare types before comparing values because Python
considers `False` equal to zero. Save both values for each replacement
so the report can also describe the reverse change.

## When to Use

Use this for two complete snapshots with string keys and values limited
to strings, integers, booleans and `None`. The output is a triple of
dictionaries: additions with new values, removals with old values and
changes with `(old, new)` pairs. An omitted key in the second snapshot
means removal, not a partial update.

## Implementation

```python
type Cell = str | int | bool | None


def record_diff(
    before: dict[str, Cell], after: dict[str, Cell]
) -> tuple[dict[str, Cell], dict[str, Cell], dict[str, tuple[Cell, Cell]]]:
    for row in (before, after):
        for key, value in row.items():
            if type(key) is not str or (value is not None and type(value) not in (str, int, bool)):
                raise TypeError("expected text keys and simple scalar values")

    added = {k: v for k, v in after.items() if k not in before}
    removed = {k: v for k, v in before.items() if k not in after}
    changed = {}
    for key, old in before.items():
        if key in after:
            new = after[key]
            if type(old) is not type(new) or old != new:
                changed[key] = (old, new)
    return added, removed, changed
```

## Example

```python
before = {"old": None, "flag": False, "note": "ok", "count": 1}
after = {"new": None, "flag": 0, "note": None, "count": 1}
added, removed, changed = record_diff(before, after)
assert added == {"new": None}
assert removed == {"old": None}
assert set(changed) == {"flag", "note"}
old, new = changed["flag"]
assert old is False and type(new) is int and new == 0
assert changed["note"] == ("ok", None)
```

## Trade-offs and Limitations

Expected work is linear in the two record sizes for ordinary hash keys
and small scalar values. The report stores changed fields, not unchanged
ones or ordering changes. It is not a recursive comparison, a patch
format or a merge policy. Nested values and floats require their own
comparison rules and are rejected.

## Related Snippets

<!-- catalog:related:start -->
- [Profile Absent, Null and Populated Fields in Sparse Records](profile-absent-null-and-populated-fields-in-sparse-records.md)
- [Render a Stable Unified Diff for Nested JSON Values](../configuration-serialization/render-a-stable-unified-diff-for-nested-json-values.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Joins and diffs](README.md#joins-and-diffs)
<!-- catalog:related:end -->
