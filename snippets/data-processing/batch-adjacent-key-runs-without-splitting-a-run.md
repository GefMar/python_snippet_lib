---
title: "Batch Adjacent Key Runs Without Splitting a Run"
snippet_type: recipe
use_cases:
  - data-transformation
  - resource-management
tags: [streams-and-batching, groupby, itertools]
tested_python:
  - "3.14"
dependencies: []
related:
  - batch-items-by-estimated-byte-size.md
  - aggregate-consecutive-values-into-weighted-runs.md
---

# Batch Adjacent Key Runs Without Splitting a Run

## Idea and Problem

Pack adjacent rows with equal keys into the fewest ordered batches that respect a row limit and never split a run.

Fill the current batch with whole runs until the next run would overflow
it. This greedy choice covers at least as many initial runs as any legal
first batch. Starting later in the remaining input cannot increase the
number of batches needed, since removing a prefix leaves valid batches.

## When to Use

Use this for ordered exports where related rows must travel together.
Pass a stream, a key function and a positive row limit. The generator
yields nonempty tuples of original rows. Equal keys separated by other
keys form separate runs. Group the input beforehand if every row for a
key must stay together.

## Implementation

```python
from collections.abc import Callable, Iterable, Iterator
from itertools import groupby


def batch_runs[T](
    rows: Iterable[T], key: Callable[[T], object], limit: int
) -> Iterator[tuple[T, ...]]:
    if type(limit) is not int:
        raise TypeError("expected an integer row limit")
    if limit < 1:
        raise ValueError("the row limit must be positive")

    batch: list[T] = []
    for _, group in groupby(rows, key):
        run: list[T] = []
        for row in group:
            if len(run) == limit:
                raise ValueError("a single run exceeds the row limit")
            run.append(row)
        if len(batch) + len(run) > limit:
            yield tuple(batch)
            batch.clear()
        batch.extend(run)
    if batch:
        yield tuple(batch)
```

## Example

```python
rows = [("a", 1), ("a", 2), ("b", 3), ("b", 4), ("a", 5)]
batches = list(batch_runs(iter(rows), lambda row: row[0], 3))
assert batches == [tuple(rows[:2]), tuple(rows[2:])]
try:
    list(batch_runs(["x", "x", "x"], str, 2))
except ValueError:
    pass
else:
    raise AssertionError("an oversized run must not be split")
assert list(batch_runs([], str, 3)) == []
```

## Trade-offs and Limitations

The scan takes linear work for constant-cost keys and comparisons.
Storage grows with the row limit, not the stream length. Reading a
complete run may consume the first row of the next one as lookahead.
An oversized run fails on its first excess row, possibly after earlier
batches were emitted. This policy does not constrain serialized size.

## Related Snippets

<!-- catalog:related:start -->
- [Batch Items by Estimated Byte Size](batch-items-by-estimated-byte-size.md)
- [Aggregate Consecutive Values into Weighted Runs](aggregate-consecutive-values-into-weighted-runs.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Streams and batching](README.md#streams-and-batching)
<!-- catalog:related:end -->
