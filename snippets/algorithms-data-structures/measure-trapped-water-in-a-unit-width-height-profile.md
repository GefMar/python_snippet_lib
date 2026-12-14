---
title: "Measure Trapped Water in a Unit-Width Height Profile"
snippet_type: algorithm
use_cases:
  - data-transformation
  - performance-optimization
tags: [sequences-and-windows, two-pointers]
tested_python:
  - "3.14"
dependencies: []
related:
  - find-the-canonical-largest-rectangle-under-a-bounded-integer-histogram.md
  - compute-full-window-trailing-maxima-with-a-monotonic-index-deque.md
---

# Measure Trapped Water in a Unit-Width Height Profile

## Idea and Problem

Calculate how many units of water remain between the columns of a height profile after overflow drains away.

Water above each column can rise only to the lower of the tallest walls
on its two sides. Process the side with the lower known wall first. The
opposite wall is already tall enough to retain that much water, regardless
of what remains between them. A taller incoming column holds nothing and
raises the known wall on its side.

## When to Use

Use this for a discrete cross section of adjacent bars with unit width
and depth. Pass a list of nonnegative integer heights. Water can drain
over either end but cannot escape through a bar or out of the plane.

## Implementation

```python
def trapped_water(heights: list[int]) -> int:
    for height in heights:
        if type(height) is not int:
            raise TypeError("expected integer heights")
        if height < 0:
            raise ValueError("heights must be nonnegative")
    left, right = 0, len(heights) - 1
    left_wall = right_wall = water = 0
    while left <= right:
        if left_wall <= right_wall:
            left_wall = max(left_wall, heights[left])
            water += left_wall - heights[left]
            left += 1
        else:
            right_wall = max(right_wall, heights[right])
            water += right_wall - heights[right]
            right -= 1
    return water
```

## Example

```python
assert trapped_water([3, 0, 2, 0, 4]) == 7
assert trapped_water([5, 0, 1, 2]) == 3
assert trapped_water([0, 3, 3, 0]) == 0
assert trapped_water([]) == 0
```

## Trade-offs and Limitations

Validation and measurement each take linear time. The scan needs random
access but only a constant number of extra integers. It returns total
volume, not water levels per column. For a two-dimensional elevation
map water may flow around an obstacle, so separate scans of the rows
would not give the right answer.

## Related Snippets

<!-- catalog:related:start -->
- [Find the Largest Rectangle in a Histogram](find-the-canonical-largest-rectangle-under-a-bounded-integer-histogram.md)
- [Track Sliding Window Maxima with a Monotonic Deque](compute-full-window-trailing-maxima-with-a-monotonic-index-deque.md)

[Catalog](../../README.md) / [Algorithms and Data Structures](README.md) / [Sequences and windows](README.md#sequences-and-windows)
<!-- catalog:related:end -->
