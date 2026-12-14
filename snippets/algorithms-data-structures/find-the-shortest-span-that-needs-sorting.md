---
title: "Find the Shortest Span That Needs Sorting"
snippet_type: algorithm
use_cases:
  - validation
  - performance-optimization
tags: [sequences-and-windows, partial-sorting]
tested_python:
  - "3.14"
dependencies: []
related:
  - count-strict-inversions-in-a-bounded-integer-sequence.md
  - find-each-next-strictly-greater-index-in-a-bounded-integer-sequence.md
---

# Find the Shortest Span That Needs Sorting

## Idea and Problem

Locate the smallest slice whose sort puts an entire integer sequence in nondecreasing order.

A value below some earlier value must be inside the repair span, as must
the earlier value. A running maximum finds the last such right endpoint.
A running minimum in reverse finds the first left endpoint. Sorting between
them suffices because every inversion lies entirely inside those boundaries.

## When to Use

Use this to identify which records to reorder when an otherwise sorted batch
contains late arrivals. Pass a list or tuple of integer keys in record order.
The result is a zero-based half-open span or `None` if no change is needed.
Equal keys are already in order.

## Implementation

```python
def repair_span(keys: list[int] | tuple[int, ...]) -> tuple[int, int] | None:
    if not keys:
        return None
    largest = keys[0]
    stop = 0
    for i, key in enumerate(keys):
        if key < largest:
            stop = i + 1
        else:
            largest = key
    if not stop:
        return None

    smallest = keys[stop - 1]
    start = stop - 1
    for i in range(stop - 2, -1, -1):
        if keys[i] > smallest:
            start = i
        else:
            smallest = keys[i]
    return start, stop
```

## Example

```python
times = [10, 12, 14, 14, 11, 14, 17]
span = repair_span(times)
assert span == (1, 5)
start, stop = span
times[start:stop] = sorted(times[start:stop])
assert times == [10, 11, 12, 14, 14, 14, 17]
assert repair_span(times) is None
assert repair_span([]) is None
assert repair_span((3, 2, 1)) == (0, 3)
```

## Trade-offs and Limitations

Locating the span takes linear time and constant extra space without
mutating the keys. Repairing the slice costs extra. If only the sorted
output matters, sort the whole list directly: Python already exploits
ordered runs. The reverse scan needs random access, not a one-shot iterator.

## Related Snippets

<!-- catalog:related:start -->
- [Count Strict Inversions in an Integer Sequence](count-strict-inversions-in-a-bounded-integer-sequence.md)
- [Find Each Next Strictly Greater Index in an Integer Sequence](find-each-next-strictly-greater-index-in-a-bounded-integer-sequence.md)

[Catalog](../../README.md) / [Algorithms and Data Structures](README.md) / [Sequences and windows](README.md#sequences-and-windows)
<!-- catalog:related:end -->
