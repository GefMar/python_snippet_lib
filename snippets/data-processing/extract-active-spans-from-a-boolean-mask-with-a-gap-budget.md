---
title: "Extract Active Spans from a Boolean Mask with a Gap Budget"
snippet_type: recipe
use_cases:
  - data-transformation
  - observability
tags: [time-series, gap-detection]
tested_python:
  - "3.14"
dependencies: []
related:
  - extract-state-transitions-with-two-threshold-hysteresis.md
  - forward-fill-only-short-missing-runs.md
---

# Extract Active Spans from a Boolean Mask with a Gap Budget

## Idea and Problem

Combine active runs across short inactive gaps while excluding any inactive samples at the outer edges of each span.

Remember the first active index and the position just after the most
recent active sample. A gap longer than the budget ends the span at that
remembered stop. A shorter gap becomes part of the span only when another
active sample arrives.

## When to Use

Use this to summarize activity flags from evenly spaced samples when
brief dropouts should not split a session. Supply boolean values and
a nonnegative limit on each internal gap, not the sum of all gaps.
The generator yields zero-based half-open spans. A zero budget reports
the exact runs of true values.

## Implementation

```python
from collections.abc import Iterable, Iterator


def active_spans(mask: Iterable[bool], max_gap: int) -> Iterator[tuple[int, int]]:
    if type(max_gap) is not int:
        raise TypeError("expected an integer gap budget")
    if max_gap < 0:
        raise ValueError("gap budget must be nonnegative")
    start = None
    stop = 0
    for index, active in enumerate(mask):
        if type(active) is not bool:
            raise TypeError("expected boolean samples")
        if active:
            if start is None:
                start = index
            stop = index + 1
        elif start is not None and index + 1 - stop > max_gap:
            yield start, stop
            start = None
    if start is not None:
        yield start, stop
```

## Example

```python
mask = [False, True, False, True, False, False, True, False]
assert list(active_spans(iter(mask), 1)) == [(1, 4), (6, 7)]
assert list(active_spans(mask, 0)) == [(1, 2), (3, 4), (6, 7)]
assert list(active_spans(mask, 2)) == [(1, 7)]
assert list(active_spans([False, False], 1)) == []
```

## Trade-offs and Limitations

The generator scans once with constant working space. It may read
`max_gap + 1` inactive samples before emitting a completed span. An
endless active run never produces a closed span. Span length includes
bridged gaps, so it is not the count of active samples. Use timestamps
instead of sample counts for irregular observations.

## Related Snippets

<!-- catalog:related:start -->
- [Extract State Transitions with Two-Threshold Hysteresis](extract-state-transitions-with-two-threshold-hysteresis.md)
- [Forward Fill Only Short Missing Runs](forward-fill-only-short-missing-runs.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Time series](README.md#time-series)
<!-- catalog:related:end -->
