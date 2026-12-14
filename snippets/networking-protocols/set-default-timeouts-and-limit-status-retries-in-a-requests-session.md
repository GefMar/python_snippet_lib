---
title: "Set Default Timeouts and Limit Status Retries in a Requests Session"
snippet_type: integration
use_cases:
  - networking
  - configuration
tags: [clients-and-pagination, requests, urllib3]
tested_python:
  - "3.14"
dependencies:
  - name: requests
    version: "2.34.2"
  - name: urllib3
    version: "2.8.0"
related:
  - interpret-one-bounded-retry-after-value-under-a-closed-modern-sender-profile.md
  - ../reliability-resilience/retry-a-safe-operation-on-selected-exceptions-before-a-deadline.md
---

# Set Default Timeouts and Limit Status Retries in a Requests Session

## Idea and Problem

Give a Requests session a connect and read timeout while limiting automatic status retries to bodyless GET and HEAD requests.

## When to Use

Use a dedicated session when the upstream supports replaying reads. Requests can pass an explicit `None` for an omitted timeout, so `setdefault` alone is not enough. Treat both missing and null as the default. Preserve explicit values and validate them in the usual Requests transport.

## Implementation

```python
from io import BytesIO
from unittest.mock import patch

from requests import PreparedRequest, Request, Response, Session
from requests.adapters import HTTPAdapter
from urllib3.util import Retry

READS = frozenset({"GET", "HEAD"})


class ReadSession(Session):
    def __init__(self) -> None:
        super().__init__()
        policy = Retry(
            total=2,
            status=2,
            connect=0,
            read=0,
            other=0,
            redirect=0,
            allowed_methods=READS,
            status_forcelist=(502, 503, 504),
            backoff_factor=0.25,
            retry_after_max=30,
            raise_on_status=False,
        )
        for prefix in ("http://", "https://"):
            self.mount(prefix, HTTPAdapter(max_retries=policy))

    def send(self, request: PreparedRequest, **kwargs) -> Response:
        if (request.method or "").upper() in READS and request.body is not None:
            raise ValueError("use a bodyless read")
        if kwargs.get("timeout") is None:
            kwargs["timeout"] = (2.0, 5.0)
        return super().send(request, **kwargs)
```

## Example

```python
observed = []


def respond(request, **options):
    observed.append(options["timeout"])
    response = Response()
    response.status_code = 200
    response.request = request
    response.url = request.url
    response.raw = BytesIO(b"ok")
    return response


with ReadSession() as session:
    session.trust_env = False
    url = "https://example.org/items"
    adapter = session.get_adapter(url)
    with patch.object(adapter, "send", side_effect=respond):
        session.get(url)
        session.get(url, timeout=None)
        session.get(url, timeout=(1, 3))
        prepared = Request("GET", url, data=b"payload").prepare()
        prepared.method = "get"
        try:
            session.send(prepared)
        except ValueError:
            pass
        else:
            raise AssertionError("a read with a body reached the adapter")
    assert adapter.max_retries.is_retry("GET", 503)
    assert not adapter.max_retries.is_retry("POST", 503)
assert observed == [(2.0, 5.0), (2.0, 5.0), (1, 3)]
```

## Trade-offs and Limitations

The example replaces the transport to observe passed timeouts. In normal use the adapter allows two status retries, then returns the final response. Check it with `raise_for_status()` when appropriate. The default Retry-After policy can also retry 413 and 429 with that header; server-directed delays are capped at 30 seconds. Connection and read errors have no retry budget.

These timeouts apply per attempt, not to the total call. An explicit timeout tuple may disable a component. Requests handles redirects separately and can resend a write; set `allow_redirects=False` when replay is forbidden. Do not mount another adapter without reviewing its policy.

## Related Snippets

<!-- catalog:related:start -->
- [Parse HTTP Retry-After as Delay Seconds or an IMF-fixdate](interpret-one-bounded-retry-after-value-under-a-closed-modern-sender-profile.md)
- [Retry a Safe Operation on Selected Exceptions Before a Deadline](../reliability-resilience/retry-a-safe-operation-on-selected-exceptions-before-a-deadline.md)

[Catalog](../../README.md) / [Networking and Protocols](README.md) / [Clients and pagination](README.md#clients-and-pagination)
<!-- catalog:related:end -->
