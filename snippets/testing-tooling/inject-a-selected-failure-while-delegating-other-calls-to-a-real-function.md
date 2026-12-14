---
title: "Inject a Selected Failure While Delegating Other Calls to a Real Function"
snippet_type: testing-technique
use_cases:
  - testing
tags: [mocking, fault-injection, unittest]
tested_python:
  - "3.14"
dependencies: []
related:
  - inject-one-failure-at-every-ordered-checkpoint.md
  - verify-calls-to-a-standalone-function-with-create-autospec.md
---

# Inject a Selected Failure While Delegating Other Calls to a Real Function

## Idea and Problem

Make one input fail in a test while the other inputs still exercise a real operation.

A mock records the call before running its side effect. Raise on the selected
key and return `DEFAULT` for the others. With the mock's return value left
at its default, those other calls reach the wrapped function.

## When to Use

Fail one item in a synchronous batch to check that the caller reports the
failure and continues with later items. Wrap only a dependency that is safe to
run for every other key, such as a write to an isolated in-memory collection.

## Implementation

```python
from collections.abc import Callable
from unittest.mock import DEFAULT, Mock, call


def collect_failures(keys: list[str], save: Callable[[str], None]) -> list[str]:
    failed = []
    for key in keys:
        try:
            save(key)
        except TimeoutError:
            failed.append(key)
    return failed


def fail_selected(key: str) -> object:
    if key == "slow":
        raise TimeoutError(key)
    return DEFAULT
```

## Example

```python
saved: list[str] = []
write = Mock(spec_set=saved.append, wraps=saved.append, side_effect=fail_selected)
failures = collect_failures(["first", "slow", "last"], write)

assert (
    failures == ["slow"]
    and saved == ["first", "last"]
    and write.call_args_list == [call("first"), call("slow"), call("last")]
)
```

## Trade-offs and Limitations

The fault fires on every occurrence of the chosen key, before any write.
It cannot model a timeout after a successful write. A configured
`return_value`, even `None`, takes precedence over delegation. Use an
explicit fake for a stateful failure schedule, or autospec if verifying
the call signature is the main goal.

## Related Snippets

<!-- catalog:related:start -->
- [Inject One Failure at Every Ordered Checkpoint](inject-one-failure-at-every-ordered-checkpoint.md)
- [Verify Calls to a Standalone Function with Autospec](verify-calls-to-a-standalone-function-with-create-autospec.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Mocking](README.md#mocking)
<!-- catalog:related:end -->
