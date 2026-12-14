---
title: "Convert Integer Deltas While Rounding Every Running Total"
snippet_type: recipe
use_cases:
  - data-transformation
  - interoperability
tags: [precision-and-rounding, running-totals, fractions]
tested_python:
  - "3.14"
dependencies: []
related:
  - round-signed-integer-quantities-to-a-step-with-ties-to-even.md
  - build-quantized-decimal-views-with-deltas-at-explicit-scales.md
---

# Convert Integer Deltas While Rounding Every Running Total

## Idea and Problem

Convert signed increments to coarser units so that every running total agrees with rounding the exact cumulative amount once.

Rounding each increment separately can discard repeated small changes.
Instead, sum the original integers, divide the total by a fixed conversion
factor as an exact fraction and round to the nearest integer with ties to
even. Emit the difference from the previous rounded total. Those differences
telescope, leaving the correct rounded total at every prefix.

## When to Use

Use this when an export stores changes in whole units but consumers need
the correct cumulative position after every row. The starting total is
zero. Supply a stream of integer changes and a positive integer number
of input units per output unit.

## Implementation

```python
from collections.abc import Iterable, Iterator
from fractions import Fraction


def converted_deltas(changes: Iterable[int], units: int) -> Iterator[int]:
    if type(units) is not int:
        raise TypeError("expected an integer conversion factor")
    if units <= 0:
        raise ValueError("units must be positive")

    total = previous = 0
    for change in changes:
        if type(change) is not int:
            raise TypeError("expected integer changes")
        total += change
        current = round(Fraction(total, units))
        yield current - previous
        previous = current
```

## Example

```python
milliseconds = [400, 400, 400, -300, -900]
seconds = list(converted_deltas(iter(milliseconds), 1000))
assert seconds == [0, 1, 0, 0, -1]
assert list(converted_deltas([1, 2, 2], 2)) == [0, 2, 0]
assert list(converted_deltas([-1, -2, -2], 2)) == [0, -2, 0]
assert sum(seconds) == 0
```

## Trade-offs and Limitations

The generator keeps a constant number of integers, whose size grows
with the cumulative amount. Exact arithmetic costs more than float
division. Individual deltas are not rounded independently: moving
from 0.5 to 1.5 produces a change of two because the endpoints round
to zero and two. Restarting at zero for each chunk breaks the guarantee
across chunk boundaries.

## Related Snippets

<!-- catalog:related:start -->
- [Round Signed Integer Quantities to a Step with Ties to Even](round-signed-integer-quantities-to-a-step-with-ties-to-even.md)
- [Build Quantized Decimal Views with Deltas at Explicit Scales](build-quantized-decimal-views-with-deltas-at-explicit-scales.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Precision and rounding](README.md#precision-and-rounding)
<!-- catalog:related:end -->
