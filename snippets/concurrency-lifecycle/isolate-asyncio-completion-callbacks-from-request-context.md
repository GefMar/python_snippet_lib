---
title: "Isolate asyncio Completion Callbacks from Request Context"
snippet_type: recipe
use_cases:
  - concurrency-control
  - observability
tags: [context-and-ordering, contextvars, asyncio]
tested_python:
  - "3.14"
dependencies: []
related:
  - complete-one-asyncio-future-from-a-worker-thread-callback.md
  - submit-a-callable-with-a-snapshot-of-the-current-context.md
---

# Isolate asyncio Completion Callbacks from Request Context

## Idea and Problem

Stop a background completion callback from inheriting the request label active when it was registered.

An asyncio future normally schedules each done callback in the context
captured at registration, even when the future has already completed.
Pass a fresh empty `Context()` for a process-wide observer that should
see only the defaults of context variables.

## When to Use

Use this when registering synchronous callbacks on an asyncio future in its
own event loop. Leave the default behavior in place for request-specific
observers that need the original context.

## Implementation

```python
import asyncio
from contextvars import Context, ContextVar

request = ContextVar("request", default="unassigned")


async def observe_completion(*, already_done: bool) -> tuple[str, str]:
    loop = asyncio.get_running_loop()
    work = loop.create_future()
    local = loop.create_future()
    shared = loop.create_future()
    if already_done:
        work.set_result(None)

    with request.set("request-42"):
        work.add_done_callback(lambda _: local.set_result(request.get()))
        work.add_done_callback(lambda _: shared.set_result(request.get()), context=Context())

    if not already_done:
        work.set_result(None)
    return await asyncio.shield(local), await asyncio.shield(shared)
```

## Example

```python
async def check() -> None:
    with request.set("outer"):
        async with asyncio.timeout(5):
            for state in (False, True):
                labels = await observe_completion(already_done=state)
                assert labels == ("request-42", "unassigned")
        assert request.get() == "outer"


asyncio.run(check())
assert request.get() == "unassigned"
```

## Trade-offs and Limitations

A fresh context drops all inherited bindings, not just the request label.
It cannot remove data captured in a closure or passed in the result.
Callbacks are scheduled, not called inline: awaiting the work alone does
not prove the observers have run. The two extra futures here signal that
both observations are available. Shielding them lets the callbacks finish
even if the waiting task is cancelled, without hiding cancellation from
the caller. Using tokens from `ContextVar.set()`
as context managers requires Python 3.14.

## Related Snippets

<!-- catalog:related:start -->
- [Complete One asyncio Future from a Worker-Thread Callback](complete-one-asyncio-future-from-a-worker-thread-callback.md)
- [Submit a Callable with a Snapshot of the Current Context](submit-a-callable-with-a-snapshot-of-the-current-context.md)

[Catalog](../../README.md) / [Concurrency and Lifecycle](README.md) / [Context and ordering](README.md#context-and-ordering)
<!-- catalog:related:end -->
