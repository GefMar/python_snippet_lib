---
title: "Compute Exact Group Means Excluding the Current Observation"
snippet_type: algorithm
use_cases:
  - data-transformation
tags: [features-and-scaling, leave-one-out, fractions]
tested_python:
  - "3.14"
dependencies: []
related:
  - flag-groupwise-numeric-outliers-with-iqr-fences.md
  - select-the-lower-weighted-median-of-bounded-integer-observations.md
---

# Compute Exact Group Means Excluding the Current Observation

## Idea and Problem

Compare each observation with the average of its peers without letting the observation influence its own reference value.

Accumulate a sum and count for each group. Subtract the current value once and reduce its group count by one. This excludes a single occurrence even when several rows have the same value.

## When to Use

Use this for descriptive comparisons within a fixed cohort, such as comparing each run time with the other runs of the same workload. Supply a stable list of string group labels and integer measurements. Results follow input order; a singleton has no peer mean.

## Implementation

```python
from collections import Counter
from fractions import Fraction


def peer_means(rows: list[tuple[str, int]]) -> list[Fraction | None]:
    totals: Counter[str] = Counter()
    counts: Counter[str] = Counter()
    for group, value in rows:
        if type(group) is not str or type(value) is not int:
            raise TypeError("expected a string group and an integer measurement")
        totals[group] += value
        counts[group] += 1
    return [
        Fraction(totals[group] - value, counts[group] - 1) if counts[group] > 1 else None
        for group, value in rows
    ]
```

## Example

```python
observations = [("a", 2), ("b", 0), ("a", 5), ("a", 2), ("c", -1), ("c", 0)]
references = peer_means(observations)
assert references == [Fraction(7, 2), None, Fraction(2), Fraction(7, 2), Fraction(0), Fraction(-1)]
assert peer_means([]) == []
```

## Trade-offs and Limitations

Two passes require a repeatable input. For ordinary keys the number of dictionary operations is linear, with storage per group plus the output. Exact fractions cost more for large totals. Removing a row does not exclude other rows from the same person or future observations. Do not treat this calculation alone as a train and test split.

## Related Snippets

<!-- catalog:related:start -->
- [Flag Groupwise Numeric Outliers with IQR Fences](flag-groupwise-numeric-outliers-with-iqr-fences.md)
- [Select the Lower Weighted Median of Integer Observations](select-the-lower-weighted-median-of-bounded-integer-observations.md)

[Catalog](../../README.md) / [Machine Learning and Statistics](README.md) / [Features and scaling](README.md#features-and-scaling)
<!-- catalog:related:end -->
