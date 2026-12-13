---
title: "Await a Hook Result Only When It Is Awaitable"
snippet_type: idiom
use_cases:
  - interoperability
  - validation
tested_python:
  - "3.14"
dependencies: []
related:
  - ../testing-tooling/verify-that-an-async-collaborator-is-called-and-awaited-exactly.md
  - keep-bound-method-registrations-without-retaining-their-owners.md
---

# Await a Hook Result Only When It Is Awaitable

## Idea and Problem

Call a label provider once whether it returns text immediately or produces an awaitable for the text.

Checking whether the provider is a coroutine function misses synchronous
wrappers that return an awaitable. Inspect the result of the call instead,
await it if necessary and validate the final value at the same boundary.

## When to Use

Use this in an asynchronous caller that accepts both fast synchronous and
asynchronous hooks. Require a string or one awaitable that resolves directly
to a string. An empty string is valid, not a missing value.

## Implementation

```python
import asyncio
from collections.abc import Callable
from inspect import isawaitable


async def resolve_label(provider: Callable[[str], object], key: str) -> str:
    result = provider(key)
    if isawaitable(result):
        result = await result
    if not isinstance(result, str):
        raise TypeError("expected a text label")
    return result
```

## Example

```python
calls: list[str] = []


async def lookup(key: str) -> str:
    return key.upper()


def wrapped(key: str) -> object:
    calls.append(key)
    return lookup(key)


async def exercise() -> tuple[str, str, str]:
    empty = await resolve_label(lambda _: "", "unused")
    direct = await resolve_label(lookup, "blue")
    indirect = await resolve_label(wrapped, "red")
    try:
        await resolve_label(lambda _: 0, "missing")
    except TypeError as error:
        assert str(error) == "expected a text label"
    else:
        raise AssertionError("non-text result accepted")
    return empty, direct, indirect


assert asyncio.run(exercise()) == ("", "BLUE", "RED") and calls == ["red"]
```

## Trade-offs and Limitations

Synchronous work still runs on the event loop thread. The provider must
return an awaitable compatible with that loop, not a nested chain of
awaitables. Exceptions and cancellation propagate. Prefer one uniform
async contract if all providers are under your control.

## Related Snippets

<!-- catalog:related:start -->
- [Verify That an Async Collaborator Is Called and Awaited Exactly](../testing-tooling/verify-that-an-async-collaborator-is-called-and-awaited-exactly.md)
- [Keep Bound-Method Registrations without Retaining Their Owners](keep-bound-method-registrations-without-retaining-their-owners.md)
<!-- catalog:related:end -->
