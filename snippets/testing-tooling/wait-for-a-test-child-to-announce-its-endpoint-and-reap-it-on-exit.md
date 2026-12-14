---
title: "Wait for a Test Child to Announce Its Endpoint and Reap It on Exit"
snippet_type: testing-technique
use_cases:
  - testing
  - lifecycle-management
  - resource-management
tags: [concurrency-tests, subprocess]
tested_python:
  - "3.14"
dependencies: []
related:
  - wait-for-every-named-connector-under-one-shared-deadline.md
  - ../concurrency-lifecycle/stream-bounded-stdout-and-stderr-lines-from-a-posix-process.md
---

# Wait for a Test Child to Announce Its Endpoint and Reap It on Exit

## Idea and Problem

Use the address and assigned port reported by the child you started, and take responsibility for stopping it before waiting for readiness.

A free port can be claimed by another process. A successful connection
can also reach the wrong listener. Have the child request an assigned
port, finish initialization, then write one readiness line to a
dedicated channel owned by this launch.

## When to Use

Start a test child through a synchronous adapter that exposes a dedicated
readiness channel. The only message is `READY <host> <port>` followed by a
single LF. Accept the loopback literals `127.0.0.1` and `::1`. The adapter
must bound reads by the supplied timeout and return at most 64 bytes per read,
with empty bytes for end of input. It must not block waiting for an entire
line.

## Implementation

```python
import time
from collections.abc import Callable, Iterator
from contextlib import contextmanager
from math import isfinite
from typing import Protocol


class Child(Protocol):
    def poll(self) -> int | None: ...
    def read_ready(self, timeout: float) -> bytes: ...
    def terminate(self) -> None: ...
    def kill(self) -> None: ...
    def wait(self, timeout: float) -> int: ...


def announced_endpoint(
    child: Child, deadline: float, clock: Callable[[], float]
) -> tuple[str, int]:
    line = bytearray()
    while True:
        code = child.poll()
        if code is not None:
            raise RuntimeError(f"child exited before readiness: {code}")
        remaining = deadline - clock()
        if remaining <= 0:
            raise TimeoutError("readiness deadline reached")
        chunk = child.read_ready(remaining)
        code = child.poll()
        if code is not None:
            raise RuntimeError(f"child exited during readiness: {code}")
        if clock() >= deadline:
            raise TimeoutError("late readiness message")
        if not chunk:
            raise EOFError("incomplete readiness message")
        line.extend(chunk)
        if len(line) > 64:
            raise ValueError("readiness line too long")
        if b"\n" in line:
            break

    fields = line.removesuffix(b"\n").decode("ascii").split(" ")
    if len(fields) != 3 or fields[0] != "READY" or fields[1] not in ("127.0.0.1", "::1"):
        raise ValueError("invalid readiness line")
    port = fields[2]
    if not port.isdecimal() or not 1 <= int(port) <= 65535:
        raise ValueError("invalid assigned port")
    return fields[1], int(port)


@contextmanager
def ready_child(
    start: Callable[[], Child],
    timeout: float,
    clock: Callable[[], float] = time.monotonic,
) -> Iterator[tuple[str, int]]:
    if type(timeout) not in (int, float) or not isfinite(timeout) or timeout <= 0:
        raise ValueError("use a finite positive readiness timeout")
    child = start()
    try:
        yield announced_endpoint(child, clock() + timeout, clock)
    finally:
        if child.poll() is None:
            child.terminate()
        try:
            child.wait(1.0)
        except TimeoutError:
            child.kill()
            child.wait(1.0)
```

## Example

```python
class ModelChild:
    def __init__(self, chunks: list[bytes], code: int | None = None) -> None:
        self.chunks = iter(chunks)
        self.code = code
        self.actions: list[str] = []

    def poll(self) -> int | None:
        return self.code

    def read_ready(self, timeout: float) -> bytes:
        return next(self.chunks, b"")

    def terminate(self) -> None:
        self.actions.append("terminate")  # Model a child ignoring graceful shutdown.

    def kill(self) -> None:
        self.actions.append("kill")
        self.code = -1

    def wait(self, timeout: float) -> int:
        self.actions.append("wait")
        if self.code is None:
            raise TimeoutError
        return self.code


shutdown = ["terminate", "wait", "kill", "wait"]
live = ModelChild([b"READY ::1 43", b"127\n"])
with ready_child(lambda: live, 2, clock=lambda: 0) as address:
    assert address == ("::1", 43127) and live.actions == []
assert live.actions == shutdown

partial = ModelChild([b"READY 127.0.0.1 42"])
try:
    with ready_child(lambda: partial, 2, clock=lambda: 0):
        raise AssertionError("an unterminated line is not ready")
except EOFError:
    assert partial.actions == shutdown

exited = ModelChild([], code=0)
try:
    with ready_child(lambda: exited, 2, clock=lambda: 0):
        raise AssertionError("even a clean early exit is not ready")
except RuntimeError as error:
    assert "exited before readiness" in str(error)

assert exited.actions == ["wait"]
```

## Trade-offs and Limitations

The model tests ownership and framing, not network connectivity or
real process behavior. Readiness is a snapshot: the child can exit
after reporting it. The adapter must wake reads on exit, close owned
channels on reaping and tolerate a process exiting during termination.
Translate read and wait timeouts to `TimeoutError`.

The startup budget begins after launch. A failed launcher owns its
partial resources. Once it returns a child, cleanup also runs on
startup and test failures. Shutdown has two separate one-second waits.
If forced termination or the final wait fails, that failure propagates;
the fixture cannot promise that a faulty adapter released the child.

## Related Snippets

<!-- catalog:related:start -->
- [Wait for Every Named Connector Under One Shared Deadline](wait-for-every-named-connector-under-one-shared-deadline.md)
- [Stream Bounded stdout and stderr Lines from a POSIX Process](../concurrency-lifecycle/stream-bounded-stdout-and-stderr-lines-from-a-posix-process.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Concurrency tests](README.md#concurrency-tests)
<!-- catalog:related:end -->
