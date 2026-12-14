---
title: "Preserve the Application Caller Across Logging Wrappers"
snippet_type: recipe
use_cases:
  - observability
  - testing
tags: [logging, stacklevel, unittest]
tested_python:
  - "3.14"
dependencies: []
related:
  - merge-loggeradapter-defaults-with-per-call-logging-fields.md
  - format-log-records-as-json-with-explicit-extra-fields.md
---

# Preserve the Application Caller Across Logging Wrappers

## Idea and Problem

Keep log records pointed at the line that requested an event instead of the helper that formatted it.

Python logging normally records the immediate application frame. Let each synchronous helper add one to the requested stack level before delegating. The inner helper then needs no knowledge of the outer wrappers.

## When to Use

Use this when several logging helpers share a consistent message format and the call site matters for diagnostics. Start with the default level of one at the public entry point. Check the original record fields before any formatting.

## Implementation

```python
import logging
from unittest import TestCase


def report(logger: logging.Logger, message: str, *, stacklevel: int = 1) -> None:
    logger.info("status: %s", message, stacklevel=stacklevel + 1)


def completed(logger: logging.Logger, *, stacklevel: int = 1) -> None:
    report(logger, "complete", stacklevel=stacklevel + 1)
```

## Example

```python
def process(logger: logging.Logger) -> None:
    report(logger, "start")
    completed(logger)


logger = logging.getLogger("sample.events")
with TestCase().assertLogs(logger, level="INFO") as captured:
    process(logger)
start, end = captured.records
assert start.funcName == end.funcName == "process"
assert start.lineno < end.lineno
assert [start.getMessage(), end.getMessage()] == ["status: start", "status: complete"]
```

## Trade-offs and Limitations

Every additional wrapper must forward the adjusted level. A decorator can add another frame, and the original caller is no longer on the stack after a handoff to a worker. For deferred work, pass context explicitly. Run this test in isolation because log capture temporarily changes the logger configuration.

## Related Snippets

<!-- catalog:related:start -->
- [Merge LoggerAdapter Defaults with Per-Call Logging Fields](merge-loggeradapter-defaults-with-per-call-logging-fields.md)
- [Format Log Records as JSON with Explicit Extra Fields](format-log-records-as-json-with-explicit-extra-fields.md)

[Catalog](../../README.md) / [Observability and Operations](README.md) / [Logging](README.md#logging)
<!-- catalog:related:end -->
