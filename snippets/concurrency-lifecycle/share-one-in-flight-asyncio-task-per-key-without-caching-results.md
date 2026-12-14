---
title: "Share One In-Flight asyncio Task per Key Without Caching Results"
snippet_type: pattern
use_cases:
  - concurrency-control
  - lifecycle-management
tags: [async-tasks, singleflight, asyncio]
tested_python:
  - "3.14"
dependencies: []
related:
  - coalesce-concurrent-thread-calls-by-exact-key-with-one-shared-result-cell.md
  - refresh-an-async-value-within-a-bounded-stale-window.md
---

# Share One In-Flight asyncio Task per Key Without Caching Results

## Idea and Problem

Let overlapping callers share one asynchronous read while each caller remains free to stop waiting.

Store a running task per key. Use `asyncio.wait` to wait for completion
without directly awaiting the shared task, then read its result.
Cancelling a waiter cancels its wait, not the shared read. A completed
task is never reused, even before its completion callback runs.

## When to Use

Use this singleflight pattern for equivalent reads on one event loop.
Include every input that affects the result in the key. Share only
results that callers can safely use together. A later request always
starts a new read once the previous one has finished.

## Implementation

```python
import asyncio
from collections.abc import Callable, Coroutine
from functools import partial
from typing import Any


class SingleFlight[T]:
    def __init__(self, read: Callable[[str], Coroutine[Any, Any, T]]) -> None:
        self._read = read
        self._running: dict[str, asyncio.Task[T]] = {}

    async def get(self, key: str) -> T:
        task = self._running.get(key)
        if task is None or task.done():
            task = asyncio.create_task(self._read(key), eager_start=False)
            self._running[key] = task
            task.add_done_callback(partial(self._finished, key))
        await asyncio.wait((task,))
        return task.result()

    def _finished(self, key: str, task: asyncio.Task[T]) -> None:
        if self._running.get(key) is task:
            del self._running[key]
        if not task.cancelled():
            task.exception()  # Observe failures even if every waiter left.
```

## Example

```python
async def demonstrate() -> tuple[str, str, list[str]]:
    started = asyncio.Event()
    joining = asyncio.Event()
    release = asyncio.Event()
    calls: list[str] = []

    async def read(key: str) -> str:
        calls.append(key)
        started.set()
        await release.wait()
        return f"{key}:{len(calls)}"

    reads = SingleFlight(read)

    async def follower() -> str:
        joining.set()
        return await reads.get("index")

    async with asyncio.timeout(3):
        first = asyncio.create_task(reads.get("index"))
        await started.wait()
        second = asyncio.create_task(follower())
        await joining.wait()
        first.cancel()
        try:
            await first
        except asyncio.CancelledError:
            assert first.cancelled()
        else:
            raise AssertionError("the first waiter should have been cancelled")

        release.set()
        shared = await second
        fresh = await reads.get("index")
    return shared, fresh, calls


assert asyncio.run(demonstrate()) == ("index:1", "index:2", ["index", "index"])
```

## Trade-offs and Limitations

The lookup and registration contain no suspension point. Deferred
task start keeps the reader from running during registration. The
identity check prevents a late callback from removing a newer task.
An exception from the reader reaches all remaining waiters. Cancelling
the reader itself also cancels their waits.

Keep the owner alive until reads finish. Even with no waiters, a read
continues and its exception is retrieved but not logged here. Give the
reader a deadline and add reporting if abandoned failures matter.
Distinct keys can run without limit. The task inherits the first
caller's context; avoid caller-specific state outside the key. Do not
have the reader await its own key.

## Related Snippets

<!-- catalog:related:start -->
- [Coalesce Concurrent Thread Calls by Exact Key with One Shared Result Cell](coalesce-concurrent-thread-calls-by-exact-key-with-one-shared-result-cell.md)
- [Refresh an Async Value Within a Bounded Stale Window](refresh-an-async-value-within-a-bounded-stale-window.md)

[Catalog](../../README.md) / [Concurrency and Lifecycle](README.md) / [Async tasks](README.md#async-tasks)
<!-- catalog:related:end -->
