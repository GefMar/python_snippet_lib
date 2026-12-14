---
title: "Find the Smallest Missing Nonnegative Integer in Place"
snippet_type: algorithm
use_cases:
  - resource-management
  - performance-optimization
tags: [sequences-and-windows, in-place]
tested_python:
  - "3.14"
dependencies: []
related:
  - invert-a-validated-index-permutation-to-restore-parallel-records.md
  - sort-bounded-integers-by-counting-under-an-explicit-value-span-cap.md
---

# Find the Smallest Missing Nonnegative Integer in Place

## Idea and Problem

Find the first unused integer starting at zero by rearranging an existing list instead of allocating a set.

In a list of length `n`, the answer cannot exceed `n`. Give each value in
`[0, n)` its own index as a home. Swap it into place unless that index
already holds a copy. Inspect the displaced item at the same position
before advancing. The first index missing its own value is the answer.

## When to Use

Use this for a disposable list of occupied slot numbers when extra storage
is limited. The list must contain ordinary integers. Negative and oversized
values need no home, and duplicates are allowed. The list may change order
but retains every value with its original multiplicity.

## Implementation

```python
def first_free_slot(slots: list[int]) -> int:
    if any(type(slot) is not int for slot in slots):
        raise TypeError("expected integer slots")

    n = len(slots)
    for i in range(n):
        while 0 <= slots[i] < n:
            target = slots[i]
            if slots[target] == target:
                break
            slots[i], slots[target] = slots[target], slots[i]

    for index, value in enumerate(slots):
        if index != value:
            return index
    return n
```

## Example

```python
occupied = [3, 0, 3, -1, 1, 100]
assert first_free_slot(occupied) == 2
assert sorted(occupied) == [-1, 0, 1, 3, 3, 100]
assert first_free_slot([]) == 0
assert first_free_slot([1, 1]) == 0
assert first_free_slot([2, 0, 1]) == 3
```

## Trade-offs and Limitations

Each swap fills a new home and no swap dislodges a correctly placed
value. There are at most `n` swaps, so the total work is linear and
auxiliary storage is constant. The duplicate check prevents a swap loop
between equal values. Prefer a set and a scan from zero if other callers
rely on the original list order.

## Related Snippets

<!-- catalog:related:start -->
- [Invert a Validated Index Permutation to Restore Parallel Records](invert-a-validated-index-permutation-to-restore-parallel-records.md)
- [Sort Integers by Counting Under an Explicit Value-Span Cap](sort-bounded-integers-by-counting-under-an-explicit-value-span-cap.md)

[Catalog](../../README.md) / [Algorithms and Data Structures](README.md) / [Sequences and windows](README.md#sequences-and-windows)
<!-- catalog:related:end -->
