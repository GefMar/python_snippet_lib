---
title: "Pair Repeated Keys by Occurrence Across Two Extracts"
snippet_type: recipe
use_cases:
  - data-transformation
  - validation
tags: [joins-and-diffs, duplicate-keys]
tested_python:
  - "3.14"
dependencies: []
related:
  - predict-join-row-counts-before-materializing-matches.md
  - merge-join-bounded-sorted-records-with-duplicate-key-cartesian-matches.md
---

# Pair Repeated Keys by Occurrence Across Two Extracts

## Idea and Problem

Match the first occurrence of each key to its first counterpart, the second to its second, and so on without producing a Cartesian product.

Queue the right row indices for each key in their original order.
Every left row consumes at most one index from the front of its queue.
Mark each consumed right index so that scanning the marks at the end
reports leftovers in input order rather than grouping them by key.

## When to Use

Use this to reconcile two ordered extracts when the relative order of
repeated events within each key is meaningful. Pass lists of string keys,
one per row. The three outputs are matched index pairs in left order,
unmatched left indices and unmatched right indices. All indices start at
zero and keys compare literally.

## Implementation

```python
from collections import defaultdict, deque


def pair_occurrences(
    left: list[str], right: list[str]
) -> tuple[list[tuple[int, int]], list[int], list[int]]:
    for keys in (left, right):
        if not isinstance(keys, list) or any(type(key) is not str for key in keys):
            raise TypeError("expected lists of string keys")

    pending: defaultdict[str, deque[int]] = defaultdict(deque)
    for j, key in enumerate(right):
        pending[key].append(j)
    used = [False] * len(right)
    pairs = []
    left_only = []
    for i, key in enumerate(left):
        queue = pending.get(key)
        if queue:
            j = queue.popleft()
            used[j] = True
            pairs.append((i, j))
        else:
            left_only.append(i)
    right_only = [j for j, matched in enumerate(used) if not matched]
    return pairs, left_only, right_only
```

## Example

```python
left = ["tea", "rice", "tea", "tea"]
right = ["rice", "tea", "salt", "tea", "oil", "salt"]
pairs, left_only, right_only = pair_occurrences(left, right)
assert pairs == [(0, 1), (1, 0), (2, 3)]
assert left_only == [3]
assert right_only == [2, 4, 5]
assert pair_occurrences([], [""]) == ([], [], [0])
```

## Trade-offs and Limitations

The scan takes expected linear work for ordinary hash keys and stores
the right index queues and marks in addition to the output. A missing
occurrence in the middle of one extract can shift every later match
for that key. Use a unique event identifier instead when available,
or reconcile by timestamp if the order alone is insufficient.

## Related Snippets

<!-- catalog:related:start -->
- [Predict Join Row Counts Before Materializing Matches](predict-join-row-counts-before-materializing-matches.md)
- [Merge-Join Sorted Records with Duplicate-Key Cartesian Matches](merge-join-bounded-sorted-records-with-duplicate-key-cartesian-matches.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Joins and diffs](README.md#joins-and-diffs)
<!-- catalog:related:end -->
