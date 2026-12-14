---
title: "Render Cyclic Objects Without Recursive Repr Failures"
snippet_type: idiom
use_cases:
  - observability
tags: [data-model, repr]
tested_python:
  - "3.14"
dependencies: []
related:
  - deep-copy-related-roots-with-one-shared-object-graph.md
  - walk-a-tree-recursively-with-yield-from.md
---

# Render Cyclic Objects Without Recursive Repr Failures

## Idea and Problem

Show a cycle marker when a custom object representation follows a link back to an object it is already rendering.

Decorate the representation method with `reprlib.recursive_repr`. The
guard tracks active calls for that object in the current thread. Once the
call returns, the same object can appear in full again.

## When to Use

Produce a short diagnostic for a trusted object graph where a child can point
back to its parent. Guard `__repr__` when it formats neighboring objects
directly, without a list or dictionary to handle recursion for it.

## Implementation

```python
from reprlib import recursive_repr


class Link:
    def __init__(self, label: str) -> None:
        self.label = label
        self.next: Link | None = None

    @recursive_repr(fillvalue="<cycle>")
    def __repr__(self) -> str:
        return f"Link({self.label!r}, {self.next!r})"
```

## Example

```python
a = Link("a")
b = Link("b")
a.next = a
assert repr(a) == "Link('a', <cycle>)"

a.next = b
b.next = a
assert repr(a) == "Link('a', Link('b', <cycle>))"

b.next = None
assert repr((a, b)) == "(Link('a', Link('b', None)), Link('b', None))"
```

## Trade-offs and Limitations

The marker is diagnostic text, not a reconstruction of the original
references. This guard does not cap output length or depth: a very long
acyclic chain can still hit the recursion limit. For large graphs, render
only immediate neighbor identifiers.

## Related Snippets

<!-- catalog:related:start -->
- [Deep Copy Related Roots with One Shared Object Graph](deep-copy-related-roots-with-one-shared-object-graph.md)
- [Walk a Tree Recursively with yield from](walk-a-tree-recursively-with-yield-from.md)

[Catalog](../../README.md) / [Python Language](README.md) / [Data model](README.md#data-model)
<!-- catalog:related:end -->
