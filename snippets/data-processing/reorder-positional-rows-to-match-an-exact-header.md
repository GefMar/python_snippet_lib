---
title: "Reorder Positional Rows to Match an Exact Header"
snippet_type: recipe
use_cases:
  - data-transformation
  - validation
tags: [tables-and-columns, headers]
tested_python:
  - "3.14"
dependencies: []
related:
  - reject-ambiguous-dictreader-headers-and-ragged-csv-rows.md
  - build-named-rows-from-columns-with-strict-zip.md
---

# Reorder Positional Rows to Match an Exact Header

## Idea and Problem

Reorder cells in a stream of positional rows using one checked permutation of the input header.

Map each source column to its index once. Require unique names on both
sides and identical sets of names. The target order then determines the
index sequence to read for every row, without building a dictionary per
record.

## When to Use

Use this for tabular extracts that permit reordered columns but not
schema changes. Headers and individual rows must be lists or tuples.
Each header contains at least one name, and names are nonempty strings
compared literally. Pass an iterable of rows, not a mapping. The generator
yields tuples in the requested order and preserves cell values.

## Implementation

```python
from collections.abc import Iterable, Iterator, Mapping


def reorder_rows[T](
    source: list[str] | tuple[str, ...],
    target: list[str] | tuple[str, ...],
    rows: Iterable[list[T] | tuple[T, ...]],
) -> Iterator[tuple[T, ...]]:
    for header in (source, target):
        if not isinstance(header, (list, tuple)):
            raise TypeError("expected a list or tuple header")
        if not header or any(type(name) is not str or not name for name in header):
            raise ValueError("expected nonempty column names")
        if len(set(header)) != len(header):
            raise ValueError("duplicate column name")

    positions = {name: i for i, name in enumerate(source)}
    if positions.keys() != set(target):
        raise ValueError("column names differ")
    order = [positions[name] for name in target]
    if isinstance(rows, (str, bytes, bytearray, Mapping)):
        raise TypeError("expected a stream of rows")
    for number, row in enumerate(rows, start=1):
        if not isinstance(row, (list, tuple)):
            raise TypeError("expected a list or tuple row")
        if len(row) != len(order):
            raise ValueError(f"wrong width at row {number}")
        yield tuple(row[i] for i in order)
```

## Example

```python
source = ["quantity", "name"]
target = ["name", "quantity"]
stream = reorder_rows(source, target, iter([(0, "tea"), (None, "rice"), (1,)]))
assert next(stream) == ("tea", 0)
assert next(stream) == ("rice", None)
try:
    next(stream)
except ValueError as error:
    problem = str(error)
else:
    raise AssertionError("ragged row accepted")
assert problem == "wrong width at row 3"
```

## Trade-offs and Limitations

Header validation runs on first iteration, before consuming rows.
A malformed later row raises after earlier results may have been used.
Validate before committing an entire import if partial results are
unacceptable. Each row takes linear work in the column count. The
permutation needs linear space, and the output shares cell objects
rather than copying their contents.

## Related Snippets

<!-- catalog:related:start -->
- [Reject Ambiguous DictReader Headers and Ragged CSV Rows](reject-ambiguous-dictreader-headers-and-ragged-csv-rows.md)
- [Build Named Rows from Columns with Strict Zip](build-named-rows-from-columns-with-strict-zip.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Tables and columns](README.md#tables-and-columns)
<!-- catalog:related:end -->
