---
title: "Overlay Typed Sections Without Losing Explicit Empty Values"
snippet_type: recipe
use_cases:
  - configuration
  - data-transformation
tags: [settings, overrides]
tested_python:
  - "3.14"
dependencies: []
related:
  - resolve-bounded-configuration-layers-with-winner-provenance.md
  - merge-nested-mappings-without-mutating-inputs.md
---

# Overlay Typed Sections Without Losing Explicit Empty Values

## Idea and Problem

Apply an optional update to a typed section, inheriting missing values but replacing a supplied dictionary as a whole.

## When to Use

An explicit empty mapping should clear all labels, and `False` or `0` should
override an inherited setting. Each field has a fixed type; callers pass
already validated values.

## Implementation

```python
from collections.abc import Mapping
from dataclasses import dataclass
from types import MappingProxyType


@dataclass(frozen=True)
class Display:
    enabled: bool
    limit: int
    labels: Mapping[str, str]

    def __post_init__(self) -> None:
        object.__setattr__(self, "labels", MappingProxyType(dict(self.labels)))


@dataclass(frozen=True)
class Settings:
    display: Display


@dataclass(frozen=True)
class DisplayPatch:
    enabled: bool | None = None
    limit: int | None = None
    labels: Mapping[str, str] | None = None


def overlay(base: Settings, *, display: DisplayPatch | None = None) -> Settings:
    if display is None:
        return base
    old = base.display
    return Settings(
        Display(
            old.enabled if display.enabled is None else display.enabled,
            old.limit if display.limit is None else display.limit,
            old.labels if display.labels is None else display.labels,
        )
    )
```

## Example

```python
base = Settings(Display(True, 8, {"title": "Orders"}))
assert overlay(base) is base
cleared = overlay(base, display=DisplayPatch(False, 0, {}))
assert cleared.display.enabled is False
assert cleared.display.limit == 0 and not cleared.display.labels

labels = {"footer": "Total"}
result = overlay(base, display=DisplayPatch(labels=labels))
labels.clear()
assert result.display == Display(True, 8, {"footer": "Total"})
assert base.display.labels == {"title": "Orders"}
```

## Trade-offs and Limitations

The display copies its labels before exposing a read-only view. This shallow snapshot is sufficient for strings. Creating an updated display costs linear time in the selected label count, even if only the limit changes. Use a separate sentinel if null itself must be a possible setting.

## Related Snippets

<!-- catalog:related:start -->
- [Resolve Configuration Layers with Winner Provenance](resolve-bounded-configuration-layers-with-winner-provenance.md)
- [Merge Nested Mappings Without Mutating Inputs](merge-nested-mappings-without-mutating-inputs.md)

[Catalog](../../README.md) / [Configuration and Serialization](README.md) / [Settings](README.md#settings)
<!-- catalog:related:end -->
