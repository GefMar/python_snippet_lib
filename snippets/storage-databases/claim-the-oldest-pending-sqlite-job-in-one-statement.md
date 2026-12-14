---
title: "Claim the Oldest Pending SQLite Job in One Statement"
snippet_type: recipe
use_cases:
  - persistence
  - concurrency-control
tags: [sqlite-transactions, job-queue, sqlite]
tested_python:
  - "3.14"
dependencies: []
related:
  - compare-and-swap-a-versioned-sqlite-setting-with-one-conditional-update.md
  - skip-unchanged-sqlite-upserts-with-a-null-safe-where-clause.md
---

# Claim the Oldest Pending SQLite Job in One Statement

## Idea and Problem

Select and mark one pending job without leaving a gap between a separate read and write.

Order the candidates by arrival tick and then by unique ID to break ties. Update the chosen row and return its ID directly. If no job is available, the subquery yields null and nothing matches.

## When to Use

Use this for a small local queue on SQLite 3.35 or later. Each worker uses its own connection with ordinary tuple rows. Use integer ticks and a unique integer primary key. The caller owns transaction boundaries.

## Implementation

```python
import sqlite3
from contextlib import closing


def claim_job(db: sqlite3.Connection) -> int | None:
    sql = """
        UPDATE jobs SET state = 'running'
        WHERE id = (
            SELECT id FROM jobs WHERE state = 'pending'
            ORDER BY arrival, id LIMIT 1
        )
        RETURNING id
    """
    with closing(db.execute(sql)) as cursor:
        row = cursor.fetchone()
        return None if row is None else row[0]
```

## Example

```python
with closing(sqlite3.connect(":memory:", autocommit=False)) as db:
    db.execute("CREATE TABLE jobs (id INTEGER PRIMARY KEY, arrival INTEGER, state TEXT)")
    db.executemany("INSERT INTO jobs VALUES (?, ?, 'pending')", [(1, 8), (3, 5), (0, 5)])
    db.commit()
    first = claim_job(db)
    db.rollback()
    with db:
        claimed = [claim_job(db) for _ in range(4)]

assert first == 0 and claimed == [0, 3, 1, None]
```

## Trade-offs and Limitations

A returned ID is not a commit receipt. Commit successfully before starting external work. A busy writer can cause an error rather than an empty result. An index on `(state, arrival, id)` helps selection. A crash after commit can strand a running job; recovery needs its own policy.

## Related Snippets

<!-- catalog:related:start -->
- [Compare and Swap a Versioned SQLite Setting with One Conditional Update](compare-and-swap-a-versioned-sqlite-setting-with-one-conditional-update.md)
- [Skip Unchanged SQLite Upserts with a Null-Safe WHERE Clause](skip-unchanged-sqlite-upserts-with-a-null-safe-where-clause.md)

[Catalog](../../README.md) / [Storage and Databases](README.md) / [SQLite transactions](README.md#sqlite-transactions)
<!-- catalog:related:end -->
