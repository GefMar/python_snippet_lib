---
title: "Isolate Cached Exception Text Between Log Formatters"
snippet_type: recipe
use_cases:
  - observability
tags: [logging, formatters]
tested_python:
  - "3.14"
dependencies: []
related:
  - format-log-records-as-json-with-explicit-extra-fields.md
  - redact-one-logrecord-field-for-one-handler-without-mutating-sibling-handlers.md
---

# Isolate Cached Exception Text Between Log Formatters

## Idea and Problem

Let one log handler print only an exception type while another prints a traceback for the same record.

The standard formatter caches the rendered exception on the record. A
later formatter can reuse that text instead of calling its own exception
formatter. Render the short version on a shallow copy and invalidate the
copy's cache when the original exception information is still available.

## When to Use

Use this for ordinary in-process log records shared by handlers with
different output requirements. The short formatter should neither publish
its own cache to the other handler nor inherit that handler's traceback.

## Implementation

```python
import logging
import sys
from copy import copy
from types import TracebackType


class ShortErrorFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        local = copy(record)
        if local.exc_info and local.exc_info[0] is None:
            local.exc_info = None
        if local.exc_info:
            local.exc_text = None
        return super().format(local)

    def formatException(
        self, ei: tuple[type[BaseException], BaseException, TracebackType | None]
    ) -> str:
        return ei[0].__name__
```

## Example

```python
short = ShortErrorFormatter()
full = logging.Formatter()

try:
    raise ValueError("invalid row")
except ValueError:
    event = logging.LogRecord("reader", logging.ERROR, "input", 1, "failed", (), sys.exc_info())

first = short.format(event)
assert event.exc_text is None
detail = full.format(event)
cached = event.exc_text
second = short.format(event)
assert (
    first == second == "failed\nValueError"
    and "ValueError: invalid row" in detail
    and event.exc_text is cached
    and full.format(event) == detail
)
```

## Trade-offs and Limitations

A record with only preformatted text or a tuple of three nulls from
`sys.exc_info()` has no exception to reformat. The formatter preserves
existing text in that case. This is not a redaction
mechanism. The copy still shares nested objects and the original message.
If several custom formatters mutate records, isolate each of them.

## Related Snippets

<!-- catalog:related:start -->
- [Format Log Records as JSON with Explicit Extra Fields](format-log-records-as-json-with-explicit-extra-fields.md)
- [Redact One LogRecord Field for One Handler Without Mutating Sibling Handlers](redact-one-logrecord-field-for-one-handler-without-mutating-sibling-handlers.md)

[Catalog](../../README.md) / [Observability and Operations](README.md) / [Logging](README.md#logging)
<!-- catalog:related:end -->
