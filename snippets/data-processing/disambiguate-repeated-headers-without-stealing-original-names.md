---
title: "Disambiguate Repeated Headers Without Stealing Original Names"
snippet_type: recipe
use_cases:
  - data-transformation
  - interoperability
tags: [tables-and-columns, headers]
tested_python:
  - "3.14"
dependencies: []
related:
  - reject-ambiguous-dictreader-headers-and-ragged-csv-rows.md
  - rename-record-keys-simultaneously-without-collisions.md
---

# Disambiguate Repeated Headers Without Stealing Original Names

## Idea and Problem

Give duplicate column names distinct suffixes without taking a literal name that occurs later in the header.

Reserve every original name before creating any replacement. Keep the
first occurrence unchanged. Later occurrences try numeric suffixes
starting at two, skipping both reserved and generated names. Remember
where to resume for each base name so long runs of duplicates do not
restart the search.

## When to Use

Use this when importing positional columns whose duplicate labels are
legitimate and the receiving table requires unique names. Supply a list
of nonempty strings. Comparisons are literal and case-sensitive. The
output is a new list in column order. Existing suffixes are part of the
base name, not counters to interpret.

## Implementation

```python
def unique_headers(names: list[str]) -> list[str]:
    if not isinstance(names, list) or any(type(name) is not str or not name for name in names):
        raise ValueError("expected a list of nonempty text headers")

    reserved = set(names)
    next_suffix: dict[str, int] = {}
    result = []
    for name in names:
        if name not in next_suffix:
            result.append(name)
            next_suffix[name] = 2
            continue
        number = next_suffix[name]
        while (candidate := f"{name}_{number}") in reserved:
            number += 1
        reserved.add(candidate)
        next_suffix[name] = number + 1
        result.append(candidate)
    return result
```

## Example

```python
header = ["cost", "cost", "cost_2", "cost", "cost_2"]
unique = unique_headers(header)
assert unique == ["cost", "cost_3", "cost_2", "cost_4", "cost_2_2"]
assert unique_headers(unique) == unique
assert unique_headers(["A", "a", "A"]) == ["A", "a", "A_2"]
assert header[1] == "cost"
```

## Trade-offs and Limitations

The reservation pass needs the full header before any name is emitted.
Storage grows with the number and length of names. Preserve the original
list for traceability: a generated suffix is indistinguishable from a
literal one after export. If repeated names suggest a malformed schema,
reject them instead of inventing new names.

## Related Snippets

<!-- catalog:related:start -->
- [Reject Ambiguous DictReader Headers and Ragged CSV Rows](reject-ambiguous-dictreader-headers-and-ragged-csv-rows.md)
- [Rename Record Keys Simultaneously Without Collisions](rename-record-keys-simultaneously-without-collisions.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Tables and columns](README.md#tables-and-columns)
<!-- catalog:related:end -->
