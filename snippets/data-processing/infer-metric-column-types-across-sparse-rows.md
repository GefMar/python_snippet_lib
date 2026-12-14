---
title: "Infer Metric Column Types Across Sparse Rows"
snippet_type: recipe
use_cases:
  - data-transformation
  - validation
tags: [tables-and-columns, type-inference]
tested_python:
  - "3.14"
dependencies: []
related:
  - profile-absent-null-and-populated-fields-in-sparse-records.md
  - ../storage-databases/plan-an-additive-sqlite-column-projection.md
---

# Infer Metric Column Types Across Sparse Rows

## Idea and Problem

Infer each metric's exact scalar type and whether it can be missing by examining the entire batch, not just its first row.

Count non-null observations for each field. A count smaller than the
final number of rows means at least one observation was absent or null.
This works even when a metric first appears near the end. Use the first
non-null value as type evidence, rejecting any later disagreement rather
than silently widening a column.

## When to Use

Use this to inspect a finite iterable of string-keyed dictionaries before
choosing a storage schema. Values may be integers, floats, booleans,
strings or `None`. Each result pair contains the observed Python type
and a nullable flag. An all-null field has no inferred type. Booleans
are not integer measurements and this policy does not mix integers
and floats.

## Implementation

```python
from collections import Counter
from collections.abc import Iterable


def metric_columns(
    rows: Iterable[dict[str, object]],
) -> dict[str, tuple[type | None, bool]]:
    kinds: dict[str, type | None] = {}
    observed: Counter[str] = Counter()
    size = 0
    for row in rows:
        size += 1
        for name, value in row.items():
            if type(name) is not str:
                raise TypeError("expected a string column name")
            previous = kinds.setdefault(name, None)
            if value is None:
                continue
            kind = type(value)
            if kind not in (int, float, bool, str):
                raise TypeError(f"unsupported value for {name} at row {size}")
            if previous is not None and kind is not previous:
                raise ValueError(f"type conflict for {name} at row {size}")
            kinds[name] = kind
            observed[name] += 1
    return {name: (kind, observed[name] < size) for name, kind in kinds.items()}
```

## Example

```python
rows = [
    {"count": 0, "delay": None},
    {"count": 3, "active": False, "delay": 1.5},
    {"count": 1, "note": None},
]
assert metric_columns(iter(rows)) == {
    "count": (int, False),
    "delay": (float, True),
    "active": (bool, True),
    "note": (None, True),
}
assert "active" not in rows[0]

try:
    metric_columns([{"count": 1}, {"count": True}])
except ValueError as error:
    conflict = str(error)
else:
    raise AssertionError("mixed boolean and integer data")
assert conflict == "type conflict for count at row 2"
```

## Trade-offs and Limitations

The input is read once without modifying any row. Counters and types
take space proportional to the number of distinct fields. An empty
batch gives an empty result, and a type conflict stops the scan without
returning a partial schema. This describes observed values, not future
guarantees. Decide storage widths, nonfinite number handling and defaults
separately before writing data.

## Related Snippets

<!-- catalog:related:start -->
- [Profile Absent, Null and Populated Fields in Sparse Records](profile-absent-null-and-populated-fields-in-sparse-records.md)
- [Plan an Additive SQLite Column Projection](../storage-databases/plan-an-additive-sqlite-column-projection.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Tables and columns](README.md#tables-and-columns)
<!-- catalog:related:end -->
