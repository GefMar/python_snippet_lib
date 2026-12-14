---
title: "Find the Largest Clear Square in a Boolean Grid"
snippet_type: algorithm
use_cases:
  - resource-management
  - performance-optimization
tags: [dynamic-programming, grid]
tested_python:
  - "3.14"
dependencies: []
related:
  - build-a-bounded-integer-summed-area-table-for-half-open-rectangle-sums.md
  - find-the-canonical-maximum-sum-non-empty-subrectangle-of-a-bounded-integer-matrix.md
---

# Find the Largest Clear Square in a Boolean Grid

## Idea and Problem

Locate the largest axis-aligned square of available cells while reading a rectangular grid one row at a time.

At a clear cell the largest square ending there has side one more than
the smallest side at its upper, left and upper-left neighbors. Those
three smaller squares cover the larger one except for the new corner.
A blocked cell instead ends no clear square. For any fixed side, scanning
bottom-right corners in row order also orders the top-left corners.

## When to Use

Use this to find space for a square tile in an occupancy map. Each row
is a sequence of the same width, with `True` for available cells. The
result is `(top, left, side)` with zero-based indices, preferring the
smallest top row and then the smallest left column. An empty or entirely
blocked grid returns `None`.

## Implementation

```python
from collections.abc import Iterable, Sequence


def largest_clear_square(rows: Iterable[Sequence[bool]]) -> tuple[int, int, int] | None:
    previous: list[int] = []
    best = None
    for bottom, row in enumerate(rows, start=1):
        if bottom == 1:
            previous = [0] * (len(row) + 1)
        elif len(row) + 1 != len(previous):
            raise ValueError("rows must have the same width")
        current = [0]
        for right, clear in enumerate(row, start=1):
            if type(clear) is not bool:
                raise TypeError("expected boolean cells")
            side = 1 + min(previous[right], current[-1], previous[right - 1]) if clear else 0
            current.append(side)
            if side and (best is None or side > best[2]):
                best = (bottom - side, right - side, side)
        previous = current
    return best
```

## Example

```python
grid = [
    [False, True, True, True],
    [True, True, True, True],
    [True, True, False, True],
]
assert largest_clear_square(iter(grid)) == (0, 1, 2)
assert largest_clear_square([(False,)]) is None
assert largest_clear_square([]) is None
assert largest_clear_square([(False, True), (True, True)]) == (0, 1, 1)
```

## Trade-offs and Limitations

The scan takes one step per row plus one per cell, with two rows of
working storage. It returns one location, not the contents of the tile.
It cannot find a rotated square or a larger nonsquare rectangle.
For many queries about specific candidate rectangles, consider a summed
area table instead.

## Related Snippets

<!-- catalog:related:start -->
- [Build an Integer Summed-Area Table for Half-Open Rectangle Sums](build-a-bounded-integer-summed-area-table-for-half-open-rectangle-sums.md)
- [Find the Maximum-Sum Non-Empty Rectangle in an Integer Matrix](find-the-canonical-maximum-sum-non-empty-subrectangle-of-a-bounded-integer-matrix.md)

[Catalog](../../README.md) / [Algorithms and Data Structures](README.md) / [Dynamic programming](README.md#dynamic-programming)
<!-- catalog:related:end -->
