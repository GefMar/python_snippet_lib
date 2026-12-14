---
title: "Count Contiguous Spans with Sums Divisible by a Modulus"
snippet_type: algorithm
use_cases:
  - data-transformation
  - performance-optimization
tags: [sequences-and-windows, prefix-sums]
tested_python:
  - "3.14"
dependencies: []
related:
  - find-the-first-non-empty-contiguous-integer-span-with-an-exact-sum.md
  - count-index-distinct-pairs-with-a-target-sum-in-a-sorted-sequence.md
---

# Count Contiguous Spans with Sums Divisible by a Modulus

## Idea and Problem

Count nonempty contiguous spans whose sums are divisible by a positive integer in one pass.

The sum between two prefix boundaries is divisible by the modulus exactly
when their prefix remainders match. Each new boundary therefore completes
one span for each previous occurrence of its remainder. Include the empty
prefix at remainder zero, and count matches before recording the new
boundary so that a span never matches itself at length zero.

## When to Use

Use this to count segments of a transaction stream whose net change is a
whole number of batches. Supply a finite iterable of signed integers and a
positive integer batch size. Overlapping spans and spans with equal content
at different indices count separately. Zero sums qualify.

## Implementation

```python
from collections.abc import Iterable


def count_divisible_spans(changes: Iterable[int], modulus: int) -> int:
    if type(modulus) is not int:
        raise TypeError("expected an integer modulus")
    if modulus <= 0:
        raise ValueError("the modulus must be positive")
    counts = {0: 1}
    matches = remainder = 0
    for change in changes:
        if type(change) is not int:
            raise TypeError("expected integer changes")
        remainder = (remainder + change) % modulus
        previous = counts.get(remainder, 0)
        matches += previous
        counts[remainder] = previous + 1
    return matches
```

## Example

```python
changes = [4, -1, 3]
assert count_divisible_spans(iter(changes), 3) == 3
assert count_divisible_spans([5, -5, 0], 7) == 3
assert count_divisible_spans([], 2) == 0
assert count_divisible_spans(changes, 1) == 6
```

## Trade-offs and Limitations

With constant-cost arithmetic and expected constant-time dictionary
access the scan takes linear time. It stores at most the smaller of the
modulus and the number of prefix boundaries. The count can be quadratic
in the input length. To enumerate spans, keep the positions for each
remainder instead of just a frequency and budget for the output.

## Related Snippets

<!-- catalog:related:start -->
- [Find the First Non-Empty Contiguous Integer Span with an Exact Sum](find-the-first-non-empty-contiguous-integer-span-with-an-exact-sum.md)
- [Count Index-Distinct Pairs with a Target Sum in a Sorted Sequence](count-index-distinct-pairs-with-a-target-sum-in-a-sorted-sequence.md)

[Catalog](../../README.md) / [Algorithms and Data Structures](README.md) / [Sequences and windows](README.md#sequences-and-windows)
<!-- catalog:related:end -->
