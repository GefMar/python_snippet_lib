---
title: "Rename Record Keys Simultaneously Without Collisions"
snippet_type: recipe
use_cases:
  - data-transformation
  - validation
tags: [records-and-schemas, key-renaming]
tested_python:
  - "3.14"
dependencies: []
related:
  - reorder-positional-rows-to-match-an-exact-header.md
  - merge-three-way-bounded-flat-string-mappings-with-conflict-evidence.md
---

# Rename Record Keys Simultaneously Without Collisions

## Idea and Problem

Apply field renames using the original names so that swaps and longer cycles preserve every value.

Looking up the destination for each original name avoids feeding a newly
created name into another rule. Build a fresh dictionary and check for a
collision before every insertion, including fields that keep their names.

## When to Use

Use this to adapt one string-keyed dictionary to a different naming scheme.
Each source in the rename dictionary must exist in the record. Names are
literal strings. The result follows the record's insertion order, not the
order of the rules. Every destination must be unique in the final record.

## Implementation

```python
def rename_fields[T](record: dict[str, T], renames: dict[str, str]) -> dict[str, T]:
    if any(type(name) is not str for name in record):
        raise TypeError("record keys must be strings")
    for source, destination in renames.items():
        if type(source) is not str or type(destination) is not str:
            raise TypeError("rename keys and values must be strings")
        if source not in record:
            raise KeyError(source)

    result: dict[str, T] = {}
    for key, value in record.items():
        target = renames.get(key, key)
        if target in result:
            raise ValueError("multiple fields share a destination")
        result[target] = value
    return result
```

## Example

```python
row = {"left": 0, "right": 7, "label": None}
swapped = rename_fields(row, {"right": "left", "left": "right"})
assert list(swapped.items()) == [("right", 0), ("left", 7), ("label", None)]
assert rename_fields(row, {"left": "right", "right": "total"})["total"] == 7
try:
    rename_fields(row, {"left": "label"})
except ValueError:
    pass
else:
    raise AssertionError("an unchanged field would be overwritten")
assert row == {"left": 0, "right": 7, "label": None}
```

## Trade-offs and Limitations

The result needs space proportional to the record size and shares its
value objects with the original. The operation has expected linear cost
in the number of fields and rules under ordinary hashing. It does not
resolve nested paths. Duplicate source declarations cannot be detected
once a list of rules has been converted to a dictionary.

## Related Snippets

<!-- catalog:related:start -->
- [Reorder Positional Rows to Match an Exact Header](reorder-positional-rows-to-match-an-exact-header.md)
- [Three-Way Merge Flat String Mappings with Conflict Evidence](merge-three-way-bounded-flat-string-mappings-with-conflict-evidence.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Records and schemas](README.md#records-and-schemas)
<!-- catalog:related:end -->
