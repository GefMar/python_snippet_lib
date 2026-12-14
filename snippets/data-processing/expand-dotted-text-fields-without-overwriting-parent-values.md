---
title: "Expand Dotted Text Fields Without Overwriting Parent Values"
snippet_type: recipe
use_cases:
  - data-transformation
  - validation
tags: [records-and-schemas, dotted-paths]
tested_python:
  - "3.14"
dependencies: []
related:
  - project-nested-records-with-explicit-field-paths.md
  - ../configuration-serialization/get-nested-values-with-a-validated-dot-path.md
---

# Expand Dotted Text Fields Without Overwriting Parent Values

## Idea and Problem

Turn dotted field names into a nested dictionary without letting a value silently replace a subtree or vice versa.

Only dictionaries can be branches and only strings can be leaves. Create
each missing branch as the path is traversed, reject an existing leaf in
the middle, and require the final name to be unused. Neither the order of
the fields nor equal values can hide a conflict.

## When to Use

Use this when importing a list of text field pairs from a flat table.
Each dot separates literal keys. Empty or whitespace-only segments are
invalid; other whitespace is preserved. Empty values are allowed. Keep
the pairs as a list of tuples so that repeated field names are detectable.

## Implementation

```python
def expand_fields(fields: list[tuple[str, str]]) -> dict[str, object]:
    if not isinstance(fields, list):
        raise TypeError("expected a list of field pairs")
    root: dict[str, object] = {}
    for pair in fields:
        if not isinstance(pair, tuple) or len(pair) != 2:
            raise TypeError("expected a path and value tuple")
        path, value = pair
        if type(path) is not str or type(value) is not str:
            raise TypeError("paths and values must be strings")
        parts = path.split(".")
        if any(not part.strip() for part in parts):
            raise ValueError("blank path segment")

        node = root
        for key in parts[:-1]:
            child = node.setdefault(key, {})
            if not isinstance(child, dict):
                raise ValueError("a parent already has a value")
            node = child
        leaf = parts[-1]
        if leaf in node:
            raise ValueError("duplicate or occupied field")
        node[leaf] = value
    return root
```

## Example

```python
fields = [("item.name", "tea"), ("item.size", ""), ("count", "0")]
assert expand_fields(fields) == {"item": {"name": "tea", "size": ""}, "count": "0"}

parent = ("item", "tea")
child = ("item.size", "small")
rejected = 0
for bad in ([parent, child], [child, parent], [child, child], [("a..b", "x")]):
    try:
        expand_fields(bad)
    except ValueError:
        rejected += 1
assert rejected == 4
```

## Trade-offs and Limitations

The result is a new tree, so failure leaves the input untouched. Work
scales with the total path length for ordinary dictionary keys. There
is no escape for a literal dot, and numeric segments remain dictionary
keys rather than list indices. Prefer explicit tuples of keys if names
can contain dots.

## Related Snippets

<!-- catalog:related:start -->
- [Project Nested Records with Explicit Field Paths](project-nested-records-with-explicit-field-paths.md)
- [Get Nested Values with a Validated Dot Path](../configuration-serialization/get-nested-values-with-a-validated-dot-path.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Records and schemas](README.md#records-and-schemas)
<!-- catalog:related:end -->
