---
title: "Compute Exact Sample Variance from Integer Frequencies"
snippet_type: recipe
use_cases:
  - data-transformation
  - validation
tags: [descriptive-statistics, variance, fractions]
tested_python:
  - "3.14"
dependencies: []
related:
  - pool-exact-within-group-sample-variance-from-summaries.md
  - bound-the-exact-mean-from-finite-integer-histogram-bins.md
---

# Compute Exact Sample Variance from Integer Frequencies

## Idea and Problem

Recover the sample variance of repeated integer observations without expanding their frequency table.

Each count contributes to the sample size, the sum and the sum of squares. Keep those totals as integers and divide only at the end. This preserves a small spread even when every observation has a large common offset.

## When to Use

Use this when each key is an exact observed value and each count is its multiplicity. For raw observations, use `statistics.variance` directly. Interval bins, probability weights and confidence weights need different assumptions.

## Implementation

```python
from fractions import Fraction


def frequency_variance(counts: dict[int, int]) -> Fraction:
    n = total = squares = 0
    for value, count in counts.items():
        if type(value) is not int or type(count) is not int or count < 0:
            raise ValueError("expected integer values and nonnegative integer counts")
        n += count
        total += count * value
        squares += count * value * value
    if n < 2:
        raise ValueError("need at least two observations")
    return Fraction(n * squares - total * total, n * (n - 1))
```

## Example

```python
base = 10**20
sample = {base: 2, base + 1: 1, base + 5: 0}
assert frequency_variance(sample) == Fraction(1, 3)
assert frequency_variance({-8: 10**9}) == 0
assert frequency_variance({-1: 1, 2: 1}) == Fraction(9, 2)
```

## Trade-offs and Limitations

The sample correction divides the sum of squared deviations by `n - 1`, not by the number of distinct keys minus one. The loop visits each key once, but large integer products and fraction reduction still cost time. Substituting floating-point totals can cause catastrophic cancellation.

## Related Snippets

<!-- catalog:related:start -->
- [Pool Exact Within-Group Sample Variance from Summaries](pool-exact-within-group-sample-variance-from-summaries.md)
- [Bound the Exact Mean from Finite Integer Histogram Bins](bound-the-exact-mean-from-finite-integer-histogram-bins.md)

[Catalog](../../README.md) / [Machine Learning and Statistics](README.md) / [Descriptive statistics](README.md#descriptive-statistics)
<!-- catalog:related:end -->
