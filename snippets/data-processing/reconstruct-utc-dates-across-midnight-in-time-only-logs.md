---
title: "Reconstruct UTC Dates Across Midnight in Time-Only Logs"
snippet_type: recipe
use_cases:
  - data-transformation
  - validation
tags: [dates-and-times, midnight]
tested_python:
  - "3.14"
dependencies: []
related:
  - partition-strictly-increasing-integer-timestamps-into-idle-gap-sessions.md
  - convert-aware-datetimes-to-exact-unix-microseconds.md
---

# Reconstruct UTC Dates Across Midnight in Time-Only Logs

## Idea and Problem

Recover calendar dates for an ordered sequence of UTC clock readings when only the first date is known.

A smaller clock reading suggests midnight, but it can also mean a late record. Try the next day only on a decrease and reject any resulting gap above the known maximum. A sub-day limit allows at most one candidate for each new reading.

## When to Use

Use this when adjacent entries are known to be less than a day apart. Pass plain time objects without zone information, already expressed on a UTC clock. Give the first record's date and a positive maximum gap shorter than a day.

## Implementation

```python
from collections.abc import Iterable, Iterator
from datetime import UTC, date, datetime, time, timedelta


def date_log(first_day: date, readings: Iterable[time], max_gap: timedelta) -> Iterator[datetime]:
    day = timedelta(days=1)
    if type(first_day) is not date or not timedelta(0) < max_gap < day:
        raise ValueError("expected a date and a positive sub-day gap")
    current_day = first_day
    previous = None
    for clock in readings:
        if type(clock) is not time or clock.tzinfo is not None or clock.fold:
            raise ValueError("expected a plain UTC clock reading")
        stamp = datetime.combine(current_day, clock, UTC)
        if previous is not None:
            if stamp < previous:
                stamp += day
            if stamp - previous > max_gap:
                raise ValueError("gap exceeds the allowed interval")
        current_day = stamp.date()
        previous = stamp
        yield stamp
```

## Example

```python
start = date(2024, 12, 31)
clocks = [time(23, 58), time(0, 3), time(0, 3)]
limit = timedelta(minutes=5)
stamps = list(date_log(start, clocks, limit))
assert stamps[1] == stamps[2] == datetime(2025, 1, 1, 0, 3, tzinfo=UTC)
try:
    list(date_log(start, [time(8, 1), time(8)], limit))
except ValueError:
    rejected = True
else:
    rejected = False
assert rejected and stamps[1] - stamps[0] == limit
```

## Trade-offs and Limitations

Equal readings mean no elapsed time. Missing entire days or a late event that resembles a valid rollover cannot be detected from the clock alone. The generator can fail after yielding earlier records; crossing the maximum date raises `OverflowError`. Do not apply this rule to local clocks with daylight saving changes.

## Related Snippets

<!-- catalog:related:start -->
- [Partition Strictly Increasing Integer Timestamps into Idle-Gap Sessions](partition-strictly-increasing-integer-timestamps-into-idle-gap-sessions.md)
- [Convert Aware Datetimes to Exact Unix Microseconds](convert-aware-datetimes-to-exact-unix-microseconds.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Dates and times](README.md#dates-and-times)
<!-- catalog:related:end -->
