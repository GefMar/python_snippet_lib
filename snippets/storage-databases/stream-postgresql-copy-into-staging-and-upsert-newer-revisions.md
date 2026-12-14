---
title: "Stream PostgreSQL COPY into Staging and Upsert Newer Revisions"
snippet_type: integration
use_cases:
  - persistence
  - data-transformation
tags: [database-writes, postgresql, psycopg]
tested_python:
  - "3.14"
dependencies:
  - name: psycopg
    version: "3.3.10"
  - name: psycopg-binary
    version: "3.3.10"
related:
  - skip-unchanged-sqlite-upserts-with-a-null-safe-where-clause.md
  - ../data-processing/select-one-record-per-key-with-an-explicit-ranking-rule.md
---

# Stream PostgreSQL COPY into Staging and Upsert Newer Revisions

## Idea and Problem

Stream rows into a temporary PostgreSQL table, choose the highest revision per key and update the target only when the incoming revision is newer.

## When to Use

Use this for complete replacement values with a monotonically increasing revision per key. A batch may contain multiple revisions of the same key. Reject repeated key and revision pairs inside a batch, even when their values agree. Against the stored row, an equal revision is a no-op.

Use a dedicated, idle connection in autocommit mode with a trusted search path. The example uses PostgreSQL 17 and a session-local target with the same columns and primary key as a persistent table. Set `EXAMPLE_PG_DSN` to a disposable database where temporary tables are allowed.

## Implementation

```python
import os
from collections.abc import Iterable

import psycopg
from psycopg.pq import TransactionStatus


def apply_readings(conn: psycopg.Connection, rows: Iterable[tuple[int, int, str]]) -> int:
    if not conn.autocommit or conn.info.transaction_status != TransactionStatus.IDLE:
        raise ValueError("use an idle autocommit connection")
    with conn.transaction(), conn.cursor() as cur:
        cur.execute("""
            CREATE TEMP TABLE incoming_readings (
                meter bigint, revision bigint, reading text NOT NULL,
                PRIMARY KEY (meter, revision)
            ) ON COMMIT DROP
        """)
        with cur.copy(
            "COPY pg_temp.incoming_readings (meter, revision, reading) FROM STDIN"
        ) as copy:
            for row in rows:
                copy.write_row(row)
        cur.execute("""
            INSERT INTO readings AS current_row (meter, revision, reading)
            SELECT DISTINCT ON (meter) meter, revision, reading
            FROM pg_temp.incoming_readings
            ORDER BY meter, revision DESC
            ON CONFLICT (meter) DO UPDATE
            SET revision = excluded.revision, reading = excluded.reading
            WHERE excluded.revision > current_row.revision
        """)
        return cur.rowcount
```

## Example

```python
with psycopg.connect(os.environ["EXAMPLE_PG_DSN"], autocommit=True) as db:
    db.execute("""
        CREATE TEMP TABLE readings (
            meter bigint PRIMARY KEY, revision bigint NOT NULL, reading text NOT NULL
        )
    """)
    batch = iter([(1, 3, "high"), (1, 1, "low"), (2, 2, "start")])
    assert apply_readings(db, batch) == 2
    assert apply_readings(db, [(1, 3, "ignored"), (2, 1, "old")]) == 0
    assert apply_readings(db, [(2, 4, "new")]) == 1
    try:
        apply_readings(db, [(3, 1, "first"), (3, 1, "second")])
    except psycopg.errors.UniqueViolation:
        pass
    else:
        raise AssertionError("ambiguous revision accepted")
    assert apply_readings(db, []) == 0
    stored = db.execute("SELECT meter, revision, reading FROM readings ORDER BY meter").fetchall()
assert stored == [(1, 3, "high"), (2, 4, "new")]
```

## Trade-offs and Limitations

The COPY loop consumes the input once. PostgreSQL still needs temporary storage, a uniqueness index and possibly a sort. Selecting one winner per key prevents the same upsert statement from updating a row twice. The count excludes skipped rows, which can still be locked. A source error or SQL failure rolls back the transaction. A lost connection during commit can leave the outcome unknown. This policy does not detect divergent values at an already stored revision or combine partial updates.

## Related Snippets

<!-- catalog:related:start -->
- [Skip Unchanged SQLite Upserts with a Null-Safe WHERE Clause](skip-unchanged-sqlite-upserts-with-a-null-safe-where-clause.md)
- [Select One Record per Key with an Explicit Ranking Rule](../data-processing/select-one-record-per-key-with-an-explicit-ranking-rule.md)

[Catalog](../../README.md) / [Storage and Databases](README.md) / [Database writes](README.md#database-writes)
<!-- catalog:related:end -->
