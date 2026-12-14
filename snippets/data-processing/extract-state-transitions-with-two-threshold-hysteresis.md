---
title: "Extract State Transitions with Two-Threshold Hysteresis"
snippet_type: recipe
use_cases:
  - data-transformation
  - observability
tags: [time-series, hysteresis]
tested_python:
  - "3.14"
dependencies: []
related:
  - measure-time-in-a-state-within-a-half-open-window.md
  - measure-time-above-a-threshold-between-linear-samples.md
---

# Extract State Transitions with Two-Threshold Hysteresis

## Idea and Problem

Report only state changes when a fluctuating signal uses different thresholds for switching on and off.

A reading at or above the high threshold turns the state on. A reading
at or below the low threshold turns it off. Values strictly between the
thresholds keep the previous state. A brief retreat from the high threshold
therefore does not immediately reverse a transition.

## When to Use

Use this when interpreting a stream of integer samples, such as a queue
depth that can hover near a reporting threshold. Supply the state in effect
before the first sample, defaulting to off. The generator yields the
zero-based sample index and new state at each change.

## Implementation

```python
from collections.abc import Iterable, Iterator


def state_changes(
    samples: Iterable[int], *, low: int, high: int, initial: bool = False
) -> Iterator[tuple[int, bool]]:
    if type(low) is not int or type(high) is not int or type(initial) is not bool:
        raise TypeError("expected integer thresholds and a boolean state")
    if low >= high:
        raise ValueError("low must be below high")
    active = initial
    for index, sample in enumerate(samples):
        if type(sample) is not int:
            raise TypeError("expected integer samples")
        if not active and sample >= high:
            active = True
        elif active and sample <= low:
            active = False
        else:
            continue
        yield index, active
```

## Example

```python
depths = [6, 8, 7, 9, 6, 4, 4, 7, 8]
changes = list(state_changes(iter(depths), low=4, high=8))
assert changes == [(1, True), (5, False), (8, True)]
assert list(state_changes([7, 5], low=4, high=8)) == []
assert list(state_changes([7, 4], low=4, high=8, initial=True)) == [(1, False)]
```

## Trade-offs and Limitations

The generator takes constant working space and validates as it runs.
A single sample can change the state. Hysteresis is not a time delay,
a moving average or a requirement for consecutive readings. When processing
chunks, carry the final state into the next call and offset the local
indices if global positions matter.

## Related Snippets

<!-- catalog:related:start -->
- [Measure Time in a State Within a Half-Open Window](measure-time-in-a-state-within-a-half-open-window.md)
- [Measure Time Above a Threshold Between Linear Samples](measure-time-above-a-threshold-between-linear-samples.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Time series](README.md#time-series)
<!-- catalog:related:end -->
