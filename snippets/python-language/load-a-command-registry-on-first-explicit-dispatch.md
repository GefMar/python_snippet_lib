---
title: "Load a Command Registry on First Explicit Dispatch"
snippet_type: pattern
use_cases:
  - configuration
  - resource-management
tags: [function-dispatch, lazy-loading]
tested_python:
  - "3.14"
dependencies: []
related:
  - dispatch-named-strategies-with-an-explicit-function-mapping.md
  - ../testing-tooling/inspect-bounded-named-class-attributes-without-invoking-descriptors.md
---

# Load a Command Registry on First Explicit Dispatch

## Idea and Problem

Defer command discovery until someone actually requests a command, without triggering a load during attribute inspection.

Keep commands in a mapping, not in the object's attribute namespace.
Only `run` calls the loader. Use `None` for an uninitialized registry
so that an empty mapping still counts as a successful load.

## When to Use

Defer discovery in a single-threaded tool that may exit after printing help
without running a command. Supply a trusted loader that returns a finite
mapping of names to text transformations. Normal attribute lookup still raises
`AttributeError` for missing attributes. An unknown command passed to `run`
raises `UnknownCommand` instead.

## Implementation

```python
from collections.abc import Callable, Mapping

type Command = Callable[[str], str]


class UnknownCommand(LookupError):
    pass


class Commands:
    def __init__(self, load: Callable[[], Mapping[str, Command]]) -> None:
        self._load = load
        self._commands: dict[str, Command] | None = None

    def run(self, name: str, text: str) -> str:
        if not isinstance(name, str) or not name:
            raise ValueError("expected a nonempty command name")
        if self._commands is None:
            loaded = self._load()
            if not isinstance(loaded, Mapping):
                raise TypeError("expected a command mapping")
            snapshot = dict(loaded)
            for key, command in snapshot.items():
                if not isinstance(key, str) or not key or not callable(command):
                    raise ValueError("invalid command registration")
            self._commands = snapshot

        try:
            command = self._commands[name]
        except KeyError:
            raise UnknownCommand(name) from None
        return command(text)
```

## Example

```python
loads: list[str] = []
available = {"trim": str.strip}


def discover() -> dict[str, Command]:
    loads.append("loaded")
    return available


commands = Commands(discover)
assert not hasattr(commands, "trim")
try:
    _ = commands.missing
except AttributeError:
    pass
else:
    raise AssertionError("unknown attributes must stay absent")
assert loads == []

assert commands.run("trim", "  title ") == "title"
available.clear()
assert commands.run("trim", " other ") == "other"
assert loads == ["loaded"] and not hasattr(commands, "trim")

empty = Commands(discover)
for name in ("trim", "wrap"):
    try:
        empty.run(name, "text")
    except UnknownCommand as error:
        assert error.args == (name,)
    else:
        raise AssertionError("the new registry should be empty")

assert loads == ["loaded", "loaded"]
```

## Trade-offs and Limitations

The first valid dispatch pays the discovery cost even for a missing
name. If loading or validation fails, the next call tries again.
After a successful load, the shallow snapshot stays fixed for that
instance. Handler exceptions, including `KeyError`, escape unchanged.
Callable checks cannot verify signatures. The loader must not reenter
`run`; concurrent first calls would need synchronization.

## Related Snippets

<!-- catalog:related:start -->
- [Dispatch Named Strategies with an Explicit Function Mapping](dispatch-named-strategies-with-an-explicit-function-mapping.md)
- [Inspect Named Class Attributes Without Invoking Descriptors](../testing-tooling/inspect-bounded-named-class-attributes-without-invoking-descriptors.md)

[Catalog](../../README.md) / [Python Language](README.md) / [Function dispatch](README.md#function-dispatch)
<!-- catalog:related:end -->
