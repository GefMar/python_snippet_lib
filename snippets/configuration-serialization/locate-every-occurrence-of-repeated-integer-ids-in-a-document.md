---
title: "Locate Every Occurrence of Repeated Integer IDs in a Document"
snippet_type: recipe
use_cases:
  - validation
  - data-transformation
tags: [identifiers-and-versions, indexing]
tested_python:
  - "3.14"
dependencies: []
related:
  - resolve-a-bounded-plain-json-pointer.md
  - parse-bounded-utf-8-json-without-duplicate-object-names-or-non-finite-numbers.md
---

# Locate Every Occurrence of Repeated Integer IDs in a Document

## Idea and Problem

Report all paths that share the same identifier value, including the first occurrence and any occurrences inside arrays.

A parser can reject repeated object keys and still accept the same ID in two separate objects. Keep a list of locations per integer, then discard singleton groups once the whole tree has been visited.

## When to Use

Scan a small, acyclic decoded document with string keys only when every ID
belongs to one namespace. Paths are tuples of object keys and zero-based list
indices. Only fields named `id` are checked.

## Implementation

```python
from collections import defaultdict

type Location = tuple[str | int, ...]


def repeated_ids(document: object) -> dict[int, list[Location]]:
    places: defaultdict[int, list[Location]] = defaultdict(list)
    pending: list[tuple[Location, object]] = [((), document)]
    while pending:
        path, node = pending.pop()
        if path and path[-1] == "id":
            if type(node) is not int:
                raise ValueError(f"expected integer ID at {path!r}")
            places[node].append(path)
        elif isinstance(node, dict):
            pending.extend(((*path, key), value) for key, value in reversed(node.items()))
        elif isinstance(node, list):
            pending.extend(((*path, i), node[i]) for i in reversed(range(len(node))))
    return {key: locations for key, locations in places.items() if len(locations) > 1}
```

## Example

```python
items = {"north": [{"id": 0}, {"id": 4}], "south": {"0": {"id": 0}}, "id": 0}
conflicts = repeated_ids(items)
try:
    repeated_ids([{"id": True}])
except ValueError as exc:
    assert "(0, 'id')" in str(exc)
else:
    raise AssertionError("boolean accepted as an ID")
assert conflicts == {0: [("north", 0, "id"), ("south", "0", "id"), ("id",)]}
```

## Trade-offs and Limitations

The stack preserves encounter order by pushing siblings in reverse. Invalid IDs stop the scan; booleans are not IDs. The index stores paths even for unique values until the final filter, and copying long paths costs time and memory. Separate the namespaces first if different sections may legitimately reuse IDs.

## Related Snippets

<!-- catalog:related:start -->
- [Resolve a Plain JSON Pointer](resolve-a-bounded-plain-json-pointer.md)
- [Parse UTF-8 JSON Without Duplicate Object Names or Non-Finite Numbers](parse-bounded-utf-8-json-without-duplicate-object-names-or-non-finite-numbers.md)

[Catalog](../../README.md) / [Configuration and Serialization](README.md) / [Identifiers and versions](README.md#identifiers-and-versions)
<!-- catalog:related:end -->
