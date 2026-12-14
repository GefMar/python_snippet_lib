---
title: "Intersect Two Stepped Ranges Without Enumerating Them"
snippet_type: algorithm
use_cases:
  - data-transformation
  - performance-optimization
tags: [intervals, arithmetic-progressions]
tested_python:
  - "3.14"
dependencies: []
related:
  - combine-a-bounded-system-of-possibly-non-coprime-integer-congruences.md
  - solve-a-bounded-linear-congruence-as-a-canonical-residue-class.md
---

# Intersect Two Stepped Ranges Without Enumerating Them

## Idea and Problem

Return the shared values of two Python ranges as one ascending range without visiting their elements.

Reverse descending ranges by slicing, then intersect the half-open bounds.
A common point must be the first start plus some multiple of its step.
That multiple must also bring the point into alignment with the second
range. Divide the resulting congruence by the greatest common divisor of
the steps before using a modular inverse. All solutions repeat at the
least common multiple of the steps.

## When to Use

Use this for sparse sampling grids or recurring offsets with independent
strides. Pass two built-in range objects in either direction. Only shared
values matter, not the original traversal order. The result can be empty
even when the two spans overlap.

## Implementation

```python
from math import gcd


def common_offsets(a: range, b: range) -> range:
    if a.step < 0:
        a = a[::-1]
    if b.step < 0:
        b = b[::-1]
    low, stop = max(a.start, b.start), min(a.stop, b.stop)
    if low >= stop:
        return range(0)

    common = gcd(a.step, b.step)
    delta = b.start - a.start
    if delta % common:
        return range(0)

    modulus = b.step // common
    multiplier = (delta // common) * pow(a.step // common, -1, modulus) % modulus
    anchor = a.start + a.step * multiplier
    period = a.step * modulus
    first = low + (anchor - low) % period
    return range(first, stop, period)
```

## Example

```python
assert list(common_offsets(range(21, -2, -4), range(-1, 25, 6))) == [5, 17]
assert common_offsets(range(0, 20, 4), range(1, 20, 2)) == range(0)
assert common_offsets(range(10, 0, -1), range(4, 4)) == range(0)
huge = common_offsets(range(0, 10**40, 6), range(0, 10**40, 4))
assert huge[:3] == range(0, 36, 12)
```

## Trade-offs and Limitations

The function holds a constant number of integers and never requests the
length, which can overflow for a huge range. Arithmetic cost still grows
with operand bit length. The final shift moves the anchor to the first
solution at or above the shared lower bound. If it reaches or exceeds
the stop, the range is empty. For a few arbitrary candidate offsets,
membership tests may be easier to read.

## Related Snippets

<!-- catalog:related:start -->
- [Combine a System of Possibly Non-Coprime Integer Congruences](combine-a-bounded-system-of-possibly-non-coprime-integer-congruences.md)
- [Solve a Linear Congruence as a Canonical Residue Class](solve-a-bounded-linear-congruence-as-a-canonical-residue-class.md)

[Catalog](../../README.md) / [Algorithms and Data Structures](README.md) / [Intervals](README.md#intervals)
<!-- catalog:related:end -->
