---
title: "Dispatch Instance Methods on the First Payload Argument"
snippet_type: idiom
use_cases:
  - data-transformation
tags: [function-dispatch, singledispatchmethod, functools]
tested_python:
  - "3.14"
dependencies: []
related:
  - dispatch-on-first-argument-type-with-functools-singledispatch.md
  - dispatch-on-an-exact-tuple-of-argument-types.md
---

# Dispatch Instance Methods on the First Payload Argument

## Idea and Problem

Choose a handler by the type of the first payload argument while keeping formatting settings on the receiver.

Applying ordinary function dispatch to an instance method would select
on the receiver. Use `singledispatchmethod` to skip the bound instance
and register separate rules for integers and booleans.

## When to Use

Dispatch conversions by payload type while keeping settings on the converter
instance. Pass the payload positionally. If the decision depends on a value or
several parameters, use an explicit branch or a dispatch table.

## Implementation

```python
from functools import singledispatchmethod


class FieldWriter:
    def __init__(self, prefix: str) -> None:
        self.prefix = prefix

    @singledispatchmethod
    def render(self, value: object, /) -> str:
        raise TypeError(f"unsupported field: {type(value).__name__}")

    @render.register(int)
    def render_number(self, value: int, /) -> str:
        return f"{self.prefix}{value:d}"

    @render.register(bool)
    def render_flag(self, value: bool, /) -> str:
        return self.prefix + ("yes" if value else "no")
```

## Example

```python
left = FieldWriter("left=")
right = FieldWriter("right=")
try:
    left.render(1.0)
except TypeError as error:
    rejected = str(error)
else:
    raise AssertionError("float accepted")

assert (
    left.render(1) == "left=1"
    and left.render(True) == "left=yes"
    and right.render(False) == "right=no"
    and rejected == "unsupported field: float"
)
```

## Trade-offs and Limitations

The registry belongs to the method, not to an individual receiver. Dispatch
can select a registered base class for a subclass; without the explicit
boolean rule, booleans would reach the integer handler. This is not exact
type validation. For two fixed cases, an ordinary conditional may be clearer.

## Related Snippets

<!-- catalog:related:start -->
- [Dispatch on First-Argument Type with functools.singledispatch](dispatch-on-first-argument-type-with-functools-singledispatch.md)
- [Dispatch on an Exact Tuple of Argument Types](dispatch-on-an-exact-tuple-of-argument-types.md)

[Catalog](../../README.md) / [Python Language](README.md) / [Function dispatch](README.md#function-dispatch)
<!-- catalog:related:end -->
