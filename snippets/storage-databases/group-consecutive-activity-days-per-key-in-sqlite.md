---
title: "Group Consecutive Activity Days per Key in SQLite"
snippet_type: recipe
use_cases:
  - data-transformation
  - persistence
tags: [sqlite-queries, window-functions, sqlite]
tested_python:
  - "3.14"
dependencies: []
related:
  - compare-sqlite-row-multiplicities-with-a-signed-union.md
  - ../data-processing/aggregate-consecutive-values-into-weighted-runs.md
---

# Group Consecutive Activity Days per Key in SQLite

## Idea and Problem

Collapse duplicate events into inclusive runs of consecutive active days for each key.

Number distinct days in increasing order within each key. Consecutive days increase by one just like their row numbers, so the difference stays constant until a gap. Removing duplicates before numbering prevents repeated observations from moving the boundary.

## When to Use

Use this for a bounded activity report where `day` is a nonnegative integer day index on a common calendar and `label` is non-null text. Convert local dates to day numbers before inserting events. Use SQLite with window function support and the default tuple row factory.

## Implementation

```python
import sqlite3
from contextlib import closing


def activity_runs(db: sqlite3.Connection) -> list[tuple[str, int, int, int]]:
    query = """
        WITH days AS (
            SELECT DISTINCT label, day FROM activity
        ), numbered AS (
            SELECT label, day,
                   day - row_number() OVER (PARTITION BY label ORDER BY day) AS island
            FROM days
        )
        SELECT label, min(day), max(day), count(*)
        FROM numbered
        GROUP BY label, island
        ORDER BY label, min(day)
    """
    with closing(db.execute(query)) as cursor:
        return cursor.fetchall()
```

## Example

```python
with closing(sqlite3.connect(":memory:")) as db:
    db.execute("CREATE TABLE activity (label TEXT NOT NULL, day INTEGER NOT NULL)")
    assert activity_runs(db) == []
    db.executemany(
        "INSERT INTO activity VALUES (?, ?)",
        [("a", 5), ("b", 3), ("a", 2), ("a", 3), ("a", 2), ("b", 4)],
    )
    runs = activity_runs(db)

assert runs == [("a", 2, 3, 2), ("a", 5, 5, 1), ("b", 3, 4, 2)]
```

## Trade-offs and Limitations

The final count measures distinct active days, not event volume. A missing day always breaks the run, including weekends. The query may sort or materialize intermediate rows, and the result list must fit in memory. An index on `(label, day)` can help with deduplication but does not guarantee a sort-free plan.

## Related Snippets

<!-- catalog:related:start -->
- [Compare SQLite Row Multiplicities with a Signed Union](compare-sqlite-row-multiplicities-with-a-signed-union.md)
- [Aggregate Consecutive Values into Weighted Runs](../data-processing/aggregate-consecutive-values-into-weighted-runs.md)

[Catalog](../../README.md) / [Storage and Databases](README.md) / [SQLite queries](README.md#sqlite-queries)
<!-- catalog:related:end -->
