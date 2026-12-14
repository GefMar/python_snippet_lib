---
title: "Check a Decorated Call Against Both Public and Wrapper Signatures"
snippet_type: testing-technique
use_cases:
  - testing
  - validation
tags: [behavioral-checks, signature, functools]
tested_python:
  - "3.14"
dependencies: []
related:
  - ../python-language/bind-call-arguments-and-materialize-defaults-from-a-signature.md
  - ../python-language/check-a-bounded-abstract-call-shape-against-a-signature-without-invocation.md
---

# Check a Decorated Call Against Both Public and Wrapper Signatures

## Idea and Problem

Find a wrapper that advertises a keyword it cannot accept without running the decorated operation.

A decorator can copy metadata correctly while narrowing the actual parameter
list. Compare binding against the signature reached through `__wrapped__`
with binding against the outer wrapper itself.

## When to Use

Check whether a decorated Python function accepts the calls advertised by its
wrapped signature. The decorator must use `functools.wraps` without a custom
`__signature__`. Supply representative calls from the public API, including
keyword-only options. A pair of successes is necessary for a transparent
wrapper, but not proof that it forwards arguments correctly.

## Implementation

```python
from collections.abc import Callable
from functools import wraps
from inspect import Signature, signature


def binding_report(
    function: Callable[..., object], /, *args: object, **kwargs: object
) -> tuple[bool, bool]:
    def accepts(shape: Signature) -> bool:
        try:
            shape.bind(*args, **kwargs)
        except TypeError:
            return False
        return True

    return accepts(signature(function)), accepts(signature(function, follow_wrapped=False))
```

## Example

```python
calls: list[str] = []


def deliver(key: str, *, urgent: bool = False) -> None:
    calls.append(key)


@wraps(deliver)
def wrapped(key: str) -> None:
    deliver(key)


assert binding_report(wrapped, "a") == (True, True)
assert binding_report(wrapped, "a", urgent=True) == (True, False)
assert binding_report(wrapped) == (False, False)
assert not calls
```

## Trade-offs and Limitations

A custom `__signature__` may override either result. Introspection can
execute code, including annotation evaluation, and can fail; those errors
propagate. This checks argument binding, not types, return values, intermediate
decorators or runtime behavior. Test the actual call separately when safe.

## Related Snippets

<!-- catalog:related:start -->
- [Bind Call Arguments and Materialize Defaults from a Signature](../python-language/bind-call-arguments-and-materialize-defaults-from-a-signature.md)
- [Check an Abstract Call Shape Against a Signature Without Invocation](../python-language/check-a-bounded-abstract-call-shape-against-a-signature-without-invocation.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Behavioral checks](README.md#behavioral-checks)
<!-- catalog:related:end -->
