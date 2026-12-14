---
title: "Bind Positional Method Options with partialmethod"
snippet_type: idiom
use_cases:
  - configuration
tags: [function-dispatch, partialmethod, functools]
tested_python:
  - "3.14"
dependencies: []
related:
  - bind-non-leading-positional-arguments-with-functools-placeholder.md
  - dispatch-instance-methods-on-the-first-payload-argument.md
---

# Bind Positional Method Options with partialmethod

## Idea and Problem

Expose named operations that fix one method argument while still binding each call to the correct instance.

The receiver has to come before the preset option. With `partialmethod`,
the underlying function binds to the instance first, then receives the
preset positional argument followed by the caller's arguments.

## When to Use

Expose several names for one method when each variant fixes a different
leading argument. Prefer a separate method if an operation needs its own
validation, documentation or control flow.

## Implementation

```python
from functools import partialmethod


class Checklist:
    def __init__(self) -> None:
        self.done: set[str] = set()

    def set_status(self, complete: bool, /, item: str) -> None:
        if complete:
            self.done.add(item)
        else:
            self.done.discard(item)

    finish = partialmethod(set_status, True)
    reopen = partialmethod(set_status, False)
```

## Example

```python
first = Checklist()
second = Checklist()
finish_later = first.finish
second.finish(item="review")
finish_later("draft")
first.finish("review")
first.reopen("review")

try:
    second.finish("review", complete=False)
except TypeError:
    rejected = True
else:
    rejected = False

assert rejected and first.done == {"draft"} and second.done == {"review"}
```

## Trade-offs and Limitations

A preset keyword in a partial method can be overridden by a later keyword.
Here the fixed option is positional-only and the method does not accept
arbitrary keywords. These aliases refer to the function supplied at class
definition time; overriding only `set_status` in a subclass does not
retarget them. A saved bound operation also keeps its receiver alive.

## Related Snippets

<!-- catalog:related:start -->
- [Bind Non-Leading Positional Arguments with functools.Placeholder](bind-non-leading-positional-arguments-with-functools-placeholder.md)
- [Dispatch Instance Methods on the First Payload Argument](dispatch-instance-methods-on-the-first-payload-argument.md)

[Catalog](../../README.md) / [Python Language](README.md) / [Function dispatch](README.md#function-dispatch)
<!-- catalog:related:end -->
