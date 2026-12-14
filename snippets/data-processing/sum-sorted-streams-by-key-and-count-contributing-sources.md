---
title: "Sum Sorted Streams by Key and Count Contributing Sources"
snippet_type: recipe
use_cases:
  - data-transformation
  - validation
tags: [grouping-and-ranking, merge-join, heapq]
tested_python:
  - "3.14"
dependencies: []
related:
  - co-group-bounded-sorted-integer-keys-with-full-outer-coverage.md
  - ../algorithms-data-structures/merge-bounded-sorted-integer-runs-with-observable-source-order-ties.md
---

# Sum Sorted Streams by Key and Count Contributing Sources

## Idea and Problem

Combine sorted streams into per-key totals while counting each contributing stream only once, even if it supplies many rows for a key.

Merge by the pair of key and stream number. Every source is already
sorted on this pair because its number is constant. Rows from one source
for the same key therefore arrive together. Count a contributor only
when the source number changes within a key, but add every amount.

## When to Use

Use this to reconcile sorted extracts without storing all records.
Pass one independent iterable of string and integer pairs per source.
Keys must be nondecreasing within each source. Each result contains the
key, signed total and number of source positions that provided the key.
Zero amounts count as contributions.

## Implementation

```python
from collections.abc import Iterable, Iterator
from heapq import merge
from operator import itemgetter


def _tagged(stream: Iterable[tuple[str, int]], number: int) -> Iterator[tuple[str, int, int]]:
    last_key = None
    for position, (key, amount) in enumerate(stream, start=1):
        if type(key) is not str or type(amount) is not int:
            raise TypeError("expected a text key and an integer amount")
        if last_key is not None and last_key > key:
            raise ValueError(f"source {number} is out of order at row {position}")
        yield key, number, amount
        last_key = key


def key_totals(*streams: Iterable[tuple[str, int]]) -> Iterator[tuple[str, int, int]]:
    inputs = (_tagged(stream, i) for i, stream in enumerate(streams))
    current = None
    previous_source = None
    amount = contributors = 0
    for key, number, value in merge(*inputs, key=itemgetter(0, 1)):
        if key != current:
            if current is not None:
                yield current, amount, contributors
            current = key
            amount = contributors = 0
            previous_source = None
        if number != previous_source:
            contributors += 1
            previous_source = number
        amount += value
    if current is not None:
        yield current, amount, contributors
```

## Example

```python
first = [("a", 7), ("a", -2), ("c", 4)]
second = [("a", -5), ("b", 0), ("c", 0)]
assert list(key_totals(iter(first), [], iter(second))) == [("a", 0, 2), ("b", 0, 1), ("c", 4, 2)]
assert list(key_totals()) == []

rows = key_totals([("a", 1), ("b", 2), ("c", 3), ("b", 4)])
assert next(rows) == ("a", 1, 1)
try:
    list(rows)
except ValueError as error:
    failure = str(error)
else:
    raise AssertionError("an unsorted tail was accepted")
assert failure == "source 0 is out of order at row 4"
```

## Trade-offs and Limitations

The heap holds at most one pending row per stream. With `k` streams,
each row costs at most order `log(k + 1)` heap comparisons. Ordering
checks belong in the input iterators so they also run on the last
remaining stream. Closing a group requires lookahead or exhaustion.
An endless run never produces its total, and a late failure does not
retract earlier results.

## Related Snippets

<!-- catalog:related:start -->
- [Co-Group Sorted Integer Keys with Full-Outer Coverage](co-group-bounded-sorted-integer-keys-with-full-outer-coverage.md)
- [Merge Sorted Integer Runs with Observable Source-Order Ties](../algorithms-data-structures/merge-bounded-sorted-integer-runs-with-observable-source-order-ties.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Grouping and ranking](README.md#grouping-and-ranking)
<!-- catalog:related:end -->
