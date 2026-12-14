---
title: "Suppress Only Expected Leaves of a Nested Exception Group"
snippet_type: idiom
use_cases:
  - resource-management
tags: [exceptions-and-warnings, exception-groups]
tested_python:
  - "3.14"
dependencies: []
related:
  - report-multiple-invalid-options-in-one-exceptiongroup.md
  - split-a-bounded-exceptiongroup-by-closed-exception-types.md
---

# Suppress Only Expected Leaves of a Nested Exception Group

## Idea and Problem

Ignore missing files during batch cleanup while still propagating nested failures such as denied access.

On Python 3.12 and later, `contextlib.suppress` removes matching leaves
from an exception group and re-raises the remaining group, if any. This
preserves the nesting of surviving failures without manually traversing
the tree.

## When to Use

Ignore a missing file during batch cleanup when absence is the desired result,
but let other errors in the same group propagate. Keep unrelated operations
outside the block. For a single known path, prefer
`Path.unlink(missing_ok=True)`.

## Implementation

```python
from collections.abc import Callable
from contextlib import suppress


def clean_batches(batches: list[Callable[[], None]]) -> None:
    for clean in batches:
        with suppress(FileNotFoundError):
            clean()
```

## Example

```python
completed: list[str] = []
denied = PermissionError("locked")


def already_gone() -> None:
    raise ExceptionGroup("old", [FileNotFoundError("gone")])


def partly_removed() -> None:
    raise ExceptionGroup(
        "recent",
        [FileNotFoundError("a"), ExceptionGroup("nested", [denied, FileNotFoundError("b")])],
    )


try:
    clean_batches([already_gone, lambda: completed.append("next"), partly_removed])
except ExceptionGroup as remaining:
    (nested,) = remaining.exceptions
    preserved = (
        remaining.message == "recent"
        and isinstance(nested, ExceptionGroup)
        and nested.message == "nested"
        and nested.exceptions == (denied,)
    )
else:
    preserved = False

assert completed == ["next"] and preserved
```

## Trade-offs and Limitations

The first unsuppressed error stops the loop. Execution does not resume
inside a failed batch. Every matching error is discarded, including
ordinary ungrouped errors and subclasses. If a missing configuration file
could cause the same exception, narrow the operation or use explicit
handling instead. Use `except*` when matched failures need reporting.

## Related Snippets

<!-- catalog:related:start -->
- [Report Multiple Invalid Options in One ExceptionGroup](report-multiple-invalid-options-in-one-exceptiongroup.md)
- [Split an ExceptionGroup by Exception Type After Checking Its Structure](split-a-bounded-exceptiongroup-by-closed-exception-types.md)

[Catalog](../../README.md) / [Python Language](README.md) / [Exceptions and warnings](README.md#exceptions-and-warnings)
<!-- catalog:related:end -->
