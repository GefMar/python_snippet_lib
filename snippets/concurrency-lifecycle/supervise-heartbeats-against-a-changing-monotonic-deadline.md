---
title: "Supervise Heartbeats Against a Changing Monotonic Deadline"
snippet_type: pattern
use_cases:
  - concurrency-control
  - lifecycle-management
  - observability
tags: [queues-and-scheduling, heartbeats, asyncio]
tested_python:
  - "3.14"
dependencies: []
related:
  - run-an-async-worker-on-clock-aligned-ticks-without-catch-up.md
  - ../reliability-resilience/classify-an-owner-scoped-heartbeat-lease-snapshot.md
---

# Supervise Heartbeats Against a Changing Monotonic Deadline

## Idea and Problem

Publish activity while an asynchronous operation runs, and stop accepting heartbeats once its current deadline expires.

Read the deadline again at each observation instead of capturing it
at startup. A background observer and the operation share an
`asyncio.TaskGroup` scope. An observer failure interrupts the operation;
normal completion cancels the observer and waits for its cleanup.

## When to Use

Use this when a coordinator can extend or shorten a running job's
budget. Supply a quick synchronous deadline lookup, a synchronous
timestamp recorder and a cooperative asynchronous operation. Express
the absolute deadline in seconds on the same monotonic clock.

## Implementation

```python
import asyncio
import time
from collections.abc import Awaitable, Callable
from math import isfinite


async def supervise[T](
    work: Callable[[], Awaitable[T]],
    *,
    deadline: Callable[[], float],
    record: Callable[[float], None],
    interval: float,
    clock: Callable[[], float] = time.monotonic,
    sleep: Callable[[float], Awaitable[None]] = asyncio.sleep,
) -> T:
    if type(interval) not in (int, float) or not isfinite(interval) or interval <= 0:
        raise ValueError("use a finite positive interval")

    def check() -> tuple[float, float]:
        limit = deadline()
        if type(limit) not in (int, float) or not isfinite(limit):
            raise ValueError("use a finite deadline")
        now = clock()
        if now >= limit:
            raise TimeoutError("heartbeat deadline reached")
        return now, limit - now

    async def observe() -> None:
        while True:
            _, remaining = check()
            await sleep(min(interval, remaining))
            now, _ = check()
            record(now)

    async with asyncio.TaskGroup() as group:
        initial, _ = check()
        record(initial)
        observer = group.create_task(observe())
        try:
            result = await work()
            check()
            return result
        finally:
            observer.cancel()
```

## Example

```python
async def demonstrate() -> tuple[list[float], list[float], bool]:
    now = 0.0
    limit = 3.0
    ticks: list[float] = []
    delays: list[float] = []
    stopped = asyncio.Event()

    def publish(stamp: float) -> None:
        nonlocal limit
        ticks.append(stamp)
        if stamp == 2:
            limit = 5.0

    async def advance(seconds: float) -> None:
        nonlocal now
        delays.append(seconds)
        now += seconds
        await asyncio.sleep(0)

    async def work() -> None:
        try:
            await asyncio.Event().wait()
        finally:
            stopped.set()

    async with asyncio.timeout(3):
        try:
            await supervise(
                work,
                deadline=lambda: limit,
                record=publish,
                interval=2,
                clock=lambda: now,
                sleep=advance,
            )
        except* TimeoutError as errors:
            assert len(errors.exceptions) == 1
        else:
            raise AssertionError("the extended deadline should still expire")

    sleeping = asyncio.Event()
    cleaned = asyncio.Event()

    async def pause(seconds: float) -> None:
        try:
            sleeping.set()
            await asyncio.Event().wait()
        finally:
            await asyncio.sleep(0)
            cleaned.set()

    async with asyncio.timeout(3):
        result = await supervise(
            sleeping.wait,
            deadline=lambda: 10,
            record=lambda stamp: None,
            interval=1,
            clock=lambda: 0,
            sleep=pause,
        )
    assert result and cleaned.is_set()
    return ticks, delays, stopped.is_set()


assert asyncio.run(demonstrate()) == ([0, 2, 4], [2, 2, 1], True)
```

## Trade-offs and Limitations

The initial check and heartbeat precede the operation. Later checks
run before and after each sleep and before accepting a successful
result. Ordinary failures inside the group propagate in an exception
group, including recorder errors. The operation and sleeper must
cooperate with cancellation.

This is sampled supervision, not a hard timeout. A shortened deadline
does not wake a pending sleep. A later extension can hide an expiry
between observations. Blocking the event loop delays the observer.
A heartbeat means the observer ran, not that the job made progress.

## Related Snippets

<!-- catalog:related:start -->
- [Run an Async Worker on Clock-Aligned Ticks Without Catch-Up](run-an-async-worker-on-clock-aligned-ticks-without-catch-up.md)
- [Classify an Owner-Scoped Heartbeat Lease Snapshot](../reliability-resilience/classify-an-owner-scoped-heartbeat-lease-snapshot.md)

[Catalog](../../README.md) / [Concurrency and Lifecycle](README.md) / [Queues and scheduling](README.md#queues-and-scheduling)
<!-- catalog:related:end -->
