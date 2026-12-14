---
title: "Distinguish Transport Status and Body Failures Across HTTP Checks"
snippet_type: recipe
use_cases:
  - networking
  - observability
  - testing
tags: [clients-and-pagination, status-codes]
tested_python:
  - "3.14"
dependencies: []
related:
  - run-ordered-http-request-and-response-layers-around-one-handler.md
  - classify-one-http-1-response-body-framing-from-validated-metadata.md
---

# Distinguish Transport Status and Body Failures Across HTTP Checks

## Idea and Problem

Run a list of HTTP checks in order and report whether each failure came from the transport, the status code or an unexpected body.

## When to Use

Use this when different paths have different success criteria. An adapter returns a validated status and bounded body, or raises a dedicated transport exception. A body predicate receives only responses with the expected status.

## Implementation

```python
from collections.abc import Callable, Iterable, Iterator
from dataclasses import dataclass
from typing import Literal


class TransportFailure(Exception):
    pass


@dataclass(frozen=True)
class Check:
    path: str
    expected_status: int
    accepts: Callable[[bytes], bool]


@dataclass(frozen=True)
class Outcome:
    path: str
    result: Literal["transport", "status", "body", "ok"]
    status: int | None


def run_checks(
    checks: Iterable[Check], fetch: Callable[[str], tuple[int, bytes]]
) -> Iterator[Outcome]:
    for check in checks:
        try:
            status, body = fetch(check.path)
        except TransportFailure:
            yield Outcome(check.path, "transport", None)
            continue
        if status != check.expected_status:
            yield Outcome(check.path, "status", status)
        elif not check.accepts(body):
            yield Outcome(check.path, "body", status)
        else:
            yield Outcome(check.path, "ok", status)
```

## Example

```python
def fake_fetch(path: str) -> tuple[int, bytes]:
    if path == "/late":
        raise TransportFailure("timeout")
    return {"/busy": (503, b""), "/state": (200, b"waiting"), "/empty": (204, b"")}[path]


inspected: list[bytes] = []


def ready(body: bytes) -> bool:
    inspected.append(body)
    return body == b"ready"


checks = [Check(path, 200, ready) for path in ("/late", "/busy", "/state")]
checks.append(Check("/empty", 204, lambda body: body == b""))
assert list(run_checks(checks, fake_fetch)) == [
    Outcome("/late", "transport", None),
    Outcome("/busy", "status", 503),
    Outcome("/state", "body", 200),
    Outcome("/empty", "ok", 204),
]
assert inspected == [b"waiting"]
```

## Trade-offs and Limitations

Checks run sequentially as the caller consumes the iterator. A slow fetch delays all later checks. Set timeouts and release resources inside the adapter. A predicate should return false for expected mismatches; exceptions from predicates or unexpected adapter errors stop iteration. The example uses no network.

## Related Snippets

<!-- catalog:related:start -->
- [Run Ordered HTTP Request and Response Layers Around One Handler](run-ordered-http-request-and-response-layers-around-one-handler.md)
- [Classify One HTTP/1 Response Body Framing from Validated Metadata](classify-one-http-1-response-body-framing-from-validated-metadata.md)

[Catalog](../../README.md) / [Networking and Protocols](README.md) / [Clients and pagination](README.md#clients-and-pagination)
<!-- catalog:related:end -->
