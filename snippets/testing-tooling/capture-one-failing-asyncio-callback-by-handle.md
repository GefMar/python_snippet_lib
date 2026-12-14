---
title: "Capture One Failing asyncio Callback by Handle"
snippet_type: testing-technique
use_cases:
  - concurrency-control
  - testing
tags: [concurrency-tests, asyncio]
tested_python:
  - "3.14"
dependencies: []
related:
  - capture-uncaught-worker-errors-with-a-scoped-thread-hook.md
  - ../concurrency-lifecycle/isolate-asyncio-completion-callbacks-from-request-context.md
---

# Capture One Failing asyncio Callback by Handle

## Idea and Problem

Check the failure of one scheduled callback without mistaking another callback's exception for the expected one.

A synchronous callback scheduled with `call_soon` has no task result
to await. Temporarily install an exception handler and match the exact
handle returned by the event loop. Forward unrelated reports to the
previous handler or to the default one.

## When to Use

Test a failing callback in isolation on a loop that includes the original
handle and exception in its error context, such as CPython 3.14's standard
loop. The callback should finish promptly and raise an ordinary exception.

## Implementation

```python
import asyncio
from collections.abc import Callable


async def callback_failure(callback: Callable[[], None], timeout: float = 3.0) -> str:
    loop = asyncio.get_running_loop()
    previous = loop.get_exception_handler()
    captured = loop.create_future()
    handle = loop.call_soon(callback)

    def report(owner: asyncio.AbstractEventLoop, context: dict[str, object]) -> None:
        error = context.get("exception")
        if context.get("handle") is handle and isinstance(error, Exception) and not captured.done():
            captured.set_result(type(error).__name__)
        elif previous is not None:
            previous(owner, context)
        else:
            owner.default_exception_handler(context)

    loop.set_exception_handler(report)
    try:
        async with asyncio.timeout(timeout):
            return await captured
    finally:
        handle.cancel()
        loop.set_exception_handler(previous)
```

## Example

```python
def unrelated() -> None:
    raise LookupError("another callback")


def target() -> None:
    raise ValueError("invalid row")


async def exercise() -> tuple[str, list[str]]:
    loop = asyncio.get_running_loop()
    original = loop.get_exception_handler()
    delegated: list[str] = []

    def observe(owner: asyncio.AbstractEventLoop, context: dict[str, object]) -> None:
        delegated.append(type(context.get("exception")).__name__)

    loop.set_exception_handler(observe)
    try:
        loop.call_soon(unrelated)
        result = await callback_failure(target)
        assert loop.get_exception_handler() is observe
        return result, delegated
    finally:
        loop.set_exception_handler(original)


assert asyncio.run(exercise()) == ("ValueError", ["LookupError"])
```

## Trade-offs and Limitations

The handler is shared by the whole loop. Do not overlap probes or replace
the handler concurrently. Other loops may omit the handle, causing a
timeout just like a callback that succeeds. The timeout cannot interrupt
a callback that blocks the loop. If the waiting task is cancelled before
the callback fails, the previous handler can still receive that failure.
Await actual tasks directly instead.

## Related Snippets

<!-- catalog:related:start -->
- [Capture Uncaught Worker Errors with a Scoped Thread Hook](capture-uncaught-worker-errors-with-a-scoped-thread-hook.md)
- [Isolate asyncio Completion Callbacks from Request Context](../concurrency-lifecycle/isolate-asyncio-completion-callbacks-from-request-context.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Concurrency tests](README.md#concurrency-tests)
<!-- catalog:related:end -->
