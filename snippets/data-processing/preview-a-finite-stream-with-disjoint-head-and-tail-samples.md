---
title: "Preview a Finite Stream with Disjoint Head and Tail Samples"
snippet_type: recipe
use_cases:
  - data-transformation
  - observability
tags: [streams-and-batching, sampling, itertools]
tested_python:
  - "3.14"
dependencies: []
related:
  - sample-a-stream-with-a-fixed-size-reservoir.md
  - yield-stream-items-with-bounded-neighbor-context.md
---

# Preview a Finite Stream with Disjoint Head and Tail Samples

## Idea and Problem

Keep the first and last items of a finite stream with an exact count of the items omitted between them.

Take the head first, then feed only the remaining items into a bounded
deque. This prevents a short input from appearing in both samples.
Subtract the retained tail length from the number of items seen after
the head to count the omissions.

## When to Use

Use this for a compact preview of an import or a one-shot query result.
Supply nonnegative sample sizes up to the platform index limit. The
result is a tuple of the head list, the omitted count and the tail list
in encounter order. The head has priority when the sizes overlap.

## Implementation

```python
from collections import deque
from collections.abc import Iterable
from itertools import islice
from sys import maxsize


def preview[T](items: Iterable[T], *, head: int, tail: int) -> tuple[list[T], int, list[T]]:
    if type(head) is not int or type(tail) is not int:
        raise TypeError("expected integer sample sizes")
    if not 0 <= head <= maxsize or not 0 <= tail <= maxsize:
        raise ValueError("sample sizes must fit a nonnegative index")

    source = iter(items)
    first = list(islice(source, head))
    last: deque[T] = deque(maxlen=tail)
    remaining = 0
    for item in source:
        remaining += 1
        last.append(item)
    return first, remaining - len(last), list(last)
```

## Example

```python
rows = (f"row {i}" for i in range(7))
assert preview(rows, head=2, tail=2) == (["row 0", "row 1"], 3, ["row 5", "row 6"])
assert preview(range(3), head=2, tail=2) == ([0, 1], 0, [2])
assert preview(range(3), head=0, tail=0) == ([], 3, [])
assert preview([], head=1, tail=1) == ([], 0, [])
```

## Trade-offs and Limitations

The function consumes the entire source, even with both sample sizes
set to zero. It takes linear time and retains at most the requested
number of input positions. The lists hold references, not snapshots of
mutable objects. Prefer slicing if a sequence is already available.
Use a prefix alone for an unbounded stream.

## Related Snippets

<!-- catalog:related:start -->
- [Sample a Stream with a Fixed-Size Reservoir](sample-a-stream-with-a-fixed-size-reservoir.md)
- [Yield Stream Items with Bounded Neighbor Context](yield-stream-items-with-bounded-neighbor-context.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Streams and batching](README.md#streams-and-batching)
<!-- catalog:related:end -->
