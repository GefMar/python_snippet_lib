---
title: "Patch Nested Dataclasses with Field-Level Write Rules"
snippet_type: pattern
use_cases:
  - data-transformation
  - validation
tags: [dataclasses-and-copying, nested-updates]
tested_python:
  - "3.14"
dependencies: []
related:
  - apply-partial-dataclass-updates-with-an-omitted-value-sentinel.md
  - make-a-defensive-copy-at-a-mutable-input-boundary.md
---

# Patch Nested Dataclasses with Field-Level Write Rules

## Idea and Problem

Fill missing values in nested frozen dataclasses while rejecting unauthorized replacements with the full field path.

A patch value of `None` skips that field. An empty leaf may be filled once,
but changing an existing value requires explicit permission on that leaf.
Build replacements from the inside out. A later conflict discards the
candidate rather than leaving earlier edits in the original object.

## When to Use

Apply a validated patch to a snapshot of the same model type. Here the nested
destination and its containing plan are immutable. A label and retry count may
change; a region may only be filled or repeated. A missing destination may be
supplied as a whole. Permissions do not propagate from a container to its
children.

## Implementation

```python
from dataclasses import dataclass, field, fields, replace


@dataclass(frozen=True)
class Destination:
    retries: int | None = field(default=None, metadata={"overwrite": True})
    region: str | None = None


@dataclass(frozen=True)
class Plan:
    label: str | None = field(default=None, metadata={"overwrite": True})
    destination: Destination | None = None


def patch_record[T: (Plan, Destination)](current: T, patch: T, path: tuple[str, ...] = ()) -> T:
    if type(current) not in (Plan, Destination) or type(patch) is not type(current):
        raise TypeError(f"incompatible patch at {'.'.join(path) or 'root'}")
    changes = {}
    for spec in fields(current):
        proposed = getattr(patch, spec.name)
        if proposed is None:
            continue
        old = getattr(current, spec.name)
        location = (*path, spec.name)
        if isinstance(old, Destination):
            proposed = patch_record(old, proposed, location)
        elif old is not None:
            if type(proposed) is not type(old):
                raise TypeError(f"wrong value type at {'.'.join(location)}")
            if proposed != old and spec.metadata.get("overwrite") is not True:
                raise ValueError(f"cannot replace {'.'.join(location)}")
        if old != proposed:
            changes[spec.name] = proposed
    return replace(current, **changes) if changes else current
```

## Example

```python
original = Plan("blue", Destination(3, "north"))
updated = patch_record(original, Plan("", Destination(0)))
assert updated == Plan("", Destination(0, "north"))
assert patch_record(original, Plan()) is original
assert patch_record(Destination(), Destination(region="west")).region == "west"

try:
    patch_record(original, Plan("green", Destination(4, "south")))
except ValueError as error:
    conflict = str(error)
else:
    raise AssertionError("an existing region was overwritten")
assert conflict == "cannot replace destination.region"
assert original == Plan("blue", Destination(3, "north"))
```

## Trade-offs and Limitations

This is a write policy for these models, not a validator for decoded
input. Validate incoming field types before constructing patches, especially
for fields that are currently empty. Clearing a value needs a different
omission marker. Replacement calls constructors again, so keep them free
of side effects. Frozen fields alone would not protect mutable children
from external changes.

## Related Snippets

<!-- catalog:related:start -->
- [Apply Partial Dataclass Updates with an Omitted-Value Sentinel](apply-partial-dataclass-updates-with-an-omitted-value-sentinel.md)
- [Make a Defensive Copy at a Mutable Input Boundary](make-a-defensive-copy-at-a-mutable-input-boundary.md)

[Catalog](../../README.md) / [Python Language](README.md) / [Dataclasses and copying](README.md#dataclasses-and-copying)
<!-- catalog:related:end -->
