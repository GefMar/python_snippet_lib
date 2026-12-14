---
title: "Profile Absent, Null and Populated Fields in Sparse Records"
snippet_type: recipe
use_cases:
  - data-transformation
  - validation
tags: [records-and-schemas, missing-values]
tested_python:
  - "3.14"
dependencies: []
related:
  - align-uneven-nullable-columns-without-losing-the-presence-bit.md
  - merge-bounded-row-batches-with-a-first-seen-schema-union.md
---

# Profile Absent, Null and Populated Fields in Sparse Records

## Idea and Problem

Distinguish omitted fields from explicit nulls and real values in one pass over sparse records.

Count each field whenever it appears and count its explicit nulls separately.
Subtracting the appearance count from the final row count captures every
omission, including rows read before a field was first seen. No placeholder
cells need to be inserted.

## When to Use

Use this to profile a finite stream of string-keyed dictionaries before
filling missing entries or loading a rectangular table. For each observed
field the result gives `(absent, null, populated)` counts in first-seen
field order. Only `None` is null; zero, false and empty strings are
populated values.

## Implementation

```python
from collections import Counter
from collections.abc import Iterable


def field_profile(records: Iterable[dict[str, object]]) -> dict[str, tuple[int, int, int]]:
    rows = 0
    present: Counter[str] = Counter()
    nulls: Counter[str] = Counter()
    for record in records:
        rows += 1
        for key, value in record.items():
            present[key] += 1
            if value is None:
                nulls[key] += 1
    return {key: (rows - count, nulls[key], count - nulls[key]) for key, count in present.items()}
```

## Example

```python
rows = [
    {"level": 0},
    {},
    {"level": None, "active": False},
    {"active": None, "note": ""},
]
profile = field_profile(iter(rows))
assert profile["level"] == (2, 1, 1)
assert profile["active"] == (2, 1, 1)
assert profile["note"] == (3, 0, 1)
assert field_profile([]) == {}
assert list(profile) == ["level", "active", "note"]
```

## Trade-offs and Limitations

Expected work grows with the number of records plus the number of entries
actually present. Storage grows with the distinct field names, so constrain
the vocabulary for uncontrolled inputs. A field absent from every record
cannot be discovered without an external schema. The profile does not
inspect nested values or validate their types.

## Related Snippets

<!-- catalog:related:start -->
- [Align Uneven Nullable Columns Without Losing the Presence Bit](align-uneven-nullable-columns-without-losing-the-presence-bit.md)
- [Merge Row Batches with a First-Seen Schema Union](merge-bounded-row-batches-with-a-first-seen-schema-union.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Records and schemas](README.md#records-and-schemas)
<!-- catalog:related:end -->
