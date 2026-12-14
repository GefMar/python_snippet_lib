---
title: "Find Unassigned SQLite Records When Child Keys Can Be Null"
snippet_type: recipe
use_cases:
  - validation
  - persistence
tags: [sqlite-queries, null-handling, sqlite]
tested_python:
  - "3.14"
dependencies: []
related:
  - compare-sqlite-row-multiplicities-with-a-signed-union.md
  - audit-existing-sqlite-foreign-key-violations-without-changing-enforcement.md
---

# Find Unassigned SQLite Records When Child Keys Can Be Null

## Idea and Problem

Find parent rows with no matching child even when some children have no parent assigned.

A single null in the result of a subquery can turn a nonmatch with `NOT IN` into an unknown comparison. A `WHERE` clause drops that row. Instead, ask whether any child row satisfies an equality test against the current parent.

## When to Use

Use this for an assignment report with non-null integer parent IDs, optional references and potentially many children per parent. The query expects the default tuple row factory and a result small enough to collect.

## Implementation

```python
import sqlite3
from contextlib import closing


def empty_teams(db: sqlite3.Connection) -> list[int]:
    rows = db.execute("""
        SELECT g.id FROM teams AS g
        WHERE NOT EXISTS (
            SELECT 1 FROM items AS i WHERE i.team_id = g.id
        )
        ORDER BY g.id
    """)
    return [team_id for (team_id,) in rows]
```

## Example

```python
with closing(sqlite3.connect(":memory:", autocommit=True)) as db:
    db.executescript("""
        CREATE TABLE teams(id INTEGER PRIMARY KEY);
        CREATE TABLE items(team_id INTEGER REFERENCES teams(id));
        CREATE INDEX by_team ON items(team_id);
        INSERT INTO teams VALUES (1), (2), (3);
    """)
    before = empty_teams(db)
    db.execute("INSERT INTO items VALUES (2), (2), (NULL)")
    missed = db.execute(
        "SELECT id FROM teams WHERE id NOT IN (SELECT team_id FROM items)"
    ).fetchall()
    after = empty_teams(db)
assert before == [1, 2, 3]
assert missed == [] and after == [1, 3]
```

## Trade-offs and Limitations

The index supports lookups by parent ID; without it, repeated scans can be expensive. This report ignores unassigned children and does not check referential integrity. If null is meant to match null in a different schema, ordinary equality is not the appropriate comparison.

## Related Snippets

<!-- catalog:related:start -->
- [Compare SQLite Row Multiplicities with a Signed Union](compare-sqlite-row-multiplicities-with-a-signed-union.md)
- [Audit Existing SQLite Foreign Key Violations Without Changing Enforcement](audit-existing-sqlite-foreign-key-violations-without-changing-enforcement.md)

[Catalog](../../README.md) / [Storage and Databases](README.md) / [SQLite queries](README.md#sqlite-queries)
<!-- catalog:related:end -->
