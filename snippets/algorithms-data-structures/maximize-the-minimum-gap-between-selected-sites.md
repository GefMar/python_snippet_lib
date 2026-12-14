---
title: "Maximize the Minimum Gap Between Selected Sites"
snippet_type: algorithm
use_cases:
  - resource-management
  - performance-optimization
tags: [search-and-constraints, binary-search]
tested_python:
  - "3.14"
dependencies: []
related:
  - partition-bounded-non-negative-weights-into-exactly-k-contiguous-groups-with-minimum-peak-load.md
  - select-a-maximum-cardinality-set-of-non-overlapping-half-open-integer-intervals.md
---

# Maximize the Minimum Gap Between Selected Sites

## Idea and Problem

Choose a fixed number of sites on a line so that the closest selected neighbors are as far apart as possible.

For a proposed gap, always take the earliest eligible coordinate. Each
choice is no farther right than the corresponding choice in any feasible
layout, so it leaves at least as much room for the rest. If a gap fits,
every smaller positive gap fits too. Binary search finds the largest
feasible gap, and the same scan breaks ties in lexicographic order.

## When to Use

Use this to space sampling stations along a route with a finite set of
permitted integer offsets. Duplicate offsets denote one site. Request at
least two sites and no more than the number of distinct offsets. The
result contains the optimal gap and the first increasing tuple attaining it.

## Implementation

```python
from collections.abc import Iterable


def spaced_sites(offsets: Iterable[int], count: int) -> tuple[int, tuple[int, ...]]:
    if type(count) is not int:
        raise TypeError("count must be an integer")
    sites = set()
    for offset in offsets:
        if type(offset) is not int:
            raise TypeError("offsets must be integers")
        sites.add(offset)
    if not 2 <= count <= len(sites):
        raise ValueError("need between two and the number of distinct sites")
    ordered = sorted(sites)

    def place(gap: int) -> tuple[int, ...]:
        chosen = []
        for site in ordered:
            if not chosen or site - chosen[-1] >= gap:
                chosen.append(site)
                if len(chosen) == count:
                    break
        return tuple(chosen)

    low, high = 1, (ordered[-1] - ordered[0]) // (count - 1)
    while low < high:
        mid = (low + high + 1) // 2
        if len(place(mid)) == count:
            low = mid
        else:
            high = mid - 1
    return low, place(low)
```

## Example

```python
assert spaced_sites([14, 0, 5, 6, 12, 5], 3) == (6, (0, 6, 12))
assert spaced_sites([-3, 0, 1, 4], 3) == (3, (-3, 0, 4))
assert spaced_sites(iter([8, 3, 8, 4]), 2) == (5, (3, 8))
```

## Trade-offs and Limitations

With `m` distinct sites and span `D`, sorting costs `O(m log m)` after
deduplication and the search takes `O(m log(D + 1))` integer operations.
Storage is linear in `m`. The bound on the gap divides the span by the
number of gaps, not the number of sites. The greedy proof does not cover
a loop with a wraparound gap or a two-dimensional layout.

## Related Snippets

<!-- catalog:related:start -->
- [Partition Non-Negative Weights into Exact-K Contiguous Groups by Minimum Peak Load](partition-bounded-non-negative-weights-into-exactly-k-contiguous-groups-with-minimum-peak-load.md)
- [Select a Maximum-Cardinality Set of Non-Overlapping Half-Open Integer Intervals](select-a-maximum-cardinality-set-of-non-overlapping-half-open-integer-intervals.md)

[Catalog](../../README.md) / [Algorithms and Data Structures](README.md) / [Search and constraints](README.md#search-and-constraints)
<!-- catalog:related:end -->
