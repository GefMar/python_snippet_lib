---
title: "Inspect Declared Overload Signatures Without Calling the Implementation"
snippet_type: recipe
use_cases:
  - interoperability
tags: [typing-and-introspection, overload, inspect]
tested_python:
  - "3.14"
dependencies: []
related:
  - inspect-trusted-runtime-annotations-while-preserving-unresolved-names.md
  - bind-call-arguments-and-materialize-defaults-from-a-signature.md
---

# Inspect Declared Overload Signatures Without Calling the Implementation

## Idea and Problem

Show the distinct call forms declared by overloads instead of only the broader implementation signature.

Pass the implementation to `typing.get_overloads` and inspect each
registered declaration. If none are available, report the function's own
signature. Request annotations as strings for display.

## When to Use

Generate documentation or diagnostics for trusted functions whose overload
declarations are available at runtime. The implementation and declarations
must already be loaded. No call to the function body is needed.

## Implementation

```python
from annotationlib import Format
from collections.abc import Callable
from inspect import Parameter, Signature, signature
from typing import get_overloads, overload


def declared_signatures(function: Callable[..., object]) -> list[Signature]:
    declarations = get_overloads(function) or (function,)
    return [signature(item, annotation_format=Format.STRING) for item in declarations]
```

## Example

```python
@overload
def field(value: int, /) -> int: ...


@overload
def field(*, text: str) -> str: ...


def field(value: int | None = None, /, *, text: str | None = None) -> int | str:
    raise AssertionError("implementation was called")


def plain(size: int) -> bool:
    return size > 0


forms = declared_signatures(field)
(one,) = declared_signatures(plain)
assert (
    len(forms) == 2
    and forms[0].parameters["value"].kind is Parameter.POSITIONAL_ONLY
    and forms[0].return_annotation == "int"
    and forms[1].parameters["text"].kind is Parameter.KEYWORD_ONLY
    and forms[1].return_annotation == "str"
    and one.return_annotation == "bool"
)
```

## Trade-offs and Limitations

These declarations neither dispatch calls nor enforce argument types.
Overloads present only in external stub files are not registered at
runtime. Custom signature metadata and decorators may change the result.
String formatting is not a sandbox: introspection can execute code.
The annotation format used here requires Python 3.14.

## Related Snippets

<!-- catalog:related:start -->
- [Inspect Trusted Runtime Annotations while Preserving Unresolved Names](inspect-trusted-runtime-annotations-while-preserving-unresolved-names.md)
- [Bind Call Arguments and Materialize Defaults from a Signature](bind-call-arguments-and-materialize-defaults-from-a-signature.md)

[Catalog](../../README.md) / [Python Language](README.md) / [Typing and introspection](README.md#typing-and-introspection)
<!-- catalog:related:end -->
