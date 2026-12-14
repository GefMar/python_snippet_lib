---
title: "Capture Uncaught Worker Errors with a Scoped Thread Hook"
snippet_type: testing-technique
use_cases:
  - concurrency-control
  - testing
tags: [concurrency-tests, threading, unittest]
tested_python:
  - "3.14"
dependencies: []
related:
  - capture-unraisable-exception-types-in-a-scoped-test.md
  - wait-for-a-cross-thread-callback-with-threadingmock-instead-of-sleeping.md
---

# Capture Uncaught Worker Errors with a Scoped Thread Hook

## Idea and Problem

Verify which exception escaped a worker thread without parsing its traceback or retaining the exception object.

Joining a thread waits for termination but does not re-raise the worker's
exception. Temporarily replace the thread exception hook, recognize the
target by identity and delegate other failures to the previous hook.

## When to Use

Observe uncaught errors from one short-lived thread in an isolated test.
Install the hook before starting the thread. Keep a reference to the thread in
the caller so the test can release and join it if the wait times out. Supply a
finite positive timeout in seconds.

## Implementation

```python
import threading
from unittest.mock import patch


def worker_error(worker: threading.Thread, timeout: float = 3.0) -> str | None:
    previous = threading.excepthook
    observed: str | None = None

    def capture(args: threading.ExceptHookArgs) -> None:
        nonlocal observed
        if args.thread is worker:
            observed = args.exc_type.__name__
        else:
            previous(args)

    with patch.object(threading, "excepthook", capture):
        worker.start()
        worker.join(timeout)
        if worker.is_alive():
            raise TimeoutError("worker still running")
    return observed
```

## Example

```python
def fail() -> None:
    raise ValueError("invalid row")


original = threading.excepthook
failure = worker_error(threading.Thread(target=fail))
success = worker_error(threading.Thread(target=lambda: None))
assert failure == "ValueError" and success is None and threading.excepthook is original
```

## Trade-offs and Limitations

The hook is global. Do not overlap patches or rely on it for executor
jobs that store exceptions in futures. A timeout restores the hook but
does not stop the thread; later failures may reach the restored hook.
This records even `SystemExit`, which the default hook usually ignores.
Exception names alone cannot distinguish classes with the same name.

## Related Snippets

<!-- catalog:related:start -->
- [Capture Unraisable Exception Types in a Scoped Test](capture-unraisable-exception-types-in-a-scoped-test.md)
- [Wait for a Cross-Thread Callback with ThreadingMock Instead of Sleeping](wait-for-a-cross-thread-callback-with-threadingmock-instead-of-sleeping.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Concurrency tests](README.md#concurrency-tests)
<!-- catalog:related:end -->
