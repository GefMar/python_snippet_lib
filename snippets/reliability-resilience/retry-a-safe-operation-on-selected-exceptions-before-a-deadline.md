---
title: "Retry a Safe Operation on Selected Exceptions Before a Deadline"
snippet_type: recipe
use_cases:
  - retry-recovery
  - testing
tags: [retry-and-backoff, deadlines]
tested_python:
  - "3.14"
dependencies: []
related:
  - poll-with-deterministic-capped-backoff-under-one-monotonic-deadline.md
  - plan-full-jitter-exponential-retry-delays-under-a-cumulative-wait-budget.md
---

# Retry a Safe Operation on Selected Exceptions Before a Deadline

## Idea and Problem

Retry a repeatable operation only on selected exceptions while limiting both attempts and the time available to start another call.

Count the first call as an attempt. After each eligible failure, wait only
if another attempt remains and its full delay fits strictly before the
deadline. If no retry is possible, re-raise the latest operation error.

## When to Use

Use this for a synchronous read that can fail transiently, or a call whose
effects are safely deduplicated. Pass an absolute deadline in seconds on the
same monotonic clock as the executor. Choose narrow exception classes: their
subclasses also match. A normal return, even `None`, is a success.

## Implementation

```python
import math
import time
from collections.abc import Callable


def retry_read[T](
    operation: Callable[[], T],
    *,
    retry_on: tuple[type[Exception], ...],
    attempts: int,
    deadline: float,
    initial_delay: float,
    max_delay: float,
    clock: Callable[[], float] = time.monotonic,
    sleep: Callable[[float], None] = time.sleep,
) -> T:
    if type(attempts) is not int or attempts < 1:
        raise ValueError("attempts must be a positive integer")
    if (
        not isinstance(retry_on, tuple)
        or not retry_on
        or any(
            not isinstance(cls, type) or not issubclass(cls, Exception) or cls is Exception
            for cls in retry_on
        )
    ):
        raise TypeError("select specific exception types")
    if (
        any(
            type(x) not in (int, float) or not math.isfinite(x)
            for x in (deadline, initial_delay, max_delay)
        )
        or not 0 < initial_delay <= max_delay
    ):
        raise ValueError("use finite seconds and 0 < initial_delay <= max_delay")
    if clock() >= deadline:
        raise TimeoutError("deadline expired before the first attempt")

    delay = initial_delay
    remaining = attempts
    while True:
        try:
            return operation()
        except retry_on:
            remaining -= 1
            if not remaining or clock() + delay >= deadline:
                raise
            sleep(delay)
            if clock() >= deadline:
                raise
            delay = min(max_delay, delay * 2)
```

## Example

```python
class Busy(Exception):
    pass


class Timeline:
    def __init__(self) -> None:
        self.now = 0.0
        self.waits: list[float] = []

    def sleep(self, seconds: float) -> None:
        self.waits.append(seconds)
        self.now += seconds


timeline = Timeline()
outcomes = iter((Busy(), Busy(), Busy(), "available"))


def read() -> str:
    result = next(outcomes)
    if isinstance(result, Busy):
        raise result
    return result


def run(attempts: int, deadline: float) -> str:
    return retry_read(
        read,
        retry_on=(Busy,),
        attempts=attempts,
        deadline=deadline,
        initial_delay=1.0,
        max_delay=2.0,
        clock=lambda: timeline.now,
        sleep=timeline.sleep,
    )


assert run(4, 10.0) == "available"
assert timeline.waits == [1.0, 2.0, 2.0]

last = Busy("still unavailable")
outcomes = iter((Busy(), last))
try:
    run(2, 10.0)
except Busy as error:
    assert error is last
else:
    raise AssertionError("lost the final failure")

outcomes = iter((Busy("at the boundary"), "too late"))
try:
    run(2, timeline.now + 1.0)
except Busy:
    pass
else:
    raise AssertionError("admitted a retry at the deadline")
assert next(outcomes) == "too late"
assert timeline.waits == [1.0, 2.0, 2.0, 1.0]
```

## Trade-offs and Limitations

The deadline controls starts, not completion. An expired initial budget
raises `TimeoutError`; an oversleep stops retries and preserves the last
failure. A slow operation still needs its own timeout. Use a finite monotonic
clock and a sleeper that waits at least the requested interval, with delays
within its supported range. Exceptions from the clock or sleeper propagate.

Deterministic backoff can synchronize many callers. Add jitter for shared
services and avoid stacking this loop on top of existing client retries.

## Related Snippets

<!-- catalog:related:start -->
- [Poll with Deterministic Capped Backoff Under One Monotonic Deadline](poll-with-deterministic-capped-backoff-under-one-monotonic-deadline.md)
- [Plan Full-Jitter Exponential Retry Delays Under a Cumulative Wait Budget](plan-full-jitter-exponential-retry-delays-under-a-cumulative-wait-budget.md)

[Catalog](../../README.md) / [Reliability and Resilience](README.md) / [Retry and backoff](README.md#retry-and-backoff)
<!-- catalog:related:end -->
