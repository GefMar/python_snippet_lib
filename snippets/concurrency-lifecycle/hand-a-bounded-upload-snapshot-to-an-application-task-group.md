---
title: "Hand a Bounded Upload Snapshot to an Application Task Group"
snippet_type: pattern
use_cases:
  - concurrency-control
  - lifecycle-management
  - resource-management
tags: [async-tasks, taskgroup, asyncio]
tested_python:
  - "3.14"
dependencies: []
related:
  - isolate-asyncio-completion-callbacks-from-request-context.md
  - drain-bounded-asyncio-queue-work-with-graceful-shutdown.md
---

# Hand a Bounded Upload Snapshot to an Application Task Group

## Idea and Problem

Start a background upload that can finish after the request closes its stream and clears its context.

Copy a small body into immutable bytes before scheduling anything.
Register the upload with a longer-lived task group in an empty context.
Keep the transfer outcome separate from its notification: a broken
success callback must not turn a completed upload into a failed one.

## When to Use

Use this with a small, already buffered binary stream positioned at
the start of the payload. Pass an active application-owned task group,
an asynchronous sender and two fast synchronous callbacks. The owner
must keep the task handles and inspect their reports after completion.
Neither the sender nor the callbacks should capture request objects.

## Implementation

```python
import asyncio
from collections.abc import Awaitable, Callable
from contextvars import Context, ContextVar
from dataclasses import dataclass
from io import BytesIO
from typing import BinaryIO

MAX_BYTES = 1_048_576


@dataclass(frozen=True)
class UploadReport:
    transfer_error: Exception | None
    callback_error: Exception | None


def submit_upload(
    owner: asyncio.TaskGroup,
    stream: BinaryIO,
    send: Callable[[bytes], Awaitable[None]],
    *,
    on_success: Callable[[], None],
    on_failure: Callable[[Exception], None],
) -> asyncio.Task[UploadReport]:
    buffer = bytearray()
    while True:
        chunk = stream.read(MAX_BYTES + 1 - len(buffer))
        if type(chunk) is not bytes:
            raise TypeError("expected a blocking binary stream")
        if not chunk:
            break
        if len(buffer) + len(chunk) > MAX_BYTES:
            raise ValueError("upload exceeds one MiB")
        buffer.extend(chunk)
    body = bytes(buffer)

    async def deliver() -> UploadReport:
        failure: Exception | None = None
        try:
            await send(body)
        except Exception as error:
            failure = error

        try:
            if failure is None:
                on_success()
            else:
                on_failure(failure)
        except Exception as notification:
            return UploadReport(failure, notification)
        return UploadReport(failure, None)

    return Context().run(owner.create_task, deliver(), eager_start=False)
```

## Example

```python
async def demonstrate() -> tuple[UploadReport, UploadReport]:
    label = ContextVar("label", default="background")
    attempts: list[tuple[str, bytes]] = []
    failures: list[Exception] = []

    async def send(body: bytes) -> None:
        attempts.append((label.get(), body))
        if body == b"second":
            raise TimeoutError("no acknowledgement")

    def broken_notice() -> None:
        raise LookupError("notification failed")

    started = asyncio.Event()
    notices: list[str] = []

    async def stalled(body: bytes) -> None:
        started.set()
        await asyncio.Event().wait()

    async with asyncio.TaskGroup() as owner:
        with label.set("request"), BytesIO(b"first") as first, BytesIO(b"second") as second:
            tasks = [
                submit_upload(
                    owner, stream, send, on_success=broken_notice, on_failure=failures.append
                )
                for stream in (first, second)
            ]
        assert first.closed and second.closed and not attempts
        with BytesIO(b"third") as third:
            cancelled = submit_upload(
                owner,
                third,
                stalled,
                on_success=lambda: notices.append("sent"),
                on_failure=failures.append,
            )
        async with asyncio.timeout(3):
            await started.wait()
        cancelled.cancel()

    assert cancelled.cancelled() and not notices
    sent, uncertain = (task.result() for task in tasks)
    assert sorted(attempts) == [("background", b"first"), ("background", b"second")]
    assert failures == [uncertain.transfer_error]
    return sent, uncertain


sent, uncertain = asyncio.run(demonstrate())
assert sent.transfer_error is None and isinstance(sent.callback_error, LookupError)
assert isinstance(uncertain.transfer_error, TimeoutError) and uncertain.callback_error is None
```

## Trade-offs and Limitations

The synchronous copy consumes up to one byte beyond the limit to detect
overflow. Read failures occur before submission. The limit applies per
upload, not across the group. Bound concurrent admissions separately.

Ordinary errors become report fields, so they do not cancel sibling
uploads. Cancellation during the send propagates without invoking
either callback. The sender must cooperate with cancellation and set
its own deadline. A timeout or cancellation can leave delivery unknown;
there is no automatic replay. An application task group is not a
durable queue and cannot survive process exit.

## Related Snippets

<!-- catalog:related:start -->
- [Isolate asyncio Completion Callbacks from Request Context](isolate-asyncio-completion-callbacks-from-request-context.md)
- [Drain an asyncio Queue with Graceful Shutdown](drain-bounded-asyncio-queue-work-with-graceful-shutdown.md)

[Catalog](../../README.md) / [Concurrency and Lifecycle](README.md) / [Async tasks](README.md#async-tasks)
<!-- catalog:related:end -->
