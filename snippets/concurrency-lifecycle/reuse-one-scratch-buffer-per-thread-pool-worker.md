---
title: "Reuse One Scratch Buffer per Thread Pool Worker"
snippet_type: recipe
use_cases:
  - concurrency-control
  - resource-management
tags: [worker-pools, thread-local, threading]
tested_python:
  - "3.14"
dependencies: []
related:
  - restore-thread-local-state-between-jobs-on-a-reused-worker.md
  - map-a-large-iterable-with-a-bounded-thread-pool-submission-buffer.md
---

# Reuse One Scratch Buffer per Thread Pool Worker

## Idea and Problem

Give each pool thread a reusable byte buffer without letting old bytes contaminate the next checksum.

Allocate one buffer in the worker initializer. Each job starts its own
checksum and consumes only the prefix filled by the last read. Return the
integer checksum, not a view into storage the next job will overwrite.

## When to Use

Use this for repeated jobs on separate blocking binary streams when
temporary allocations matter. Supply a positive buffer size and leave the
stream open until the job finishes. The caller owns the stream.

## Implementation

```python
from concurrent.futures import ThreadPoolExecutor
from io import BufferedIOBase, BytesIO
from threading import local
from zlib import crc32

scratch = local()


def initialize(size: int) -> None:
    if size < 1:
        raise ValueError("buffer must be nonempty")
    scratch.buffer = bytearray(size)


def checksum(source: BufferedIOBase) -> int:
    result = 0
    with memoryview(scratch.buffer) as block:
        while True:
            count = source.readinto(block)
            if count is None:
                raise BlockingIOError("expected a blocking stream")
            if count == 0:
                return result
            result = crc32(block[:count], result)
```

## Example

```python
def probe(payload: bytes) -> tuple[int, int]:
    with BytesIO(payload) as stream:
        return id(scratch.buffer), checksum(stream)


with ThreadPoolExecutor(max_workers=1, initializer=initialize, initargs=(4,)) as pool:
    first, short, empty = pool.map(probe, [b"abcd", b"x", b""])

assert (
    first[0] == short[0] == empty[0]
    and first[1] == crc32(b"abcd")
    and short[1] == crc32(b"x")
    and empty[1] == 0
)
```

## Trade-offs and Limitations

The scratch space stays allocated per live worker and retains old bytes.
Do not pass it to untrusted readers, reuse it reentrantly or share a
stream across jobs. A failed initializer breaks the pool. For infrequent
work, ordinary reads may be simpler. CRC detects accidental changes, not
deliberate tampering.

## Related Snippets

<!-- catalog:related:start -->
- [Restore Thread-Local State Between Jobs on a Reused Worker](restore-thread-local-state-between-jobs-on-a-reused-worker.md)
- [Map a Large Iterable with a Bounded Thread-Pool Submission Buffer](map-a-large-iterable-with-a-bounded-thread-pool-submission-buffer.md)

[Catalog](../../README.md) / [Concurrency and Lifecycle](README.md) / [Worker pools](README.md#worker-pools)
<!-- catalog:related:end -->
