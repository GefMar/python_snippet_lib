---
title: "Merge Nested Mappings Without Mutating Inputs"
snippet_type: recipe
use_cases:
  - configuration
  - data-transformation
tags: [settings, deep-merge]
tested_python:
  - "3.14"
dependencies: []
related:
  - ../storage-databases/build-and-apply-a-deterministic-mapping-delta.md
  - ../python-language/make-a-defensive-copy-at-a-mutable-input-boundary.md
---

# Merge Nested Mappings Without Mutating Inputs

## Idea and Problem

Merge nested dictionaries without changing either input, replacing lists by default or moving the incoming items to the end.

Top-level `dict.update` replaces a nested mapping completely. A structural
merge can preserve unspecified nested keys, but it needs explicit collision
rules. By default this version recurses only when both values are mappings,
clones all mapping containers it traverses, and treats every other value as
an indivisible leaf.

With `append_lists=True`, two colliding lists follow a different rule.
Remove every item on the left that equals any item on the right, then
append the entire right list in order, including its duplicates. An empty
right list clears the field.

## When to Use

Merge acyclic settings with string keys when the same collision rule applies
at every depth. Enable the list option for ordered labels whose latest
occurrences should come last. Use a schema-aware merge when deletion markers,
list-by-key behavior, conflict detection, or different rules per field are
required.

## Implementation

```python
from collections.abc import Mapping


def _require_string_keys(mapping: Mapping[object, object]) -> None:
    if any(not isinstance(key, str) for key in mapping):
        raise TypeError("mapping keys must be strings")


def _copy_mapping_containers(value: object) -> object:
    if not isinstance(value, Mapping):
        return value
    _require_string_keys(value)
    return {key: _copy_mapping_containers(child) for key, child in value.items()}


def merge_nested_mappings(
    base: Mapping[str, object],
    override: Mapping[str, object],
    *,
    append_lists: bool = False,
) -> dict[str, object]:
    _require_string_keys(base)
    _require_string_keys(override)

    merged = {key: _copy_mapping_containers(value) for key, value in base.items()}
    for key, override_value in override.items():
        prior = base.get(key)
        if isinstance(prior, Mapping) and isinstance(override_value, Mapping):
            merged[key] = merge_nested_mappings(prior, override_value, append_lists=append_lists)
        elif append_lists and isinstance(prior, list) and isinstance(override_value, list):
            retained = (
                [item for item in prior if item not in override_value] if override_value else []
            )
            merged[key] = retained + override_value
        else:
            merged[key] = _copy_mapping_containers(override_value)
    return merged
```

## Example

```python
shared_ports = [8000, 8001]
replacement_modes = ["fast"]
base = {
    "service": {"host": "old", "ports": shared_ports},
    "mode": "safe",
    "replace": {"old": True},
}
override = {
    "service": {"host": "new"},
    "mode": {"level": 2},
    "replace": replacement_modes,
}

merged = merge_nested_mappings(base, override)
service = merged["service"]
service["host"] = "changed after merge"

assert (
    service["ports"] is shared_ports,
    merged["mode"],
    merged["replace"] is replacement_modes,
    base["service"],
    override["service"],
    merge_nested_mappings({}, {"nested": {"value": 1}}),
    merge_nested_mappings({"kept": 1}, {}),
) == (
    True,
    {"level": 2},
    True,
    {"host": "old", "ports": shared_ports},
    {"host": "new"},
    {"nested": {"value": 1}},
    {"kept": 1},
)

defaults = {"view": {"tags": ["x", "y", "x", "z"]}}
labels = ["x", "w", "x"]
changes = {"view": {"tags": labels}}
assert merge_nested_mappings(defaults, changes)["view"]["tags"] is labels
combined = merge_nested_mappings(defaults, changes, append_lists=True)
assert combined["view"]["tags"] == ["y", "z", "x", "w", "x"]
cleared = merge_nested_mappings(defaults, {"view": {"tags": []}}, append_lists=True)
assert cleared["view"]["tags"] == []
assert defaults["view"]["tags"] == ["x", "y", "x", "z"]
assert labels == ["x", "w", "x"]
```

## Trade-offs and Limitations

Mapping containers become ordinary dictionaries. The list option creates
a new outer list only when two lists collide. Other leaves and the elements
inside combined lists remain shared by reference. Equality-based filtering
supports unhashable items but can require a comparison for every pair
of elements. It treats equal values such as zero and false alike.
Tuples are still replaced. Cyclic or very deep mappings can exceed
Python's recursion limit. No key deletion or schema validation is provided.

## Related Snippets

<!-- catalog:related:start -->
- [Build and Apply a Deterministic Mapping Delta](../storage-databases/build-and-apply-a-deterministic-mapping-delta.md)
- [Make a Defensive Copy at a Mutable Input Boundary](../python-language/make-a-defensive-copy-at-a-mutable-input-boundary.md)

[Catalog](../../README.md) / [Configuration and Serialization](README.md) / [Settings](README.md#settings)
<!-- catalog:related:end -->
