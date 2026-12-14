---
title: "Keep JSON Number Spellings Distinct from Quoted Text"
snippet_type: recipe
use_cases:
  - parsing
  - interoperability
tags: [json, number-parsing]
tested_python:
  - "3.14"
dependencies: []
related:
  - parse-bounded-utf-8-json-without-duplicate-object-names-or-non-finite-numbers.md
  - decode-one-json-prefix-before-an-explicit-separator.md
---

# Keep JSON Number Spellings Distinct from Quoted Text

## Idea and Problem

Compare the original spelling of JSON numbers without confusing a numeric token with a string that contains the same characters.

Use both numeric hooks on the standard decoder. They receive the original token text before conversion. Wrap that text in a separate type so negative zero, fractional precision and exponent spelling remain visible.

## When to Use

Inspect a small export when a serializer must preserve distinctions such as
`1`, `1.0` and `1e0`. Supply trusted, shallow JSON text with unique object
keys. The example caps the input at 4096 characters.

## Implementation

```python
import json
from dataclasses import dataclass
from typing import Never


@dataclass(frozen=True)
class NumberToken:
    text: str


def reject_constant(token: str) -> Never:
    raise ValueError(f"invalid JSON number: {token}")


def inspect_numbers(text: str) -> object:
    if type(text) is not str or len(text) > 4096:
        raise ValueError("expected at most 4096 characters")
    return json.loads(
        text, parse_int=NumberToken, parse_float=NumberToken, parse_constant=reject_constant
    )
```

## Example

```python
record = inspect_numbers('{"data":[-0,1.00,1E+3,"1.00",true,null]}')
assert record == {
    "data": [NumberToken("-0"), NumberToken("1.00"), NumberToken("1E+3"), "1.00", True, None]
}
assert inspect_numbers("1e3") != inspect_numbers("1000")
assert inspect_numbers("1") != inspect_numbers('"1"')
```

## Trade-offs and Limitations

This preserves numeric tokens, not document layout, duplicate names or string escaping. The integer hook bypasses the usual integer conversion limit. The text cap does not bound nesting depth or the magnitude of an exponent. Do not blindly expand tokens or feed them back to `json.dumps`; they are inspection objects, not numeric values.

## Related Snippets

<!-- catalog:related:start -->
- [Parse UTF-8 JSON Without Duplicate Object Names or Non-Finite Numbers](parse-bounded-utf-8-json-without-duplicate-object-names-or-non-finite-numbers.md)
- [Decode One JSON Prefix Before an Explicit Separator](decode-one-json-prefix-before-an-explicit-separator.md)

[Catalog](../../README.md) / [Configuration and Serialization](README.md) / [JSON](README.md#json)
<!-- catalog:related:end -->
