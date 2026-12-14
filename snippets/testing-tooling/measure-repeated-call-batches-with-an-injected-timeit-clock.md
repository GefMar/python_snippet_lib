---
title: "Measure Repeated Call Batches with an Injected timeit Clock"
snippet_type: testing-technique
use_cases:
  - performance-optimization
  - testing
tags: [debugging-and-profiling, timeit]
tested_python:
  - "3.14"
dependencies: []
related:
  - drive-sched-events-deterministically-with-a-manually-advanced-clock.md
  - profile-one-synchronous-workload-and-read-call-counts.md
---

# Measure Repeated Call Batches with an Injected timeit Clock

## Idea and Problem

Verify the number of timed calls and the per-call calculation without depending on machine speed.

Each repeat runs setup once before timing a batch of calls. Divide each
batch duration by its own call count, not by the number of repeats. An
injected clock lets a test assign a known cost to setup and each call.

## When to Use

Test the arithmetic of a synchronous benchmark harness without asserting how
fast a machine should run. Pass a monotonic clock in seconds for real
measurements. Setup can reset the workload between batches but does not run
before every individual call.

## Implementation

```python
from collections.abc import Callable
from time import perf_counter
from timeit import Timer


def batch_means(
    work: Callable[[], object],
    setup: Callable[[], object],
    *,
    repeats: int,
    calls: int,
    clock: Callable[[], float] = perf_counter,
) -> list[float]:
    if calls < 1 or repeats < 1:
        raise ValueError("positive batch and call counts required")
    timer = Timer(work, setup=setup, timer=clock)
    return [duration / calls for duration in timer.repeat(repeat=repeats, number=calls)]
```

## Example

```python
class Probe:
    def __init__(self) -> None:
        self.seconds = 0.0
        self.batches: list[int] = []

    def setup(self) -> None:
        self.seconds += 10.0
        self.batches.append(0)

    def work(self) -> None:
        self.seconds += len(self.batches) * 0.125
        self.batches[-1] += 1


probe = Probe()
means = batch_means(probe.work, probe.setup, repeats=3, calls=4, clock=lambda: probe.seconds)
assert means == [0.125, 0.25, 0.375] and probe.batches == [4, 4, 4]
```

## Trade-offs and Limitations

The synthetic clock checks bookkeeping, not performance. A real timer
also measures loop and callable overhead. Batch means cannot recover
individual latency spikes. By default, timeit temporarily disables cyclic
garbage collection; isolate benchmarks if that affects other work.

## Related Snippets

<!-- catalog:related:start -->
- [Drive sched Events Deterministically with a Manually Advanced Clock](drive-sched-events-deterministically-with-a-manually-advanced-clock.md)
- [Profile One Synchronous Workload and Read Call Counts](profile-one-synchronous-workload-and-read-call-counts.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Debugging and profiling](README.md#debugging-and-profiling)
<!-- catalog:related:end -->
