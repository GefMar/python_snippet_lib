---
title: "Measure Time Since the Previous Event for Each Key"
snippet_type: recipe
use_cases:
  - data-transformation
  - observability
tags: [time-series, event-time]
tested_python:
  - "3.14"
dependencies: []
related:
  - partition-strictly-increasing-integer-timestamps-into-idle-gap-sessions.md
  - reorder-bounded-out-of-order-timestamped-records-under-a-declared-lateness-bound.md
---

# Measure Time Since the Previous Event for Each Key

## Idea and Problem

Measure the gap between successive events for each key without sorting an interleaved stream or losing its original order.

Keep one timestamp per key. A missing previous timestamp means the first
observation, which differs from seeing two events at the same tick.
Compare a timestamp only with its own predecessor: a smaller timestamp
from a different key is not a reversal.

## When to Use

Use this for streams of heartbeats or checkpoints where each source
reports integer ticks in nondecreasing order. Supply pairs of string key
and timestamp. The generator yields the pair plus its gap, using `None`
for the first observation of each key and zero for a repeated timestamp.

## Implementation

```python
from collections.abc import Iterable, Iterator


def event_gaps(events: Iterable[tuple[str, int]]) -> Iterator[tuple[str, int, int | None]]:
    latest: dict[str, int] = {}
    for key, tick in events:
        if type(key) is not str or type(tick) is not int:
            raise TypeError("expected a string key and an integer timestamp")
        previous = latest.get(key)
        if previous is not None and tick < previous:
            raise ValueError("time moved backward for a key")
        latest[key] = tick
        yield key, tick, None if previous is None else tick - previous
```

## Example

```python
events = [("a", 0), ("b", -5), ("a", 0), ("a", 3), ("b", 1)]
assert list(event_gaps(iter(events))) == [
    ("a", 0, None),
    ("b", -5, None),
    ("a", 0, 0),
    ("a", 3, 3),
    ("b", 1, 6),
]

stream = event_gaps([("a", 4), ("b", 2), ("a", 3)])
assert next(stream) == ("a", 4, None)
assert next(stream) == ("b", 2, None)
try:
    next(stream)
except ValueError as error:
    problem = str(error)
else:
    raise AssertionError("a reversed timestamp was accepted")
assert problem == "time moved backward for a key"
```

## Trade-offs and Limitations

Expected work is linear for ordinary hash keys, but the dictionary
retains every distinct source. Evicting a key makes its next observation
look like a first event. A reversal raises after earlier results may
have been consumed. Reorder late arrivals before measuring gaps if
arrival order is unreliable.

## Related Snippets

<!-- catalog:related:start -->
- [Partition Strictly Increasing Integer Timestamps into Idle-Gap Sessions](partition-strictly-increasing-integer-timestamps-into-idle-gap-sessions.md)
- [Reorder Timestamped Records Within a Lateness Limit](reorder-bounded-out-of-order-timestamped-records-under-a-declared-lateness-bound.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Time series](README.md#time-series)
<!-- catalog:related:end -->
