---
title: "Summarize the Visible Exception Chain Without Message Text"
snippet_type: recipe
use_cases:
  - observability
tags: [exceptions, exception-chaining]
tested_python:
  - "3.14"
dependencies: []
related:
  - capture-a-bounded-pickle-friendly-exception-report.md
  - release-traceback-frame-locals-while-retaining-an-exception.md
---

# Summarize the Visible Exception Chain Without Message Text

## Idea and Problem

Collect exception type names from newest to oldest without formatting messages or following hidden context.

Prefer an explicit cause. Follow the implicit context only when there is
no cause and context is not suppressed. Track object identities and return
a stop reason so cycles and truncated chains are distinguishable from
a complete report.

## When to Use

Use this for compact diagnostics on trusted, stable exception objects.
Choose a small positive entry limit. This follows the links used for
display, but starts at the outermost failure instead of printing a traceback.

## Implementation

```python
from typing import Literal


def visible_chain(
    error: BaseException, limit: int = 8
) -> tuple[list[str], Literal["complete", "cycle", "truncated"]]:
    if type(limit) is not int or limit < 1:
        raise ValueError("limit must be a positive integer")

    names: list[str] = []
    seen: set[int] = set()
    current: BaseException | None = error
    while current is not None:
        if id(current) in seen:
            return names, "cycle"
        if len(names) == limit:
            return names, "truncated"
        seen.add(id(current))
        names.append(type(current).__name__)
        if current.__cause__ is not None:
            current = current.__cause__
        elif current.__suppress_context__:
            break
        else:
            current = current.__context__
    return names, "complete"
```

## Example

```python
outer = RuntimeError("request failed")
outer.__context__ = KeyError("internal detail")
outer.__cause__ = ValueError("not a number")
assert visible_chain(outer) == (["RuntimeError", "ValueError"], "complete")
assert visible_chain(outer, 1) == (["RuntimeError"], "truncated")

try:
    try:
        int("invalid")
    except ValueError:
        raise LookupError("unavailable") from None
except LookupError as caught:
    assert caught.__context__ is not None
    assert visible_chain(caught) == (["LookupError"], "complete")

cycle = OSError()
cycle.__context__ = cycle
assert visible_chain(cycle, 1) == (["OSError"], "cycle")
```

## Trade-offs and Limitations

The bound counts entries, not bytes. A repeated object at the boundary
takes precedence over truncation. Exception groups are single nodes, not
expanded into their members. Class names can collide or reveal internal
details, so use an allowlist for externally visible labels.

## Related Snippets

<!-- catalog:related:start -->
- [Capture a Bounded Pickle-Friendly Exception Report](capture-a-bounded-pickle-friendly-exception-report.md)
- [Release Traceback Frame Locals While Retaining an Exception](release-traceback-frame-locals-while-retaining-an-exception.md)

[Catalog](../../README.md) / [Observability and Operations](README.md) / [Exceptions](README.md#exceptions)
<!-- catalog:related:end -->
