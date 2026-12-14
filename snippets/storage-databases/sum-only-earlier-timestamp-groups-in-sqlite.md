---
title: "Sum Only Earlier Timestamp Groups in SQLite"
snippet_type: recipe
use_cases:
  - data-transformation
  - persistence
tags: [sqlite-queries, window-functions, sqlite]
tested_python:
  - "3.14"
dependencies: []
related:
  - group-consecutive-activity-days-per-key-in-sqlite.md
  - ../data-processing/join-bounded-strictly-increasing-sequences-by-the-latest-prior-timestamp.md
---

# Sum Only Earlier Timestamp Groups in SQLite

## Idea and Problem

Give every observation the total for its key strictly before its timestamp, even when several rows share that time.

A frame ending one row before the current row can still include a peer with the same timestamp. Use `GROUPS` to step back one distinct timestamp instead. Keep the unique event ID in the output ordering only, so it does not split ties in the window.

## When to Use

Use this for a bounded event report with simultaneous updates. The table has a unique integer ID, a non-null text key, integer ticks and non-null signed integer deltas. Use SQLite with `GROUPS` support and the default tuple row factory.

## Implementation

```python
import sqlite3
from contextlib import closing


def earlier_totals(db: sqlite3.Connection) -> list[tuple[int, int]]:
    query = """
        SELECT id, coalesce(sum(delta) OVER (
            PARTITION BY label
            ORDER BY tick
            GROUPS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING
        ), 0)
        FROM events
        ORDER BY id
    """
    with closing(db.execute(query)) as cursor:
        return cursor.fetchall()
```

## Example

```python
with closing(sqlite3.connect(":memory:")) as db:
    db.execute(
        "CREATE TABLE events (id INTEGER PRIMARY KEY, label TEXT, tick INTEGER, delta INTEGER)"
    )
    db.executemany(
        "INSERT INTO events VALUES (?, ?, ?, ?)",
        [(1, "a", 9, 3), (2, "a", 2, 8), (3, "a", 9, -5), (4, "b", 9, 4), (5, "a", 11, 1)],
    )
    totals = earlier_totals(db)

assert totals == [(1, 8), (2, 0), (3, 8), (4, 0), (5, 6)]
```

## Trade-offs and Limitations

An empty frame contributes zero. The query may sort the input, and integer sums can overflow even if a later delta would reduce the total. Filtering rows before the window changes the history; apply reporting cutoffs in an outer query if earlier rows must still contribute. For an explicit order within a tick, use a unique tie breaker and a row frame instead.

## Related Snippets

<!-- catalog:related:start -->
- [Group Consecutive Activity Days per Key in SQLite](group-consecutive-activity-days-per-key-in-sqlite.md)
- [Join Strictly Increasing Sequences by the Latest Prior Timestamp](../data-processing/join-bounded-strictly-increasing-sequences-by-the-latest-prior-timestamp.md)

[Catalog](../../README.md) / [Storage and Databases](README.md) / [SQLite queries](README.md#sqlite-queries)
<!-- catalog:related:end -->
