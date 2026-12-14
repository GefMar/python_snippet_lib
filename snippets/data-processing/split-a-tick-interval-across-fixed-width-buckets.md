---
title: "Split a Tick Interval Across Fixed-Width Buckets"
snippet_type: recipe
use_cases:
  - data-transformation
  - observability
tags: [intervals-and-windows, bucketing]
tested_python:
  - "3.14"
dependencies: []
related:
  - integrate-regular-rate-samples-across-explicit-time-buckets.md
  - downsample-fixed-width-integer-tick-buckets-by-first-minimum-maximum-and-last.md
---

# Split a Tick Interval Across Fixed-Width Buckets

## Idea and Problem

Allocate the duration of a half-open interval to aligned time buckets without visiting every tick.

Floor division relative to the grid origin identifies the bucket containing
the first tick, even before the origin. Clip each bucket at the interval
boundaries and yield the difference between the clipped endpoints. An
interval ending exactly at a boundary contributes nothing to the next
bucket.

## When to Use

Use this to distribute session durations over fixed reporting periods.
Pass integer ticks in a shared unit with `start <= stop` and a positive
width. The origin is any bucket boundary. Each yielded pair gives the
actual bucket start and its positive overlap in ticks, in time order.

## Implementation

```python
from collections.abc import Iterator


def bucket_shares(
    start: int, stop: int, width: int, *, origin: int = 0
) -> Iterator[tuple[int, int]]:
    if any(type(x) is not int for x in (start, stop, width, origin)):
        raise TypeError("expected integer ticks")
    if width <= 0 or stop < start:
        raise ValueError("expected positive width and ordered endpoints")
    if start == stop:
        return

    first = origin + ((start - origin) // width) * width
    for bucket in range(first, stop, width):
        overlap = min(stop, bucket + width) - max(start, bucket)
        yield bucket, overlap
```

## Example

```python
shares = list(bucket_shares(-4, 9, 5, origin=2))
assert shares == [(-8, 1), (-3, 5), (2, 5), (7, 2)]
assert sum(ticks for _, ticks in shares) == 13
assert list(bucket_shares(3, 3, 5)) == []
assert list(bucket_shares(2, 7, 5, origin=2)) == [(2, 5)]
```

## Trade-offs and Limitations

Work scales with the number of intersected buckets, not the number of
ticks. Working storage is constant and validation starts on iteration.
Summing shares across sessions counts concurrent sessions separately.
Merge intervals first to measure time covered at least once. Calendar
months and local dates with clock changes need explicit boundaries
instead of a fixed width.

## Related Snippets

<!-- catalog:related:start -->
- [Integrate Regular Rate Samples Across Explicit Time Buckets](integrate-regular-rate-samples-across-explicit-time-buckets.md)
- [Downsample Fixed-Width Integer Tick Buckets by First, Minimum, Maximum, and Last](downsample-fixed-width-integer-tick-buckets-by-first-minimum-maximum-and-last.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Intervals and windows](README.md#intervals-and-windows)
<!-- catalog:related:end -->
