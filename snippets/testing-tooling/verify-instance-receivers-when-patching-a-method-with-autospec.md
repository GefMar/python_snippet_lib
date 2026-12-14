---
title: "Verify Instance Receivers When Patching a Method with Autospec"
snippet_type: testing-technique
use_cases:
  - testing
tags: [mocking, autospec, unittest]
tested_python:
  - "3.14"
dependencies: []
related:
  - verify-calls-to-a-standalone-function-with-create-autospec.md
  - patch-a-real-property-with-propertymock-and-restore-it-on-error.md
---

# Verify Instance Receivers When Patching a Method with Autospec

## Idea and Problem

Verify which instance received each method call while replacing the method for an entire class.

Replacing an ordinary instance method with a plain mock can lose automatic
receiver binding. Patch the attribute on the class with `autospec=True`
so calls through an instance pass the receiver and check the original
argument shape.

## When to Use

Check which instance received a call without running a method that has side
effects. Keep the patch isolated from concurrent users of the same class.

## Implementation

```python
from unittest.mock import patch


class Tray:
    def __init__(self) -> None:
        self.items: list[str] = []

    def store(self, item: str) -> None:
        self.items.append(item)


def route(items: list[str], normal: Tray, review: Tray) -> None:
    for item in items:
        target = review if item.startswith("?") else normal
        target.store(item)
```

## Example

```python
left = Tray()
right = Tray()
original = Tray.store
with patch.object(Tray, "store", autospec=True, return_value=None) as store:
    route(["ready", "?check"], left, right)
    try:
        left.store()
    except TypeError:
        rejected = True
    else:
        rejected = False
    first, second = store.call_args_list
    assert first.args[0] is left and first.args[1] == "ready"
    assert second.args[0] is right and second.args[1] == "?check"
    assert not left.items and not right.items

left.store("after")
assert rejected and Tray.store is original and left.items == ["after"] and not right.items
```

## Trade-offs and Limitations

Autospec checks argument binding, not types or the real method's effects.
A bound method saved before the patch still refers to its original
function. Patch only trusted, inspectable methods. For behavior tests
with cheap real objects, checking their final state can be simpler.

## Related Snippets

<!-- catalog:related:start -->
- [Verify Calls to a Standalone Function with Autospec](verify-calls-to-a-standalone-function-with-create-autospec.md)
- [Patch a Real Property with PropertyMock and Restore It on Error](patch-a-real-property-with-propertymock-and-restore-it-on-error.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Mocking](README.md#mocking)
<!-- catalog:related:end -->
