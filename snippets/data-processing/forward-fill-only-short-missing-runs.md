---
title: "Forward Fill Only Short Missing Runs"
snippet_type: recipe
use_cases:
  - data-transformation
  - validation
tags: [time-series, forward-fill]
tested_python:
  - "3.14"
dependencies: []
related:
  - report-missing-grid-tick-runs-without-enumerating-the-grid.md
  - interpolate-increasing-integer-time-series-points-exactly.md
---

# Forward Fill Only Short Missing Runs

## Idea and Problem

Carry a reading forward only when a whole gap is short enough and ends at another observed reading.

Track the position of the last real sample. The next real sample reveals
both the length of the gap and whether it is internal. Waiting for that
boundary prevents even the first few entries of a long outage from
being filled.

## When to Use

Use this for regularly spaced snapshots where a short interruption may
be bridged but a long outage must remain visible. Only `None` means missing.
The limit counts missing samples, not elapsed time. Leading and trailing
gaps remain unchanged, as do all gaps when the limit is zero.

## Implementation

```python
from collections.abc import Iterable


def fill_short_gaps[T](readings: Iterable[T | None], limit: int) -> list[T | None]:
    if type(limit) is not int:
        raise TypeError("expected an integer gap limit")
    if limit < 0:
        raise ValueError("gap limit cannot be negative")

    result = list(readings)
    previous = None
    for index, value in enumerate(result):
        if value is None:
            continue
        if previous is not None and index - previous - 1 <= limit:
            for missing in range(previous + 1, index):
                result[missing] = result[previous]
        previous = index
    return result
```

## Example

```python
levels = [None, 0, None, 2, None, None, 5, None]
assert fill_short_gaps(iter(levels), 1) == [None, 0, 0, 2, None, None, 5, None]
assert fill_short_gaps(levels, 2) == [None, 0, 0, 2, 2, 2, 5, None]
assert fill_short_gaps(levels, 0) == levels
assert fill_short_gaps([False, None, True], 1)[1] is False
```

## Trade-offs and Limitations

Work is linear because each gap is visited at most twice. The output
list holds the full input, and filled entries share the preceding
object rather than copying it. Keep the original missingness mask if
later analysis must distinguish observations from estimates. This
policy needs a future reading and is not an immediate online estimate.

## Related Snippets

<!-- catalog:related:start -->
- [Report Missing Grid-Tick Runs Without Enumerating the Grid](report-missing-grid-tick-runs-without-enumerating-the-grid.md)
- [Interpolate Increasing Integer Time-Series Points Exactly](interpolate-increasing-integer-time-series-points-exactly.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Time series](README.md#time-series)
<!-- catalog:related:end -->
