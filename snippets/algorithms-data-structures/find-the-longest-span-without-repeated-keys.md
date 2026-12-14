---
title: "Find the Longest Span Without Repeated Keys"
snippet_type: algorithm
use_cases:
  - data-transformation
  - performance-optimization
tags: [sequences-and-windows, sliding-window]
tested_python:
  - "3.14"
dependencies: []
related:
  - find-the-leftmost-shortest-unicode-window-covering-a-bounded-required-multiset.md
  - count-distinct-values-in-bounded-half-open-ranges-offline-with-a-fenwick-tree.md
---

# Find the Longest Span Without Repeated Keys

## Idea and Problem

Find the earliest longest contiguous span of distinct keys in one pass over a stream.

Record the position just after the last occurrence of each key. The next
window must start at least that far along to exclude the previous copy,
but never move its start backward: an old occurrence might already lie
outside the window. Keep the best span only on a strict length increase.

## When to Use

Use this to locate the longest stretch of requests that touch different
records. Supply finite input with stable, hashable keys. The function
returns zero-based half-open indices and uses normal dictionary equality.
An empty input produces an empty span at the origin.

## Implementation

```python
from collections.abc import Hashable, Iterable


def longest_distinct_span(keys: Iterable[Hashable]) -> tuple[int, int]:
    last_stop: dict[Hashable, int] = {}
    start = best_start = best_stop = 0
    for stop, key in enumerate(keys, start=1):
        start = max(start, last_stop.get(key, 0))
        last_stop[key] = stop
        if stop - start > best_stop - best_start:
            best_start, best_stop = start, stop
    return best_start, best_stop
```

## Example

```python
requests = ["row1", "row2", "row2", "row1", "row3"]
left, right = longest_distinct_span(iter(requests))
assert requests[left:right] == ["row2", "row1", "row3"]
assert longest_distinct_span("abca") == (0, 3)
assert longest_distinct_span([]) == (0, 0)
assert longest_distinct_span([False, 0, 1]) == (1, 3)
```

## Trade-offs and Limitations

The scan takes expected linear time for cheap, well-distributed hashes.
Memory scales with all distinct keys seen, even those no longer in the
window. Keep a separate copy of the input if you need to retrieve the
records after consuming an iterator. This is not a subsequence search:
no intervening record may be skipped.

## Related Snippets

<!-- catalog:related:start -->
- [Find the Leftmost Shortest Unicode Window Covering a Required Multiset](find-the-leftmost-shortest-unicode-window-covering-a-bounded-required-multiset.md)
- [Count Distinct Values in Half-Open Ranges Offline with a Fenwick Tree](count-distinct-values-in-bounded-half-open-ranges-offline-with-a-fenwick-tree.md)

[Catalog](../../README.md) / [Algorithms and Data Structures](README.md) / [Sequences and windows](README.md#sequences-and-windows)
<!-- catalog:related:end -->
