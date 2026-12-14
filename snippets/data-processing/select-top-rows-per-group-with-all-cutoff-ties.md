---
title: "Select Top Rows per Group with All Cutoff Ties"
snippet_type: recipe
use_cases:
  - data-transformation
tags: [grouping-and-ranking, top-k]
tested_python:
  - "3.14"
dependencies: []
related:
  - report-competition-ranks-for-tied-scores.md
  - select-one-record-per-key-with-an-explicit-ranking-rule.md
---

# Select Top Rows per Group with All Cutoff Ties

## Idea and Problem

Select the highest scoring rows in each group without discarding any row tied at its cutoff.

Find the score of the last available qualifying position in each group,
counting repeated scores separately. Then scan the original rows for scores
at or above their group's cutoff. This keeps input order even across
interleaved groups. Two tied leaders fill two places, not one.

## When to Use

Use this when the target number of observations per group can be
exceeded to include ties. Pass a list of tuples containing a string
group name and an integer score, plus a positive limit. Returned
indices start at zero. Groups smaller than the limit keep all rows.

## Implementation

```python
from collections import defaultdict


def shortlist(rows: list[tuple[str, int]], limit: int) -> list[int]:
    if type(limit) is not int:
        raise TypeError("expected an integer limit")
    if limit < 1:
        raise ValueError("limit must be positive")
    if not isinstance(rows, list):
        raise TypeError("expected a list of rows")
    groups: defaultdict[str, list[int]] = defaultdict(list)
    for row in rows:
        if not isinstance(row, tuple) or len(row) != 2:
            raise TypeError("expected a pair")
        group, score = row
        if type(group) is not str or type(score) is not int:
            raise TypeError("expected a string group and an integer score")
        groups[group].append(score)

    cutoffs = {}
    for group, scores in groups.items():
        scores.sort(reverse=True)
        cutoffs[group] = scores[min(limit, len(scores)) - 1]
    return [i for i, (group, score) in enumerate(rows) if score >= cutoffs[group]]
```

## Example

```python
rows = [("a", 8), ("b", 2), ("a", 9), ("a", 8), ("b", 5), ("a", 7)]
assert shortlist(rows, 2) == [0, 1, 2, 3, 4]
assert shortlist(rows, 1) == [2, 4]
assert shortlist([("a", 9), ("a", 9), ("a", 8)], 2) == [0, 1]
assert shortlist([], 3) == []
```

## Trade-offs and Limitations

Temporary score lists use linear space. Sorting a group of size `m`
takes up to `O(m log m)` comparisons. A tie can admit an entire group,
so this cannot enforce a hard capacity. Use a deterministic secondary
key for a strict quota, or a partitioned rank in a database when the
records already live there.

## Related Snippets

<!-- catalog:related:start -->
- [Report Competition Ranks for Tied Scores](report-competition-ranks-for-tied-scores.md)
- [Select One Record per Key with an Explicit Ranking Rule](select-one-record-per-key-with-an-explicit-ranking-rule.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Grouping and ranking](README.md#grouping-and-ranking)
<!-- catalog:related:end -->
