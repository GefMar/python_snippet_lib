---
title: "Compute the Minimum Opening Stock for Ordered Changes"
snippet_type: algorithm
use_cases:
  - resource-management
  - validation
tags: [scheduling, prefix-sums]
tested_python:
  - "3.14"
dependencies: []
related:
  - sum-signed-integer-loads-across-sparse-half-open-intervals.md
  - report-exact-capacity-deficits-for-bounded-resource-profiles.md
---

# Compute the Minimum Opening Stock for Ordered Changes

## Idea and Problem

Determine the smallest opening stock that avoids shortages and the peak capacity needed at that starting level.

Starting with one extra unit shifts every balance up by one. Track the
lowest and highest balances relative to a zero start, including the
instant before the first change. Shifting the low point to zero produces
the smallest feasible start, and the shifted high point gives the required
capacity.

## When to Use

Use this to size a buffer for a fixed production and consumption schedule.
Pass a finite sequence or iterator of integer changes, positive for arrivals
and negative for withdrawals. Changes take effect one at a time in input
order. The result is a pair of unit counts: opening stock and peak stock.

## Implementation

```python
from collections.abc import Iterable


def stock_requirements(changes: Iterable[int]) -> tuple[int, int]:
    balance = low = high = 0
    for change in changes:
        if type(change) is not int:
            raise TypeError("expected integer stock changes")
        balance += change
        low = min(low, balance)
        high = max(high, balance)
    return -low, high - low
```

## Example

```python
plan = [-3, 8, -9, 2]
opening, capacity = stock_requirements(iter(plan))
assert (opening, capacity) == (4, 9)
assert stock_requirements([8, -3, -9, 2]) == (4, 12)
assert stock_requirements([-3, -5]) == (8, 8)
assert stock_requirements([5, 1]) == (0, 6)
assert stock_requirements([]) == (0, 0)
```

## Trade-offs and Limitations

The calculation uses one pass and a constant number of integers. It
assumes no spoilage, back orders or intervening replenishment. Netting
simultaneous events before calculating can hide a temporary shortage if
withdrawals occur first. If the schedule must repeat indefinitely, a
negative net change eventually exhausts every finite starting stock.

## Related Snippets

<!-- catalog:related:start -->
- [Sum Signed Integer Loads Across Sparse Half-Open Intervals](sum-signed-integer-loads-across-sparse-half-open-intervals.md)
- [Report Exact Capacity Deficits for Resource Profiles](report-exact-capacity-deficits-for-bounded-resource-profiles.md)

[Catalog](../../README.md) / [Algorithms and Data Structures](README.md) / [Scheduling](README.md#scheduling)
<!-- catalog:related:end -->
