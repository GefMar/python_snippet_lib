---
title: "Count Representable Steps Between Finite Binary64 Values"
snippet_type: recipe
use_cases:
  - testing
  - validation
tags: [behavioral-checks, floating-point, struct]
tested_python:
  - "3.14"
dependencies: []
related:
  - generate-binary64-boundary-probes-with-math-nextafter.md
  - ../configuration-serialization/encode-a-sortable-eight-byte-key-for-each-finite-binary64-float.md
---

# Count Representable Steps Between Finite Binary64 Values

## Idea and Problem

Measure how many adjacent floating-point steps separate two finite results, counting both signed zeros as one value.

For nonnegative binary64 values, incrementing the encoded integer by one advances to the next representable number. Give a negative value the opposite rank of its magnitude. Subtracting these signed ranks works even across zero and changes in exponent.

## When to Use

Measure numerical drift in representable steps on a binary64 runtime that
supports subnormal values. The metric counts steps, not absolute error divided
by the spacing at one endpoint.

## Implementation

```python
import math
import struct


def float_steps(a: float, b: float) -> int:
    def rank(x: float) -> int:
        if type(x) is not float or not math.isfinite(x):
            raise ValueError("expected a finite float")
        magnitude = int.from_bytes(struct.pack(">d", abs(x)), "big")
        return -magnitude if x < 0 else magnitude

    return abs(rank(a) - rank(b))
```

## Example

```python
below = math.nextafter(1.0, 0.0)
above = math.nextafter(1.0, math.inf)
tiny = math.nextafter(0.0, 1.0)
assert above - 1.0 == 2 * (1.0 - below)
assert float_steps(below, above) == 2
assert float_steps(-0.0, 0.0) == 0
assert float_steps(-tiny, tiny) == 2
assert float_steps(-above, -below) == 2
```

## Trade-offs and Limitations

A small step count is not a universal accuracy guarantee. In particular, many steps near zero may represent an insignificant absolute difference. Use `math.isclose` with application-specific tolerances when the allowable error is expressed in physical units or relative terms. This policy rejects infinities and NaNs.

## Related Snippets

<!-- catalog:related:start -->
- [Generate Binary64 Boundary Probes with math.nextafter](generate-binary64-boundary-probes-with-math-nextafter.md)
- [Encode a Sortable Eight-Byte Key for Each Finite Binary64 Float](../configuration-serialization/encode-a-sortable-eight-byte-key-for-each-finite-binary64-float.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Behavioral checks](README.md#behavioral-checks)
<!-- catalog:related:end -->
