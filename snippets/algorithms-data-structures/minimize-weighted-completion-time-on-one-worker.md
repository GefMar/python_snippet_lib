---
title: "Minimize Weighted Completion Time on One Worker"
snippet_type: algorithm
use_cases:
  - resource-management
  - performance-optimization
tags: [scheduling, job-ordering, fractions]
tested_python:
  - "3.14"
dependencies: []
related:
  - schedule-jobs-by-earliest-due-date-to-minimize-maximum-lateness.md
  - partition-bounded-non-negative-weights-into-exactly-k-contiguous-groups-with-minimum-peak-load.md
---

# Minimize Weighted Completion Time on One Worker

## Idea and Problem

Order a batch on one worker to minimize the sum of completion times multiplied by job weights.

For adjacent jobs A and B, running A first delays B by the duration of A.
The extra cost is that duration times the weight of B. Reversing them
incurs the opposite cross product, leaving later jobs unaffected. Thus
the smaller duration-to-weight ratio should run first. Removing all such
inversions produces an optimal order.

## When to Use

Use this when all jobs are available at time zero and each unfinished job
incurs a fixed cost per unit of time. Jobs run to completion without setup
delays or dependencies. Supply a list of positive integer pairs
`(duration, weight)`. The result gives zero-based job indices in execution
order and the minimum total cost. Equal ratios retain input order.

## Implementation

```python
from fractions import Fraction


def weighted_schedule(jobs: list[tuple[int, int]]) -> tuple[list[int], int]:
    ratios = []
    for duration, weight in jobs:
        if type(duration) is not int or type(weight) is not int:
            raise TypeError("expected integer durations and weights")
        if duration <= 0 or weight <= 0:
            raise ValueError("durations and weights must be positive")
        ratios.append(Fraction(duration, weight))

    order = sorted(range(len(jobs)), key=ratios.__getitem__)
    elapsed = cost = 0
    for i in order:
        duration, weight = jobs[i]
        elapsed += duration
        cost += elapsed * weight
    return order, cost
```

## Example

```python
jobs = [(6, 3), (3, 6), (2, 1)]
order, cost = weighted_schedule(jobs)
assert order == [1, 0, 2]
assert cost == 3 * 6 + 9 * 3 + 11 * 1
assert weighted_schedule([]) == ([], 0)
large = 10**20
assert weighted_schedule([(large + 1, 1), (large, 1)])[0] == [1, 0]
```

## Trade-offs and Limitations

Sorting takes `O(n log n)` comparisons and linear extra space.
Exact fractions avoid rounding different ratios into an accidental tie
but can be costly for large integers. This objective does not minimize
maximum lateness or guarantee any deadline. Different release times or
multiple workers require a different scheduling model.

## Related Snippets

<!-- catalog:related:start -->
- [Schedule Jobs by Earliest Due Date to Minimize Maximum Lateness](schedule-jobs-by-earliest-due-date-to-minimize-maximum-lateness.md)
- [Partition Non-Negative Weights into Exact-K Contiguous Groups by Minimum Peak Load](partition-bounded-non-negative-weights-into-exactly-k-contiguous-groups-with-minimum-peak-load.md)

[Catalog](../../README.md) / [Algorithms and Data Structures](README.md) / [Scheduling](README.md#scheduling)
<!-- catalog:related:end -->
