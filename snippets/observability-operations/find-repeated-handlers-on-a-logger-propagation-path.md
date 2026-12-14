---
title: "Find Repeated Handlers on a Logger Propagation Path"
snippet_type: recipe
use_cases:
  - observability
tags: [logging, propagation]
tested_python:
  - "3.14"
dependencies: []
related:
  - capture-a-scoped-tail-of-log-messages-for-a-failing-test.md
  - redact-one-logrecord-field-for-one-handler-without-mutating-sibling-handlers.md
---

# Find Repeated Handlers on a Logger Propagation Path

## Idea and Problem

Locate the same handler attached at multiple points on the path taken by one log record.

Follow the actual logger parents instead of splitting dotted names.
Include handlers on the first logger with propagation disabled and stop
there. Group attachments by object identity so independent handlers with
similar settings stay separate.

## When to Use

Use this for duplicate output after logging configuration has settled.
The report lists attachment sites from the originating logger upward,
one tuple per repeated handler. It does not emit a probe record or change
the configuration.

## Implementation

```python
import logging
from contextlib import closing
from io import StringIO


def repeated_handlers(origin: logging.Logger) -> list[tuple[str, ...]]:
    sites: dict[int, list[str]] = {}
    current: logging.Logger | None = origin
    while current is not None:
        for handler in current.handlers:
            sites.setdefault(id(handler), []).append(current.name)
        if not current.propagate:
            break
        current = current.parent
    return [tuple(names) for names in sites.values() if len(names) > 1]
```

## Example

```python
parent = logging.getLogger("fixture")
child = logging.getLogger("fixture.worker")
saved = parent.propagate, child.propagate, child.level

with StringIO() as output, closing(logging.StreamHandler(output)) as handler:
    try:
        parent.propagate = False
        child.propagate = True
        child.setLevel(logging.INFO)
        parent.addHandler(handler)
        child.addHandler(handler)
        duplicate = repeated_handlers(child)
        child.info("twice")

        child.propagate = False
        isolated = repeated_handlers(child)
        child.info("once")
        messages = output.getvalue().splitlines()
    finally:
        child.removeHandler(handler)
        parent.removeHandler(handler)
        parent.propagate, child.propagate, level = saved
        child.setLevel(level)

assert (
    duplicate == [("fixture.worker", "fixture")]
    and isolated == []
    and messages == ["twice", "twice", "once"]
)
```

## Trade-offs and Limitations

Run the example with fresh logger names and normal logging enabled.
The originating logger's level and filters, then handler levels and
filters, affect actual output; ancestor logger levels and filters do not
gate propagated records. Separate handlers writing to one stream can
also duplicate messages. Prefer attaching a handler once; disabling
propagation skips all handlers farther up the path.

## Related Snippets

<!-- catalog:related:start -->
- [Capture a Scoped Tail of Log Messages for a Failing Test](capture-a-scoped-tail-of-log-messages-for-a-failing-test.md)
- [Redact One LogRecord Field for One Handler Without Mutating Sibling Handlers](redact-one-logrecord-field-for-one-handler-without-mutating-sibling-handlers.md)

[Catalog](../../README.md) / [Observability and Operations](README.md) / [Logging](README.md#logging)
<!-- catalog:related:end -->
