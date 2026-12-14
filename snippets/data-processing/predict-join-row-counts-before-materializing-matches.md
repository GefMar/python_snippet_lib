---
title: "Predict Join Row Counts Before Materializing Matches"
snippet_type: recipe
use_cases:
  - resource-management
  - validation
tags: [joins-and-diffs, join-cardinality]
tested_python:
  - "3.14"
dependencies: []
related:
  - merge-join-bounded-sorted-records-with-duplicate-key-cartesian-matches.md
  - co-group-bounded-sorted-integer-keys-with-full-outer-coverage.md
---

# Predict Join Row Counts Before Materializing Matches

## Idea and Problem

Count the exact output rows of inner, left and full outer joins from two streams of nullable string keys.

For each shared key, multiply its occurrence counts to account for every
matching pair. Each unmatched row survives once on a preserved side.
Under ordinary SQL equality a null key never matches, even against
another null, so remove nulls before comparing the frequency tables.

## When to Use

Use this to check whether joining two extracts on a nonunique column
could exceed a row budget. Pass two finite streams containing one string
or `None` per input row, in any order. The returned triple gives inner,
left outer and full outer counts, in that order. A mapping supplies its
keys once each, not a table of precomputed frequencies.

## Implementation

```python
from collections import Counter
from collections.abc import Iterable


def join_sizes(left: Iterable[str | None], right: Iterable[str | None]) -> tuple[int, int, int]:
    a = Counter(key for key in left)
    b = Counter(key for key in right)
    left_only = a.pop(None, 0)
    right_only = b.pop(None, 0)

    inner = 0
    for key, count in a.items():
        if key in b:
            inner += count * b[key]
        else:
            left_only += count
    right_only += sum(count for key, count in b.items() if key not in a)
    return inner, inner + left_only, inner + left_only + right_only
```

## Example

```python
left = ["red", "red", "blue", None]
right = ["red", None, "red", "red", "green"]
assert join_sizes(iter(left), iter(right)) == (6, 8, 10)
assert join_sizes([None], [None]) == (0, 1, 2)
assert join_sizes([], ["x", "x"]) == (0, 0, 2)
assert join_sizes({"x": 5}, {"x": 7, "y": 2}) == (1, 1, 2)
assert join_sizes(["a"], ["A"]) == (0, 1, 2)
```

## Trade-offs and Limitations

The calculation consumes both inputs and stores one counter per side,
with expected linear work for ordinary hash keys. It does not estimate
row widths or storage overhead. The counts assume exact string equality
and no additional filters. Case-insensitive collations, null-safe
comparisons or extra join predicates can change the result.

## Related Snippets

<!-- catalog:related:start -->
- [Merge-Join Sorted Records with Duplicate-Key Cartesian Matches](merge-join-bounded-sorted-records-with-duplicate-key-cartesian-matches.md)
- [Co-Group Sorted Integer Keys with Full-Outer Coverage](co-group-bounded-sorted-integer-keys-with-full-outer-coverage.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Joins and diffs](README.md#joins-and-diffs)
<!-- catalog:related:end -->
