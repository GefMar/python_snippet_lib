---
title: "Locate Flat and Single-Sample Peaks in an Integer Series"
snippet_type: recipe
use_cases:
  - data-transformation
  - observability
tags: [time-series, peak-detection]
tested_python:
  - "3.14"
dependencies: []
related:
  - aggregate-consecutive-values-into-weighted-runs.md
  - downsample-fixed-width-integer-tick-buckets-by-first-minimum-maximum-and-last.md
---

# Locate Flat and Single-Sample Peaks in an Integer Series

## Idea and Problem

Report each local maximum once as a half-open span, even when several consecutive readings share the peak value.

Remember whether the current equal-value run started with a rise. A
lower next reading confirms a peak precisely when that flag is set.
An upward step starts a new candidate. The first run cannot have a
left neighbor and the final run cannot have a right neighbor.

## When to Use

Use this to mark plateaus in an ordered stream of discrete measurements.
A peak must have a strictly lower sample on both sides. Each yielded
tuple contains the zero-based start, exclusive stop and peak height.
Negative readings are valid; no absolute threshold is applied.

## Implementation

```python
from collections.abc import Iterable, Iterator


def peak_runs(samples: Iterable[int]) -> Iterator[tuple[int, int, int]]:
    height = None
    start = 0
    rose = False
    for index, value in enumerate(samples):
        if type(value) is not int:
            raise TypeError("expected integer samples")
        if value == height:
            continue
        if rose and height is not None and value < height:
            yield start, index, height
        rose = height is not None and value > height
        start = index
        height = value
```

## Example

```python
levels = [8, 8, 2, 5, 5, 5, 3, 4, 2, 7, 7]
assert list(peak_runs(iter(levels))) == [(3, 6, 5), (7, 8, 4)]
assert list(peak_runs([-4, -2, -4])) == [(1, 2, -2)]
assert list(peak_runs([2, 2, 2])) == []
assert list(peak_runs([])) == []
```

## Trade-offs and Limitations

The generator uses constant working space and linear time. It consumes
the first lower sample after a peak before reporting it, so a long flat
run can delay output. Even a one-unit drop counts. For noisy signals
that need a minimum prominence or separation, use a dedicated peak
detector instead.

## Related Snippets

<!-- catalog:related:start -->
- [Aggregate Consecutive Values into Weighted Runs](aggregate-consecutive-values-into-weighted-runs.md)
- [Downsample Fixed-Width Integer Tick Buckets by First, Minimum, Maximum, and Last](downsample-fixed-width-integer-tick-buckets-by-first-minimum-maximum-and-last.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Time series](README.md#time-series)
<!-- catalog:related:end -->
