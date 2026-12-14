---
title: "Send NDJSON in Waves with Per-Batch Outcomes"
snippet_type: recipe
use_cases:
  - concurrency-control
  - serialization
  - resource-management
tags: [async-tasks, ndjson, asyncio]
tested_python:
  - "3.14"
dependencies: []
related:
  - keep-expected-item-failures-local-in-an-asyncio-taskgroup.md
  - gather-async-results-with-bounded-concurrency.md
  - ../data-processing/decode-bounded-json-lines-across-arbitrary-text-chunks.md
---

# Send NDJSON in Waves with Per-Batch Outcomes

## Idea and Problem

Send a one-pass sequence of records as newline-delimited JSON without encoding the entire input or creating a task for every batch at once.

Group records into batches, then group batches into waves. Each task
encodes one batch and sends it at most once. Wait for the wave to
finish before reading the next one. Return one outcome per batch in
input order, regardless of completion order.

## When to Use

Use this for finite exports of independent JSON objects with string
keys. The transport returns normally for an acknowledgement and raises
`TemporaryRefusal` only for an explicit temporary rejection. An
`OSError`, including a timeout, leaves delivery uncertain. Neither
outcome triggers an automatic retry.

## Implementation

```python
import asyncio
import json
from collections.abc import Awaitable, Callable, Iterable
from enum import Enum, auto
from itertools import batched


class Outcome(Enum):
    ACKNOWLEDGED = auto()
    REFUSED = auto()
    UNKNOWN = auto()
    INVALID = auto()


class TemporaryRefusal(Exception):
    pass


async def send_ndjson(
    records: Iterable[dict[str, object]],
    send: Callable[[bytes], Awaitable[None]],
    *,
    batch_size: int,
    parallelism: int,
) -> list[Outcome]:
    if any(type(n) is not int or n < 1 for n in (batch_size, parallelism)):
        raise ValueError("use positive integer batch and wave sizes")
    encoder = json.JSONEncoder(ensure_ascii=False, allow_nan=False, separators=(",", ":"))

    async def deliver(batch: tuple[dict[str, object], ...]) -> Outcome:
        if any(type(row) is not dict for row in batch):
            return Outcome.INVALID
        try:
            body = b"".join(encoder.encode(row).encode("utf-8") + b"\n" for row in batch)
        except TypeError, ValueError, RecursionError, OverflowError:
            return Outcome.INVALID

        try:
            await send(body)
        except TemporaryRefusal:
            return Outcome.REFUSED
        except OSError:
            return Outcome.UNKNOWN
        return Outcome.ACKNOWLEDGED

    outcomes: list[Outcome] = []
    batches = batched(records, batch_size, strict=False)
    for wave in batched(batches, parallelism, strict=False):
        async with asyncio.TaskGroup() as group:
            tasks = [group.create_task(deliver(batch)) for batch in wave]
        outcomes.extend(task.result() for task in tasks)
    return outcomes
```

## Example

```python
async def demonstrate() -> list[Outcome]:
    pulled: list[int] = []
    attempts: list[int] = []
    refused = asyncio.Event()

    def rows():
        for index in range(5):
            pulled.append(index)
            yield {"id": index, "note": "a\nb"}

    async def send(body: bytes) -> None:
        assert body.endswith(b"\n")
        records = [json.loads(line) for line in body.splitlines()]
        assert all(row["note"] == "a\nb" for row in records)
        first = records[0]["id"]
        attempts.append(first)
        if first == 0:
            await refused.wait()
            assert pulled == [0, 1, 2, 3]
        elif first == 2:
            refused.set()
            raise TemporaryRefusal
        else:
            raise TimeoutError

    async with asyncio.timeout(3):
        outcomes = await send_ndjson(rows(), send, batch_size=2, parallelism=2)
    assert sorted(attempts) == [0, 2, 4]
    return outcomes


assert asyncio.run(demonstrate()) == [Outcome.ACKNOWLEDGED, Outcome.REFUSED, Outcome.UNKNOWN]
```

## Trade-offs and Limitations

An encoding failure marks the entire batch invalid without sending it.
The caller supplies stable records, including nested values, until
encoding finishes. This is not a schema validator. Limit record sizes
separately: the wave bounds task and row counts, not bytes or encoding
time on the event loop. The outcome list grows with the batch count.

The slowest send holds up the next wave. Set transport deadlines.
Unexpected task failures can cancel sibling sends and propagate as
an exception group. Source errors and caller cancellation propagate
without returning a partial report. Earlier sends may already have
taken effect. Reconcile uncertain deliveries before resubmitting.

## Related Snippets

<!-- catalog:related:start -->
- [Keep Expected Item Failures Local in an asyncio TaskGroup](keep-expected-item-failures-local-in-an-asyncio-taskgroup.md)
- [Gather Async Results with Bounded Concurrency](gather-async-results-with-bounded-concurrency.md)
- [Parse JSON Lines Across Text Chunks with Size Limits](../data-processing/decode-bounded-json-lines-across-arbitrary-text-chunks.md)

[Catalog](../../README.md) / [Concurrency and Lifecycle](README.md) / [Async tasks](README.md#async-tasks)
<!-- catalog:related:end -->
