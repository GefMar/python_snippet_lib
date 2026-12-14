---
title: "Release Traceback Frame Locals While Retaining an Exception"
snippet_type: recipe
use_cases:
  - observability
  - resource-management
tags: [exceptions, traceback, weakref]
tested_python:
  - "3.14"
dependencies: []
related:
  - capture-a-bounded-pickle-friendly-exception-report.md
  - ../testing-tooling/locate-the-innermost-failing-expression-as-utf-8-byte-columns.md
---

# Release Traceback Frame Locals While Retaining an Exception

## Idea and Problem

Release temporary objects held by finished stack frames when a failure queue must keep the original exception.

Keeping an exception can keep a failed call's local variables alive through
its traceback. After collecting any diagnostics that need those variables,
clear the frames rather than discarding the traceback. The code names and
line numbers remain available.

## When to Use

Use this when you own a trusted exception from a completed synchronous
operation, no other consumer needs the locals and retaining the exception
itself is necessary. For ordinary logging, prefer a detached report.

## Implementation

```python
import gc
import traceback
import weakref


def retain_failure(error: Exception, failures: list[Exception]) -> None:
    if error.__traceback__ is not None:
        traceback.clear_frames(error.__traceback__)
    failures.append(error)
```

## Example

```python
class Payload:
    pass


def fail(probes: list[weakref.ReferenceType[Payload]]) -> None:
    payload = Payload()
    probes.append(weakref.ref(payload))
    raise ValueError("invalid input")


def capture() -> tuple[ValueError, weakref.ReferenceType[Payload]]:
    probes = []
    try:
        fail(probes)
    except ValueError as error:
        return error, probes[0]
    raise AssertionError("expected a failure")


def locations(error: Exception) -> list[tuple[str, int]]:
    return [(frame.f_code.co_name, line) for frame, line in traceback.walk_tb(error.__traceback__)]


caught, probe = capture()
before = locations(caught)
assert probe() is not None
pending: list[Exception] = []
retain_failure(caught, pending)
gc.collect()
assert (
    pending[0] is caught
    and probe() is None
    and [name for name, _ in before] == ["capture", "fail"]
    and locations(pending[0]) == before
)
```

## Trade-offs and Limitations

Clearing mutates the frames for all observers. It does not clear active
frames, follow exception chains or remove references held in exception
arguments, attributes or other objects. Releasing objects may run finalizers.
The weak reference and collection step illustrate lifetime in an isolated
CPython run, not a general memory or timing guarantee.

## Related Snippets

<!-- catalog:related:start -->
- [Capture a Bounded Pickle-Friendly Exception Report](capture-a-bounded-pickle-friendly-exception-report.md)
- [Locate the Innermost Failing Expression as UTF-8 Byte Columns](../testing-tooling/locate-the-innermost-failing-expression-as-utf-8-byte-columns.md)

[Catalog](../../README.md) / [Observability and Operations](README.md) / [Exceptions](README.md#exceptions)
<!-- catalog:related:end -->
