---
title: "Cache a JSON Snapshot Across Runs with an Explicit Expiry"
snippet_type: recipe
use_cases:
  - caching
  - persistence
  - validation
tags: [snapshots-and-retention, caching]
tested_python:
  - "3.14"
dependencies: []
related:
  - replace-a-file-atomically-with-a-sibling-temporary-file.md
  - ../reliability-resilience/cache-values-with-a-monotonic-ttl-and-early-jitter.md
  - decide-whether-to-restore-a-versioned-snapshot.md
---

# Cache a JSON Snapshot Across Runs with an Explicit Expiry

## Idea and Problem

Reuse a saved list of identifiers between runs until its recorded age reaches a caller-defined limit.

Store the creation time alongside the data. A file's metadata can
change without a refresh, and a monotonic reading is not a portable
timestamp across restarts. Use Unix time for the snapshot, reject
future timestamps and replace the old file only after preparing a
complete new document.

## When to Use

Use one dedicated path per query in an existing, trusted directory.
The loader returns a small list of positive integers. An empty list
is a valid hit. Pass the lifetime in whole seconds; zero disables
reuse. Set `force=True` to skip reading the previous snapshot.

## Implementation

```python
import json
import time
from collections.abc import Callable
from pathlib import Path
from tempfile import TemporaryDirectory


def unique_fields(pairs: list[tuple[str, object]]) -> dict[str, object]:
    fields = dict(pairs)
    if len(fields) != len(pairs):
        raise ValueError("duplicate snapshot field")
    return fields


def checked_ids(value: object) -> list[int]:
    if type(value) is not list or any(type(item) is not int or item <= 0 for item in value):
        raise ValueError("expected a list of positive integer identifiers")
    return value


def read_snapshot(path: Path) -> tuple[int, list[int]] | None:
    try:
        entry = json.loads(path.read_text(encoding="utf-8"), object_pairs_hook=unique_fields)
        if type(entry) is not dict or entry.keys() != {"created_ns", "ids"}:
            return None
        stamp = entry["created_ns"]
        if type(stamp) is not int or stamp < 0:
            return None
        return stamp, checked_ids(entry["ids"])
    except FileNotFoundError, ValueError, RecursionError:
        return None


def cached_ids(
    path: Path,
    load: Callable[[], list[int]],
    *,
    ttl_seconds: int,
    force: bool = False,
    clock_ns: Callable[[], int] = time.time_ns,
) -> list[int]:
    if type(ttl_seconds) is not int or ttl_seconds < 0:
        raise ValueError("expected a nonnegative lifetime in seconds")
    if type(force) is not bool:
        raise TypeError("expected a boolean refresh flag")

    def now() -> int:
        stamp = clock_ns()
        if type(stamp) is not int or stamp < 0:
            raise ValueError("expected nonnegative Unix nanoseconds")
        return stamp

    if not force and ttl_seconds:
        previous = read_snapshot(path)
        if previous is not None:
            created, ids = previous
            if 0 <= now() - created < ttl_seconds * 1_000_000_000:
                return ids

    fresh = checked_ids(load())
    payload = json.dumps({"created_ns": now(), "ids": fresh}).encode("utf-8")
    with TemporaryDirectory(dir=path.parent) as directory:
        staged = Path(directory) / "snapshot.json"
        staged.write_bytes(payload)
        staged.replace(path)
    return fresh
```

## Example

```python
with TemporaryDirectory() as directory:
    cache = Path(directory) / "keys.json"
    answers = iter([[], [7], [8], [9]])

    def lookup(stamp: int, *, force: bool = False) -> list[int]:
        return cached_ids(
            cache,
            lambda: next(answers),
            ttl_seconds=1,
            force=force,
            clock_ns=lambda: stamp,
        )

    assert lookup(0) == []
    assert lookup(999_999_999) == []
    assert lookup(1_000_000_000) == [7]
    assert lookup(1_000_000_001, force=True) == [8]
    cache.write_bytes(b'{"created_ns":')
    assert lookup(1_000_000_002) == [9]

    before = cache.read_bytes()
    try:
        cached_ids(cache, lambda: [False], ttl_seconds=1, force=True)
    except ValueError:
        assert cache.read_bytes() == before
    else:
        raise AssertionError("an invalid refresh must not replace the snapshot")
    saved = json.loads(before)

assert saved == {"created_ns": 1_000_000_002, "ids": [9]}
```

## Trade-offs and Limitations

Missing, malformed and expired snapshots are misses. Other filesystem
errors propagate, as do loader failures. The timestamp is sampled
after loading. Clock corrections still affect apparent age, and the
current caller's lifetime determines freshness.

The temporary file is closed before replacement on the same filesystem.
Readers see either version where the filesystem supports atomic
replacement. This does not guarantee durability after power loss,
preserve the old file's permissions or prevent concurrent refreshes.
Use a private directory and a single writer. Change the path when
the query or document schema changes.

## Related Snippets

<!-- catalog:related:start -->
- [Replace a File Atomically with a Sibling Temporary File](replace-a-file-atomically-with-a-sibling-temporary-file.md)
- [Cache Values with a Monotonic TTL and Early Jitter](../reliability-resilience/cache-values-with-a-monotonic-ttl-and-early-jitter.md)
- [Decide Whether to Restore a Versioned Snapshot](decide-whether-to-restore-a-versioned-snapshot.md)

[Catalog](../../README.md) / [Storage and Databases](README.md) / [Snapshots and retention](README.md#snapshots-and-retention)
<!-- catalog:related:end -->
