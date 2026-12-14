---
title: "Request an Event Loop Result from a Worker Thread"
snippet_type: recipe
use_cases:
  - concurrency-control
tags: [async-tasks, event-loop, asyncio]
tested_python:
  - "3.14"
dependencies: []
related:
  - complete-one-asyncio-future-from-a-worker-thread-callback.md
  - drain-bounded-asyncio-queue-work-with-graceful-shutdown.md
---

# Request an Event Loop Result from a Worker Thread

## Idea and Problem

Let a synchronous worker wait for an asyncio queue item without blocking the loop that owns the queue.

Submit the queue read as a coroutine to the running loop. The returned
concurrent future lets the worker wait with a time limit and receive either
the value or the coroutine's exception. Only the loop executes the read.

## When to Use

Use this for a synchronous callback running in another thread while the
queue's loop stays alive. Supply a finite positive timeout in seconds.
For callers running on the loop itself, await the queue directly.

## Implementation

```python
import asyncio


def take_from_worker(
    loop: asyncio.AbstractEventLoop, queue: asyncio.Queue[str], timeout: float
) -> str:
    read = queue.get()
    try:
        pending = asyncio.run_coroutine_threadsafe(read, loop)
    except RuntimeError:
        read.close()
        raise

    try:
        return pending.result(timeout=timeout)
    except TimeoutError:
        pending.cancel()
        raise
```

## Example

```python
async def exercise() -> tuple[str, bool]:
    loop = asyncio.get_running_loop()
    queue: asyncio.Queue[str] = asyncio.Queue()
    queue.put_nowait("next")
    queue.shutdown()
    item = await asyncio.to_thread(take_from_worker, loop, queue, 3)
    try:
        await asyncio.to_thread(take_from_worker, loop, queue, 3)
    except asyncio.QueueShutDown:
        return item, True
    return item, False


assert asyncio.run(exercise()) == ("next", True)
```

## Trade-offs and Limitations

The timeout limits the worker's wait, not cleanup time. Cancellation is a
request and can race with a successful dequeue; do not infer that the item
remains available after a timeout. This is not a reliable delivery protocol.
Cancelling the await of `to_thread` does not stop a running worker. Keep the
loop running until workers finish and avoid work that needs the same
saturated thread pool to make progress.

## Related Snippets

<!-- catalog:related:start -->
- [Complete One asyncio Future from a Worker-Thread Callback](complete-one-asyncio-future-from-a-worker-thread-callback.md)
- [Drain an asyncio Queue with Graceful Shutdown](drain-bounded-asyncio-queue-work-with-graceful-shutdown.md)

[Catalog](../../README.md) / [Concurrency and Lifecycle](README.md) / [Async tasks](README.md#async-tasks)
<!-- catalog:related:end -->
