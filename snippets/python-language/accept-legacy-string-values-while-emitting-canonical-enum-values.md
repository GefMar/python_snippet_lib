---
title: "Accept Legacy String Values While Emitting Canonical Enum Values"
snippet_type: idiom
use_cases:
  - configuration
  - interoperability
tags: [data-model, enum]
tested_python:
  - "3.14"
dependencies: []
related:
  - enforce-unique-contiguous-ordered-codes-with-intenum.md
  - dispatch-named-strategies-with-an-explicit-function-mapping.md
---

# Accept Legacy String Values While Emitting Canonical Enum Values

## Idea and Problem

Accept a small set of legacy input spellings while writing only current values back to configuration.

Enum lookup first tries the declared values. Define a missing-value hook
to map only known older spellings to existing members. An unmatched value
continues to fail instead of being silently normalized.

## When to Use

During a migration, accept a short list of old spellings without making all
input case-insensitive or trimming spaces. Use the parser at a boundary that
requires plain strings, then serialize the member's value, not its name or the
input text.

## Implementation

```python
from enum import StrEnum
from typing import Self


class Mode(StrEnum):
    FAST = "fast"
    CAREFUL = "careful"

    @classmethod
    def _missing_(cls, value: object) -> Self | None:
        if value == "quick":
            return cls.FAST
        if value == "thorough":
            return cls.CAREFUL
        return None


def parse_mode(raw: object) -> Mode:
    if type(raw) is not str:
        raise TypeError("expected a plain string")
    return Mode(raw)
```

## Example

```python
modes = [parse_mode(word) for word in ("quick", "fast", "thorough")]
assert modes[0] is modes[1] is Mode.FAST

for invalid in ("Quick", " fast", "quick ", "FAST", ""):
    try:
        parse_mode(invalid)
    except ValueError:
        continue
    raise AssertionError(f"accepted {invalid!r}")

assert [mode.value for mode in modes] == ["fast", "fast", "careful"]
```

## Trade-offs and Limitations

A second member name for the same value does not add a new input value.
On Python 3.13 or later, `Mode.FAST._add_value_alias_("quick")` can
register a fixed value instead of using a hook. The hook keeps migration
rules inside the class. Both options lose the original spelling, and
the plain-string check belongs to the parser, not the enum constructor.

## Related Snippets

<!-- catalog:related:start -->
- [Enforce Unique Contiguous Ordered Codes with IntEnum](enforce-unique-contiguous-ordered-codes-with-intenum.md)
- [Dispatch Named Strategies with an Explicit Function Mapping](dispatch-named-strategies-with-an-explicit-function-mapping.md)

[Catalog](../../README.md) / [Python Language](README.md) / [Data model](README.md#data-model)
<!-- catalog:related:end -->
