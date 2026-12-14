---
title: "Compute Linearly Weighted Moving Averages in One Pass"
snippet_type: recipe
use_cases:
  - data-transformation
  - performance-optimization
tags: [time-series, moving-average, fractions]
tested_python:
  - "3.14"
dependencies: []
related:
  - yield-only-complete-trailing-windows-from-a-one-shot-iterable.md
  - integrate-regular-rate-samples-across-explicit-time-buckets.md
---

# Compute Linearly Weighted Moving Averages in One Pass

## Idea and Problem

Compute an exact trailing average that gives the newest observation the largest weight without recomputing every product.

Weight a complete window from one for its oldest value through the
window width for its newest. Before inserting the next value, subtract
the old unweighted sum from the weighted sum. That lowers every weight
by one and drops the oldest contribution to zero. The incoming value
then receives the full weight.

If only the unweighted sum is needed, keep the same queue but skip the
products and division. The sum changes by the incoming sample minus
the departing one, regardless of the window width.

## When to Use

Use this for equally spaced integer measurements when a recent change
should matter more than an older reading. Pass a positive integer width.
For each full window, `weighted_averages` produces one exact fraction
and `rolling_sums` produces an integer total instead. An input shorter
than the width produces no output.

## Implementation

```python
from collections import deque
from collections.abc import Iterable, Iterator
from fractions import Fraction


def weighted_averages(samples: Iterable[int], width: int) -> Iterator[Fraction]:
    if type(width) is not int:
        raise TypeError("expected an integer width")
    if width < 1:
        raise ValueError("width must be positive")

    denominator = width * (width + 1) // 2
    window: deque[int] = deque()
    total = weighted = 0
    for sample in samples:
        if type(sample) is not int:
            raise TypeError("expected integer samples")
        if len(window) == width:
            weighted -= total
            total -= window.popleft()
        window.append(sample)
        total += sample
        weighted += len(window) * sample
        if len(window) == width:
            yield Fraction(weighted, denominator)


def rolling_sums(samples: Iterable[int], width: int) -> Iterator[int]:
    if type(width) is not int:
        raise TypeError("expected an integer width")
    if width < 1:
        raise ValueError("width must be positive")

    recent: deque[int] = deque()
    total = 0
    for sample in samples:
        if type(sample) is not int:
            raise TypeError("expected integer samples")
        recent.append(sample)
        total += sample
        if len(recent) == width:
            yield total
            total -= recent.popleft()
```

## Example

```python
readings = [0, 3, 6, 1]
averages = list(weighted_averages(iter(readings), 3))
assert averages == [Fraction(24, 6), Fraction(18, 6)]
assert list(weighted_averages([-4, 1], 2)) == [Fraction(-2, 3)]
assert list(weighted_averages([7], 2)) == []
assert list(weighted_averages([2, -1], 1)) == [2, -1]
assert list(rolling_sums(iter(readings), 3)) == [9, 10]
assert list(rolling_sums([7], 2)) == []
assert list(rolling_sums([2, -1], 1)) == [2, -1]
assert list(rolling_sums([-4, 1, 3, 0], 2)) == [-3, 4, 3]
```

## Trade-offs and Limitations

The running sums need a constant number of arithmetic operations per
sample. The queue retains up to one window of inputs. Large integers
and reducing fractions still cost time. The weighted method relies on weights
that increase by exactly one; arbitrary weights need a different update.
It does not account for gaps in sampling time.

## Related Snippets

<!-- catalog:related:start -->
- [Yield Only Complete Trailing Windows from a One-Shot Iterable](yield-only-complete-trailing-windows-from-a-one-shot-iterable.md)
- [Integrate Regular Rate Samples Across Explicit Time Buckets](integrate-regular-rate-samples-across-explicit-time-buckets.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Time series](README.md#time-series)
<!-- catalog:related:end -->
