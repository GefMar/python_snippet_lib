---
title: "Map Flat Offsets Back to Ragged Row Coordinates"
snippet_type: recipe
use_cases:
  - data-transformation
  - performance-optimization
tags: [tables-and-columns, ragged-rows, bisect]
tested_python:
  - "3.14"
dependencies: []
related:
  - transpose-bounded-ragged-exact-string-rows-with-none-for-missing-cells.md
  - build-canonical-csr-arrays-from-bounded-integer-coordinate-entries.md
---

# Map Flat Offsets Back to Ragged Row Coordinates

## Idea and Problem

Recover the row and column of a flattened element without padding uneven rows or enumerating their cells.

Store the exclusive end offset of each row. The first end strictly
greater than the requested offset identifies the row. A right bisection
skips all repeated ends, including empty rows at a boundary. Subtract the
preceding end to recover the column.

## When to Use

Use this when diagnostics refer to positions in a concatenated buffer
and you know the original row lengths. Supply nonnegative integers in
row order and a stream of zero-based offsets. Results are zero-based
`(row, column)` pairs in query order. Each offset must refer to a cell,
not the position just past the buffer.

## Implementation

```python
from bisect import bisect_right
from collections.abc import Iterable, Iterator


def row_coordinates(lengths: Iterable[int], offsets: Iterable[int]) -> Iterator[tuple[int, int]]:
    ends = []
    total = 0
    for length in lengths:
        if type(length) is not int:
            raise TypeError("expected integer row lengths")
        if length < 0:
            raise ValueError("negative row length")
        total += length
        ends.append(total)

    for offset in offsets:
        if type(offset) is not int:
            raise TypeError("expected integer offsets")
        if not 0 <= offset < total:
            raise IndexError("offset outside the flattened buffer")
        row = bisect_right(ends, offset)
        start = ends[row - 1] if row else 0
        yield row, offset - start
```

## Example

```python
widths = [0, 3, 0, 0, 2, 0]
offsets = [3, 0, 4, 2, 3]
assert list(row_coordinates(iter(widths), iter(offsets))) == [
    (4, 0),
    (1, 0),
    (4, 1),
    (1, 2),
    (4, 0),
]
assert list(row_coordinates([0, 0], [])) == []
assert list(row_coordinates([10**20, 2], [10**20 + 1])) == [(1, 1)]
```

## Trade-offs and Limitations

Building the index requires linear time and space in the row count.
Each query takes logarithmic search time. All lengths are read before
the first query, but a bad offset can fail after earlier results have
been yielded. For equal positive row widths use `divmod` instead. For
separate query batches, retain the end table rather than rebuilding it.

## Related Snippets

<!-- catalog:related:start -->
- [Transpose Ragged Exact-String Rows with None for Missing Cells](transpose-bounded-ragged-exact-string-rows-with-none-for-missing-cells.md)
- [Build Canonical CSR Arrays from Integer Coordinate Entries](build-canonical-csr-arrays-from-bounded-integer-coordinate-entries.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Tables and columns](README.md#tables-and-columns)
<!-- catalog:related:end -->
