---
title: "Report JSON and TOML Syntax Locations Without Echoing Input"
snippet_type: recipe
use_cases:
  - parsing
  - validation
tags: [document-formats, syntax-errors]
tested_python:
  - "3.14"
dependencies: []
related:
  - parse-bounded-toml-into-an-immutable-typed-tree.md
  - parse-bounded-utf-8-json-without-duplicate-object-names-or-non-finite-numbers.md
---

# Report JSON and TOML Syntax Locations Without Echoing Input

## Idea and Problem

Give an editor a line and column for a configuration error without returning the document or a raw parser message.

Both decoders expose structured positions on Python 3.14. Extract just those integers inside the exception handler. Keeping the original exception in a diagnostic queue could retain the whole document.

## When to Use

Check the syntax of a short, decoded string when the format is known and the
caller only needs an error location. The returned line and column are
one-based as reported by the parser. `None` means the parser accepted the
input.

## Implementation

```python
import json
import tomllib


def syntax_position(text: str, kind: str) -> tuple[int, int] | None:
    try:
        if kind == "json":
            json.loads(text)
        elif kind == "toml":
            tomllib.loads(text)
        else:
            raise ValueError("unsupported format")
    except (json.JSONDecodeError, tomllib.TOMLDecodeError) as error:
        return error.lineno, error.colno
    return None
```

## Example

```python
assert syntax_position('{"a":1,\n "b":!}', "json") == (2, 6)
assert syntax_position("a = 1\nb = !", "toml") == (2, 5)
assert syntax_position("null", "json") is None
assert syntax_position('name = "sample"', "toml") is None
```

## Trade-offs and Limitations

The parser may notice a problem after its cause, and columns need not match visual widths. Only decoder syntax exceptions are converted. Size, recursion and other failures can propagate. This is not a schema check: the default JSON decoder accepts duplicate keys and nonfinite numbers. If you also need the value, handle diagnostics where you already parse it.

## Related Snippets

<!-- catalog:related:start -->
- [Parse TOML into an Immutable Typed Tree](parse-bounded-toml-into-an-immutable-typed-tree.md)
- [Parse UTF-8 JSON Without Duplicate Object Names or Non-Finite Numbers](parse-bounded-utf-8-json-without-duplicate-object-names-or-non-finite-numbers.md)

[Catalog](../../README.md) / [Configuration and Serialization](README.md) / [Document formats](README.md#document-formats)
<!-- catalog:related:end -->
