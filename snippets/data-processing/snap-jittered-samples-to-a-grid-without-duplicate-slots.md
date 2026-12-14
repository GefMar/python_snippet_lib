---
title: "Snap Jittered Samples to a Grid Without Duplicate Slots"
snippet_type: recipe
use_cases:
  - data-transformation
  - validation
tags: [time-series, resampling]
tested_python:
  - "3.14"
dependencies: []
related:
  - report-missing-grid-tick-runs-without-enumerating-the-grid.md
  - match-increasing-timestamps-to-the-nearest-right-timestamp-within-a-tolerance.md
---

# Snap Jittered Samples to a Grid Without Duplicate Slots

## Idea and Problem

Keep at most one observation per scheduled tick when samples arrive out of order or compete for the same grid slot.

The tolerance is strictly less than half the grid spacing, so a sample
can qualify for at most one slot. Find the last grid tick no later than
the upper end of its tolerance window. If that tick precedes the lower
end, none qualifies. For each occupied slot, keep the smallest pair of
absolute timing error and input index.

## When to Use

Use this before checking a periodic series for missing ticks. Supply
integer sample timestamps in any order, a positive step, an origin and
a nonnegative inclusive tolerance. The grid extends in both directions
from the origin. Each output pair gives a scheduled tick and the
zero-based index of its winning sample, sorted by tick.

## Implementation

```python
from collections.abc import Iterable


def snap_samples(
    timestamps: Iterable[int], *, step: int, tolerance: int, origin: int = 0
) -> list[tuple[int, int]]:
    if any(type(x) is not int for x in (step, tolerance, origin)):
        raise TypeError("expected integer grid parameters")
    if not 0 <= 2 * tolerance < step:
        raise ValueError("require nonnegative tolerance strictly below half a step")

    best: dict[int, tuple[int, int]] = {}
    for index, stamp in enumerate(timestamps):
        if type(stamp) is not int:
            raise TypeError("expected integer timestamps")
        slot = (stamp + tolerance - origin) // step
        tick = origin + slot * step
        if tick < stamp - tolerance:
            continue
        candidate = (abs(stamp - tick), index)
        if tick not in best or candidate < best[tick]:
            best[tick] = candidate
    return [(tick, best[tick][1]) for tick in sorted(best)]
```

## Example

```python
times = [14, -9, 10, 12, 4, 7, 0]
# The grid includes -8, 2 and 12. Times 4 and 0 tie for tick 2.
winners = snap_samples(iter(times), origin=2, step=10, tolerance=2)
assert winners == [(-8, 1), (2, 4), (12, 3)]
assert snap_samples([5, 5, 6], step=5, tolerance=0) == [(5, 0)]
assert snap_samples([5], step=10, tolerance=4) == []
```

## Trade-offs and Limitations

The scan takes expected linear work for ordinary integer keys, plus
sorting the occupied grid ticks. Storage scales with occupied slots,
not elapsed time. The algorithm drops losing and off-grid observations.
Unlike a nearest-neighbor join it does not return a result for every
sample. Wider tolerances would require a policy for samples that qualify
for multiple ticks.

## Related Snippets

<!-- catalog:related:start -->
- [Report Missing Grid-Tick Runs Without Enumerating the Grid](report-missing-grid-tick-runs-without-enumerating-the-grid.md)
- [Match Increasing Timestamps to the Nearest Right Timestamp Within a Tolerance](match-increasing-timestamps-to-the-nearest-right-timestamp-within-a-tolerance.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Time series](README.md#time-series)
<!-- catalog:related:end -->
