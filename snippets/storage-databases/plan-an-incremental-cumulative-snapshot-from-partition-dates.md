---
title: "Plan an Incremental Cumulative Snapshot from Partition Dates"
snippet_type: algorithm
use_cases:
  - automation
  - caching
  - data-transformation
  - validation
tags: [snapshots-and-retention, incremental-snapshots, itertools]
tested_python:
  - "3.14"
dependencies: []
related:
  - select-snapshot-representatives-by-utc-calendar-buckets.md
  - split-a-half-open-utc-range-across-ordered-storage-tiers.md
  - check-whether-a-generated-file-is-older-than-its-inputs.md
---

# Plan an Incremental Cumulative Snapshot from Partition Dates

## Idea and Problem

Identify which daily partitions to apply after the latest cumulative snapshot.

The latest daily date is the target, and the latest existing cumulative date is
the optional base. The plan contains every available daily date strictly after
that base in sorted order. Empty daily input and a base already at the target
need no work, while a cumulative snapshot beyond the latest daily partition is
rejected as inconsistent state.

An independent daily query has a different reuse rule. A cumulative snapshot
at the target date says nothing about whether that exact query ran. Cache its
rows by date and normalized parameters, including an empty tuple when the
query succeeded but found nothing.

## When to Use

Convert partition names to `datetime.date` values before comparing them. It is
suitable when an executor can start from the latest cumulative snapshot, apply
later daily partitions in date order, and publish a new snapshot for the returned
target.

Missing calendar days are accepted because this function knows availability,
not the producer's completeness policy. Add a separate continuity check when
every day is required, and keep storage reads, writes, locking, and atomic
publication in the execution layer.

Use the separate daily helper for repeatable queries over stable partitions.
Pass all options affecting the result as string pairs. For example, two
regions on the same day must not share a cached report.

## Implementation

```python
from collections.abc import Callable, Iterable, Mapping
from dataclasses import dataclass
from datetime import date, datetime
from itertools import islice
from types import MappingProxyType

_MAX_PARTITION_DATES = 10_000


@dataclass(frozen=True, slots=True)
class CumulativeSnapshotPlan:
    target_date: date
    base_date: date | None
    daily_dates: tuple[date, ...]


def _bounded_unique_dates(
    values: Iterable[date],
    *,
    name: str,
) -> tuple[date, ...]:
    if isinstance(values, (str, bytes)):
        raise TypeError(f"{name} must be a non-text iterable")
    try:
        snapshot = tuple(islice(values, _MAX_PARTITION_DATES + 1))
    except TypeError as error:
        raise TypeError(f"{name} must be an iterable") from error
    if len(snapshot) > _MAX_PARTITION_DATES:
        raise ValueError(f"{name} exceeds the supported item limit")
    if any(type(value) is not date for value in snapshot):
        raise TypeError(f"{name} must contain exact date values")
    if len(set(snapshot)) != len(snapshot):
        raise ValueError(f"{name} must not contain duplicate dates")
    return tuple(sorted(snapshot))


def plan_incremental_cumulative_snapshot(
    daily_dates: Iterable[date],
    cumulative_dates: Iterable[date],
) -> CumulativeSnapshotPlan | None:
    daily = _bounded_unique_dates(daily_dates, name="daily_dates")
    cumulative = _bounded_unique_dates(
        cumulative_dates,
        name="cumulative_dates",
    )
    if not daily:
        return None

    target = daily[-1]
    base = cumulative[-1] if cumulative else None
    if base is not None and base > target:
        raise ValueError("the latest cumulative date is later than the target")
    if base == target:
        return None

    selected_daily = tuple(
        partition_date for partition_date in daily if base is None or partition_date > base
    )
    return CumulativeSnapshotPlan(
        target_date=target,
        base_date=base,
        daily_dates=selected_daily,
    )


type DailyKey = tuple[date, tuple[tuple[str, str], ...]]
type QueryOptions = Mapping[str, str]


def daily_rows(
    day: date,
    params: QueryOptions,
    *,
    cache: dict[DailyKey, tuple[str, ...]],
    query: Callable[[date, QueryOptions], tuple[str, ...]],
) -> tuple[str, ...]:
    if type(day) is not date:
        raise TypeError("expected an exact date")
    options = dict(params)
    if any(type(k) is not str or type(v) is not str for k, v in options.items()):
        raise TypeError("parameter names and values must be strings")
    key = day, tuple(sorted(options.items()))
    if key not in cache:
        rows = query(day, MappingProxyType(options))
        if type(rows) is not tuple or any(type(row) is not str for row in rows):
            raise TypeError("query must return a tuple of strings")
        cache[key] = rows
    return cache[key]
```

## Example

```python
plan = plan_incremental_cumulative_snapshot(
    (
        date(2026, 7, 27),
        date(2026, 7, 21),
        date(2026, 7, 25),
        date(2026, 7, 23),
    ),
    (date(2026, 7, 20), date(2026, 7, 24)),
)

no_daily = plan_incremental_cumulative_snapshot(
    (),
    (date(2026, 7, 24),),
)
already_current = plan_incremental_cumulative_snapshot(
    (date(2026, 7, 26), date(2026, 7, 27)),
    (date(2026, 7, 27),),
)

rejections = []
for daily, cumulative in (
    ((date(2026, 7, 27),), (date(2026, 7, 28),)),
    ((date(2026, 7, 27), date(2026, 7, 27)), ()),
    ((datetime(2026, 7, 27, 12, 0),), ()),
):
    try:
        plan_incremental_cumulative_snapshot(daily, cumulative)
    except TypeError, ValueError:
        rejections.append(True)

assert (
    plan,
    no_daily,
    already_current,
    len(rejections),
) == (
    CumulativeSnapshotPlan(
        target_date=date(2026, 7, 27),
        base_date=date(2026, 7, 24),
        daily_dates=(date(2026, 7, 25), date(2026, 7, 27)),
    ),
    None,
    None,
    3,
)

cache: dict[DailyKey, tuple[str, ...]] = {}
calls = []


def report(day: date, params: QueryOptions) -> tuple[str, ...]:
    calls.append((day, params["region"]))
    return () if params["region"] == "west" else ("open",)


today = date(2026, 7, 27)
options = {"region": "west", "status": "open"}
assert daily_rows(today, options, cache=cache, query=report) == ()
reordered = {"status": "open", "region": "west"}
assert daily_rows(today, reordered, cache=cache, query=report) == ()
options["region"] = "east"
assert daily_rows(today, options, cache=cache, query=report) == ("open",)
tomorrow = date(2026, 7, 28)
assert daily_rows(tomorrow, options, cache=cache, query=report) == ("open",)
assert calls == [(today, "west"), (today, "east"), (tomorrow, "east")]
```

## Trade-offs and Limitations

Both inputs are independently materialized, capped at 10,000 dates, checked
for duplicates, and sorted, so the function uses linear memory and
`O(n log n)` time. It accepts only exact `date` instances and deliberately
rejects `datetime`, whose time and timezone components would otherwise be
discarded by date-only comparisons.

The latest cumulative date is assumed to be a usable base; older cumulative
dates are retained by the caller but do not appear in the plan. Gaps between
the base and target are accepted, and dates missing from discovery cannot be
distinguished from intentionally absent partitions. The function does not
validate contents, dependencies, schemas, retention, or whether a prior
snapshot was published completely.

The cumulative planner is pure. It never opens partitions, combines records, reserves a
target name, writes output, or removes older snapshots. An executor must define
ordering semantics within each partition, failure recovery, concurrency
control, idempotency, and atomic publication before treating the target as
available.

`daily_rows` instead fills a caller-owned dictionary after a successful
query. Parameter order must have no meaning. Keep one cache per query and
input version; invalidate it when old partitions can change. A raised error
does not populate the key. This example does not evict results or prevent
concurrent misses from running the same query twice.

## Related Snippets

<!-- catalog:related:start -->
- [Select Snapshot Representatives by UTC Calendar Buckets](select-snapshot-representatives-by-utc-calendar-buckets.md)
- [Split a Half-Open UTC Range Across Ordered Storage Tiers](split-a-half-open-utc-range-across-ordered-storage-tiers.md)
- [Check Whether a Generated File Is Older Than Its Inputs](check-whether-a-generated-file-is-older-than-its-inputs.md)

[Catalog](../../README.md) / [Storage and Databases](README.md) / [Snapshots and retention](README.md#snapshots-and-retention)
<!-- catalog:related:end -->
