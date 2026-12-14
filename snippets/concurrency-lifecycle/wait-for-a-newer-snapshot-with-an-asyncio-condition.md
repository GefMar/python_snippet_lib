---
title: "Wait for a Newer Snapshot with an asyncio Condition"
snippet_type: recipe
use_cases:
  - concurrency-control
tags: [async-tasks, conditions, asyncio]
tested_python:
  - "3.14"
dependencies: []
related:
  - drain-bounded-asyncio-queue-work-with-graceful-shutdown.md
  - refresh-an-async-value-within-a-bounded-stale-window.md
---

# Wait for a Newer Snapshot with an asyncio Condition

## Idea and Problem

Let several consumers wait for a newer snapshot without losing an update that arrived before they started waiting.

Store an increasing revision and its immutable value under the same
condition lock. The predicate checks the revision before sleeping and
after each wake-up, so a notification is a prompt to check the state,
not the only evidence of a change.

## When to Use

Use this for current status on one event loop when every subscriber may
read the same value and slow subscribers can skip intermediate states.
Start a subscriber at revision zero and pass its last observed revision
on each subsequent call.

## Implementation

```python
import asyncio


class LatestStatus:
    def __init__(self) -> None:
        self._changed = asyncio.Condition()
        self._revision = 0
        self._value = ""

    async def publish(self, value: str) -> None:
        async with self._changed:
            self._revision += 1
            self._value = value
            self._changed.notify_all()

    async def after(self, seen: int) -> tuple[int, str]:
        async with self._changed:
            await self._changed.wait_for(lambda: self._revision > seen)
            return self._revision, self._value
```

## Example

```python
async def exercise() -> tuple[int, str]:
    status = LatestStatus()
    started = asyncio.Event()

    async def subscribe(seen: int) -> tuple[int, str]:
        started.set()
        return await status.after(seen)

    async with asyncio.timeout(3):
        async with asyncio.TaskGroup() as group:
            early = group.create_task(subscribe(0))
            await started.wait()
            await status.publish("ready")
            late = await status.after(0)
        assert early.result() == late == (1, "ready")

        started.clear()
        async with asyncio.TaskGroup() as group:
            waiting = group.create_task(subscribe(1))
            await started.wait()
            waiting.cancel()
        assert waiting.cancelled()
        await status.publish("ready")
        return await status.after(1)


assert asyncio.run(exercise()) == (2, "ready")
```

## Trade-offs and Limitations

Even an identical value advances the revision. A waiter can block
indefinitely if publishers stop, so apply a timeout or cancel it during
shutdown. Waking every subscriber can cause contention. For one consumer
per item, use a queue; for replay, keep a history instead.

## Related Snippets

<!-- catalog:related:start -->
- [Drain an asyncio Queue with Graceful Shutdown](drain-bounded-asyncio-queue-work-with-graceful-shutdown.md)
- [Refresh an Async Value Within a Bounded Stale Window](refresh-an-async-value-within-a-bounded-stale-window.md)

[Catalog](../../README.md) / [Concurrency and Lifecycle](README.md) / [Async tasks](README.md#async-tasks)
<!-- catalog:related:end -->
