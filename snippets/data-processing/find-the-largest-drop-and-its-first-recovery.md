---
title: "Find the Largest Drop and Its First Recovery"
snippet_type: algorithm
use_cases:
  - data-transformation
tags: [time-series, drawdown]
tested_python:
  - "3.14"
dependencies: []
related:
  - locate-flat-and-single-sample-peaks-in-an-integer-series.md
  - measure-time-above-a-threshold-between-linear-samples.md
---

# Find the Largest Drop and Its First Recovery

## Idea and Problem

Locate the largest decline from a previous high and the first subsequent reading that reaches that high again.

For each possible low point, the largest decline ending there starts at the greatest value seen so far. Keep the earliest high on ties and replace the winning pair only for a strictly larger decline. Then search for recovery after the winning low.

## When to Use

Use this for ordered integer readings such as available capacity. Return zero-based indices `(high, low, recovery)`, preferring the earliest low and then the earliest high. A missing recovery is `None`. If there is no strictly positive drop, the entire result is `None`.

## Implementation

```python
def largest_drop(values: list[int]) -> tuple[int, int, int | None] | None:
    peak = high = low = 0
    best = 0
    for i, value in enumerate(values):
        if type(value) is not int:
            raise TypeError("expected integer readings")
        if value > values[peak]:
            peak = i
        drop = values[peak] - value
        if drop > best:
            best = drop
            high, low = peak, i

    if not best:
        return None
    recovery = next((i for i in range(low + 1, len(values)) if values[i] >= values[high]), None)
    return high, low, recovery
```

## Example

```python
capacity = [9, 9, 6, 8, 2, 7, 10, 3]
assert largest_drop(capacity) == (0, 4, 6)
assert largest_drop([4, 1, 4]) == (0, 1, 2)
assert largest_drop([-2, -8, -3]) == (0, 1, None)
assert largest_drop([1, 1, 2]) is None
assert largest_drop([]) is None
```

## Trade-offs and Limitations

The two scans take linear time with constant auxiliary space. The input must remain available for the recovery scan. This measures a drop in original units, not a percentage or an elapsed duration. A single high reading counts as recovery even if the series immediately falls again.

## Related Snippets

<!-- catalog:related:start -->
- [Locate Flat and Single-Sample Peaks in an Integer Series](locate-flat-and-single-sample-peaks-in-an-integer-series.md)
- [Measure Time Above a Threshold Between Linear Samples](measure-time-above-a-threshold-between-linear-samples.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Time series](README.md#time-series)
<!-- catalog:related:end -->
