---
title: "Restore a Shared Mapping After a Failing Test with patch.dict"
snippet_type: testing-technique
use_cases:
  - testing
tags: [mocking, patch-dict, unittest]
tested_python:
  - "3.14"
dependencies: []
related:
  - clean-up-unittest-fixtures-when-setup-fails-with-entercontext.md
  - patch-a-real-property-with-propertymock-and-restore-it-on-error.md
---

# Restore a Shared Mapping After a Failing Test with patch.dict

## Idea and Problem

Install an exact test configuration in a shared dictionary and restore its original entries even if the operation raises.

Rebinding a variable leaves existing aliases pointing to the original
dictionary. Instead, use `patch.dict(..., clear=True)` to replace the contents
in place. On exit it restores the original key-to-object bindings, including
keys that the operation deleted.

## When to Use

Patch a small dictionary in place when a synchronous consumer already holds a
reference to it. If you control how the consumer receives its configuration,
passing a fresh dictionary per test is simpler.

## Implementation

```python
from unittest.mock import patch


def start(options: dict[str, str]) -> None:
    options["active"] = options.pop("mode")
    if "format" not in options:
        raise ValueError("missing format")
```

## Example

```python
settings = {"mode": "normal", "format": "text"}
consumer_view = settings
try:
    with patch.dict(settings, {"mode": "preview"}, clear=True) as temporary:
        assert temporary is consumer_view
        try:
            start(consumer_view)
        finally:
            during = settings.copy()
except ValueError as error:
    message = str(error)
else:
    raise AssertionError("the old format leaked into the test")

assert (
    message == "missing format"
    and during == {"active": "preview"}
    and consumer_view is settings
    and settings == {"mode": "normal", "format": "text"}
)
```

## Trade-offs and Limitations

Restoration is shallow: changing a shared list inside a value would still
affect that list afterward. Use fresh nested values for mutable fixtures.
The patch is visible to every reader of the dictionary; concurrent writes
can disappear on exit. The snapshot also costs space proportional to the
original number of entries.

## Related Snippets

<!-- catalog:related:start -->
- [Clean Up unittest Fixtures When setUp Fails with enterContext](clean-up-unittest-fixtures-when-setup-fails-with-entercontext.md)
- [Patch a Real Property with PropertyMock and Restore It on Error](patch-a-real-property-with-propertymock-and-restore-it-on-error.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Mocking](README.md#mocking)
<!-- catalog:related:end -->
