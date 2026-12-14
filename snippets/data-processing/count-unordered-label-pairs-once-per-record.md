---
title: "Count Unordered Label Pairs Once per Record"
snippet_type: recipe
use_cases:
  - data-transformation
  - observability
tags: [grouping-and-ranking, co-occurrence, itertools]
tested_python:
  - "3.14"
dependencies: []
related:
  - encode-nullable-labels-with-stable-first-seen-codes.md
  - count-directed-transitions-without-crossing-session-boundaries.md
---

# Count Unordered Label Pairs Once per Record

## Idea and Problem

Count how many records contain each pair of distinct labels without inflating the result when a label repeats in a record.

A set removes duplicate labels within one record. Sort that set before
forming pairs so that both input orders produce the same counter key.
Each combination of two distinct labels then contributes exactly one
to the count for the current record.

## When to Use

Use this for tags on documents or items in baskets when co-occurrence
matters more than quantity, sequence or adjacency. Supply an iterable
of lists or tuples of string labels. Labels compare literally. Each pair
is ordered lexicographically, and only observed pairs are stored.

## Implementation

```python
from collections import Counter
from collections.abc import Iterable
from itertools import combinations


def pair_support(records: Iterable[list[str] | tuple[str, ...]]) -> Counter[tuple[str, str]]:
    counts: Counter[tuple[str, str]] = Counter()
    for labels in records:
        if not isinstance(labels, (list, tuple)) or any(type(label) is not str for label in labels):
            raise TypeError("expected a list or tuple of string labels")
        counts.update(combinations(sorted(set(labels)), 2))
    return counts
```

## Example

```python
baskets = [
    ("tea", "milk", "tea", "bread"),
    ("milk", "tea"),
    ("tea", "tea"),
    (),
]
counts = pair_support(iter(baskets))
assert counts[("milk", "tea")] == 2
assert counts[("tea", "tea")] == 0
assert counts == {("bread", "milk"): 1, ("bread", "tea"): 1, ("milk", "tea"): 2}
```

## Trade-offs and Limitations

A record with `k` distinct labels produces `k * (k - 1) / 2` updates.
One very wide record can dominate the runtime. Storage includes the
current distinct labels and all observed pairs. If only a few pairs
matter, test those pairs against each record's label set instead.
Raw counts alone do not measure association strength.

## Related Snippets

<!-- catalog:related:start -->
- [Encode Nullable Labels with Stable First-Seen Codes](encode-nullable-labels-with-stable-first-seen-codes.md)
- [Count Directed Transitions Without Crossing Session Boundaries](count-directed-transitions-without-crossing-session-boundaries.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Grouping and ranking](README.md#grouping-and-ranking)
<!-- catalog:related:end -->
