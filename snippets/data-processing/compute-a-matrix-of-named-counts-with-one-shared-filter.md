---
title: "Compute a Matrix of Named Counts with One Shared Filter"
snippet_type: recipe
use_cases:
  - data-transformation
  - observability
tags: [grouping-and-ranking, aggregation]
tested_python:
  - "3.14"
dependencies: []
related:
  - infer-metric-column-types-across-sparse-rows.md
  - ../observability-operations/collect-validated-metric-specifications-from-explicit-classes.md
---

# Compute a Matrix of Named Counts with One Shared Filter

## Idea and Problem

Build one report row per group and count several named conditions after a single shared eligibility check per item.

A zero means no qualifying item matched. A missing measurement is different:
if a condition reports unavailable data, discard that cell's partial count and
finish the other columns. The next group starts with all columns enabled.

## When to Use

Use this for one-pass groups with overlapping conditions, such as counts of
late and incomplete records among accepted submissions. A record can match
both conditions. Use mutually exclusive buckets instead when column totals
must add up to the number of eligible records.

## Implementation

```python
from collections.abc import Callable, Iterable, Mapping
from dataclasses import dataclass


class CountUnavailable(Exception):
    """The input cannot support this count for the current group."""


def count_matrix[T](
    groups: Mapping[str, Iterable[T]],
    conditions: Mapping[str, Callable[[T], bool]],
    *,
    include: Callable[[T], bool],
) -> dict[str, dict[str, int | None]]:
    report = {}
    for group, items in groups.items():
        row: dict[str, int | None] = dict.fromkeys(conditions, 0)
        for item in items:
            if not include(item):
                continue
            for name, matches in conditions.items():
                total = row[name]
                if total is None:
                    continue
                try:
                    matched = matches(item)
                except CountUnavailable:
                    row[name] = None
                else:
                    if matched:
                        row[name] = total + 1
        report[group] = row
    return report
```

## Example

```python
@dataclass(frozen=True)
class Entry:
    accepted: bool
    days_late: int | None
    complete: bool


def late(entry: Entry) -> bool:
    if entry.days_late is None:
        raise CountUnavailable
    return entry.days_late > 0


groups = {
    "morning": iter((Entry(True, 2, False), Entry(True, None, False))),
    "evening": iter((Entry(False, None, False), Entry(True, 1, True))),
    "night": (),
}
report = count_matrix(
    groups,
    {"late": late, "incomplete": lambda entry: not entry.complete},
    include=lambda entry: entry.accepted,
)
assert report == {
    "morning": {"late": None, "incomplete": 2},
    "evening": {"late": 1, "incomplete": 0},
    "night": {"late": 0, "incomplete": 0},
}
```

## Trade-offs and Limitations

Only a condition raising `CountUnavailable` disables a cell. Filter failures,
iteration failures and unexpected errors propagate without returning a report.
Already consumed input cannot be rolled back.

Keep the mappings stable and predicates side-effect free. For constant-time
predicates the work is linear in input size plus one pass over the columns
per accepted item and per group. Only the output matrix needs to be retained.

## Related Snippets

<!-- catalog:related:start -->
- [Infer Metric Column Types Across Sparse Rows](infer-metric-column-types-across-sparse-rows.md)
- [Collect Validated Metric Specifications from Explicit Classes](../observability-operations/collect-validated-metric-specifications-from-explicit-classes.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Grouping and ranking](README.md#grouping-and-ranking)
<!-- catalog:related:end -->
