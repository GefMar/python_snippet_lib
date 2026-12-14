---
title: "Exchange a Framed RPC Request and Response over a Duplex Pipe Using JSON"
snippet_type: integration
use_cases:
  - interoperability
  - lifecycle-management
  - serialization
tags: [processes, rpc, json]
tested_python:
  - "3.14"
dependencies: []
related:
  - ../networking-protocols/dispatch-a-bounded-rpc-envelope-through-a-closed-path-to-codec-registry.md
  - ../networking-protocols/decode-little-endian-length-prefixed-frames-across-pauses.md
---

# Exchange a Framed RPC Request and Response over a Duplex Pipe Using JSON

## Idea and Problem

Send one request and one reply over a duplex pipe using bounded UTF-8 JSON messages instead of serialized Python objects.

Each endpoint has one owner. A fresh pipe per call keeps the reply tied to
its request without IDs or a queue of pending calls. The worker exposes one
operation, integer square root, and reports a negative argument with a fixed
error code rather than sending an exception object.

## When to Use

Use this for small exchanges between cooperating local peers. Pass each peer
its own endpoint, close any redundant copies, and run the worker concurrently.
The example uses a thread so that both ends of a real pipe can be exercised
without a process bootstrapping convention.

## Implementation

```python
import json
from concurrent.futures import ThreadPoolExecutor
from math import isqrt
from multiprocessing import Pipe
from multiprocessing.connection import Connection
from time import monotonic

_MAX_FRAME = 512
_MAX_ARG = 1_000_000


class RemoteFailure(Exception):
    pass


def _remaining(deadline: float) -> float:
    now = monotonic()
    if type(deadline) not in (int, float) or not deadline <= now + 300:
        raise ValueError("expected a monotonic deadline at most 300 seconds ahead")
    if deadline <= now:
        raise TimeoutError("deadline expired")
    return deadline - now


def _receive(pipe: Connection, deadline: float) -> tuple[str, object]:
    if not pipe.poll(_remaining(deadline)):
        raise TimeoutError("no pipe message in time")
    frame = pipe.recv_bytes(maxlength=_MAX_FRAME)
    if monotonic() >= deadline:
        raise TimeoutError("pipe message arrived too late")
    message = json.loads(frame.decode("utf-8"))
    if type(message) is not list or len(message) != 2 or type(message[0]) is not str:
        raise ValueError("expected a tagged pair")
    return message[0], message[1]


def _argument(value: object) -> int:
    if type(value) is not int or not -_MAX_ARG <= value <= _MAX_ARG:
        raise ValueError("expected a bounded integer")
    return value


def serve_once(pipe: Connection, *, deadline: float) -> None:
    with pipe:
        method, raw = _receive(pipe, deadline)
        if method != "isqrt":
            raise ValueError("unknown method")
        value = _argument(raw)
        reply = ["error", "negative"] if value < 0 else ["ok", isqrt(value)]
        _remaining(deadline)
        pipe.send_bytes(json.dumps(reply).encode("utf-8"))


def remote_isqrt(pipe: Connection, value: int, *, deadline: float) -> int:
    with pipe:
        request = ["isqrt", _argument(value)]
        _remaining(deadline)
        pipe.send_bytes(json.dumps(request).encode("utf-8"))
        status, result = _receive(pipe, deadline)
        if value < 0 and status == "error" and result == "negative":
            raise RemoteFailure("negative input")
        if (
            value < 0
            or status != "ok"
            or type(result) is not int
            or not 0 <= result <= isqrt(_MAX_ARG)
        ):
            raise ValueError("invalid reply")
        return result
```

## Example

```python
def exchange(value: int) -> int:
    client, worker = Pipe(duplex=True)
    with client, worker, ThreadPoolExecutor(max_workers=1) as pool:
        deadline = monotonic() + 5.0
        task = pool.submit(serve_once, worker, deadline=deadline)
        answer = remote_isqrt(client, value, deadline=deadline)
        task.result()
        return answer


assert exchange(80) == 8
try:
    exchange(-1)
except RemoteFailure:
    pass
else:
    raise AssertionError("expected a remote failure")

client, worker = Pipe(duplex=True)
with client:
    client.send_bytes(b'["isqrt", true]')
    try:
        serve_once(worker, deadline=monotonic() + 5.0)
    except ValueError:
        pass
    else:
        raise AssertionError("a boolean is not an integer argument")
assert client.closed and worker.closed
```

## Trade-offs and Limitations

Use an absolute monotonic deadline at most 300 seconds ahead. The pipe frames each
`send_bytes` message; the fixed tags and integer bounds keep local frames well
below the cap. On receipt, the cap applies before decoding. Oversize messages
raise `OSError`, malformed data raises `ValueError`, and an orderly close
before a message raises `EOFError`. Both peers close their endpoints even on
failure. Do not retry an uncertain call blindly.

The deadline limits polling and rejects late frames. It cannot interrupt a
blocking write, completion of a partial frame or a worker that fails to exit.
Joining a worker can take longer. Use a supervised transport with cancellable
I/O if a hard bound is required.

## Related Snippets

<!-- catalog:related:start -->
- [Dispatch an RPC Envelope Through a Closed Path-to-Codec Registry](../networking-protocols/dispatch-a-bounded-rpc-envelope-through-a-closed-path-to-codec-registry.md)
- [Decode Little-Endian Length-Prefixed Frames Across Pauses](../networking-protocols/decode-little-endian-length-prefixed-frames-across-pauses.md)

[Catalog](../../README.md) / [Concurrency and Lifecycle](README.md) / [Processes](README.md#processes)
<!-- catalog:related:end -->
