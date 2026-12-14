---
title: "Require Every Sample to Pass During a Monotonic Window"
snippet_type: recipe
use_cases:
  - testing
  - observability
tags: [flow-control, health-checks]
tested_python:
  - "3.14"
dependencies: []
related:
  - wait-for-a-predicate-until-a-monotonic-deadline.md
  - poll-with-deterministic-capped-backoff-under-one-monotonic-deadline.md
---

# Require Every Sample to Pass During a Monotonic Window

## Idea and Problem

Check that a condition holds at every observation, stopping as soon as one sample fails.

A readiness poll stops at the first success. Here the first success
only starts a streak. Report the count of successful samples as they
arrive and return true only once the window has elapsed.

## When to Use

Use this to watch a queue depth or an error counter after a change.
Pass a nonnegative window and a positive interval in seconds.
Always sample immediately, even for a zero window. Start later
samples only before the deadline, never at or after it.

## Implementation

```python
import time
from collections.abc import Callable
from math import isfinite


def passes_throughout(
    check: Callable[[], bool],
    *,
    window: float,
    interval: float,
    progress: Callable[[int], None] | None = None,
    clock: Callable[[], float] = time.monotonic,
    sleep: Callable[[float], None] = time.sleep,
) -> bool:
    if type(window) not in (int, float) or type(interval) not in (int, float):
        raise TypeError("expected numeric seconds")
    if not isfinite(window) or window < 0 or not isfinite(interval) or interval <= 0:
        raise ValueError("use finite seconds, a nonnegative window and a positive interval")

    deadline = clock() + window
    passed = 0
    while True:
        if not check():
            return False
        passed += 1
        if progress is not None:
            progress(passed)

        remaining = deadline - clock()
        if remaining <= 0:
            return True
        sleep(min(interval, remaining))
        if clock() >= deadline:
            return True
```

## Example

```python
class Timeline:
    def __init__(self) -> None:
        self.now = 0.0
        self.delays: list[float] = []

    def clock(self) -> float:
        return self.now

    def sleep(self, delay: float) -> None:
        self.delays.append(delay)
        self.now += delay


timer = Timeline()
counts: list[int] = []
assert passes_throughout(
    lambda: True,
    window=5,
    interval=2,
    progress=counts.append,
    clock=timer.clock,
    sleep=timer.sleep,
)
assert counts == [1, 2, 3] and timer.delays == [2, 2, 1]

timer = Timeline()
counts.clear()
depths = iter([3, 12, 4])
assert not passes_throughout(
    lambda: next(depths) < 10,
    window=5,
    interval=2,
    progress=counts.append,
    clock=timer.clock,
    sleep=timer.sleep,
)
assert counts == [1] and timer.delays == [2] and next(depths) == 4
assert not passes_throughout(lambda: False, window=0, interval=1)

timer = Timeline()
timer.now = 1.0
samples = iter([True, True, False])
assert passes_throughout(
    lambda: next(samples),
    window=0.2,
    interval=0.1,
    clock=timer.clock,
    sleep=timer.sleep,
)
assert timer.now == 1.2 and next(samples) is False
```

## Trade-offs and Limitations

This tests discrete samples, not continuous stability. Short failures
between polls can go unnoticed. The interval is a delay after each
successful check and callback, capped by the remaining budget.
An oversleep skips missed polls. Slow checks still count even if
they finish late. Neither checks nor callbacks can be interrupted,
and their exceptions propagate. A substitute sleeper must advance
the same monotonic clock that the loop reads.

## Related Snippets

<!-- catalog:related:start -->
- [Wait for a Predicate Until a Monotonic Deadline](wait-for-a-predicate-until-a-monotonic-deadline.md)
- [Poll with Deterministic Capped Backoff Under One Monotonic Deadline](poll-with-deterministic-capped-backoff-under-one-monotonic-deadline.md)

[Catalog](../../README.md) / [Reliability and Resilience](README.md) / [Flow control](README.md#flow-control)
<!-- catalog:related:end -->
