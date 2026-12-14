---
title: "Summarize Paired Benchmark Speedups with a Geometric Mean"
snippet_type: recipe
use_cases:
  - data-transformation
  - performance-optimization
tags: [descriptive-statistics, geometric-mean]
tested_python:
  - "3.14"
dependencies: []
related:
  - combine-equal-distance-speeds-with-an-exact-harmonic-mean.md
  - calculate-a-symmetrically-trimmed-mean.md
---

# Summarize Paired Benchmark Speedups with a Geometric Mean

## Idea and Problem

Give each benchmark case equal weight when combining relative changes in run time.

Divide each baseline time by the candidate time so a speedup exceeds one. A twofold speedup and a twofold slowdown cancel on the multiplicative scale. An arithmetic average of those two factors would misleadingly report a gain.

## When to Use

Supply one pair of positive integer durations per comparable workload, in the same units within each pair. The bound of 63 bits keeps ratios well inside the normal floating-point range. Use this for a suite of independent comparisons, not to predict total wall time.

## Implementation

```python
import math
from collections.abc import Iterable
from statistics import geometric_mean


def suite_speedup(cases: Iterable[tuple[int, int]]) -> float:
    ratios = []
    for before, after in cases:
        if not all(type(t) is int and 0 < t < 2**63 for t in (before, after)):
            raise ValueError("expected positive integer timings below 2**63")
        ratios.append(before / after)
    if not ratios:
        raise ValueError("no paired cases")
    return geometric_mean(ratios)
```

## Example

```python
runs = [(200, 100), (5, 10)]
assert math.isclose(suite_speedup(iter(runs)), 1.0)
assert math.isclose(suite_speedup([(8, 4), (90, 45)]), 2.0)
assert math.isclose(suite_speedup([(16, 4), (7, 7)]), 2.0)
```

## Trade-offs and Limitations

The result is approximate. The list stores one ratio per pair. Repeating one case gives it extra weight. For a known job mix, compare weighted totals instead. This summary does not quantify measurement noise, so retain the individual results and repeat noisy measurements.

## Related Snippets

<!-- catalog:related:start -->
- [Combine Equal-Distance Speeds with an Exact Harmonic Mean](combine-equal-distance-speeds-with-an-exact-harmonic-mean.md)
- [Calculate a Symmetrically Trimmed Mean](calculate-a-symmetrically-trimmed-mean.md)

[Catalog](../../README.md) / [Machine Learning and Statistics](README.md) / [Descriptive statistics](README.md#descriptive-statistics)
<!-- catalog:related:end -->
