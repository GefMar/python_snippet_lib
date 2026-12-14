---
title: "Preview a Bounded Prefix and Replay a One-Shot Iterable"
snippet_type: recipe
use_cases:
  - data-transformation
  - resource-management
tags: [iterators, lookahead, itertools]
tested_python:
  - "3.14"
dependencies: []
related:
  - split-a-one-shot-iterable-before-a-matching-item.md
  - ../data-processing/preview-a-finite-stream-with-disjoint-head-and-tail-samples.md
---

# Preview a Bounded Prefix and Replay a One-Shot Iterable

## Idea and Problem

Inspect the first few items of a stream without making the next consumer skip them.

Take a prefix from one cursor with `islice`. Put those same objects back
in front of that cursor with `chain`. Chaining the original iterable
instead would duplicate the prefix when the input is a list.

## When to Use

Use the sample to choose a parser or check a few rows before handing
the entire input to a single consumer. The source can be infinite.
A zero limit reads no items. A short source yields a shorter sample.

## Implementation

```python
from collections.abc import Iterable, Iterator
from itertools import chain, islice
from sys import maxsize


def preview_and_replay[T](items: Iterable[T], limit: int) -> tuple[tuple[T, ...], Iterator[T]]:
    if type(limit) is not int:
        raise TypeError("expected an integer limit")
    if not 0 <= limit <= maxsize:
        raise ValueError("limit must fit a nonnegative index")

    cursor = iter(items)
    sample = tuple(islice(cursor, limit))
    return sample, chain(sample, cursor)
```

## Example

```python
def readings() -> Iterator[int]:
    value = 0
    while True:
        pulled.append(value)
        yield value
        value += 1


pulled: list[int] = []
sample, stream = preview_and_replay(readings(), 2)
assert sample == (0, 1) and pulled == [0, 1]
assert next(stream) == 0 and pulled == [0, 1]
assert list(islice(stream, 3)) == [1, 2, 3] and pulled == [0, 1, 2, 3]

pulled.clear()
empty, untouched = preview_and_replay(readings(), 0)
assert empty == () and pulled == []
assert next(untouched) == 0

sample, rows = preview_and_replay(["a", "b"], 3)
assert sample == ("a", "b") and list(rows) == ["a", "b"]
assert list(rows) == []
```

## Trade-offs and Limitations

The sample retains at most `limit` references, not copies. Mutations
are visible during replay. Consume only the returned iterator from
then on: advancing the original cursor would steal items from its tail.
Reading the sample can block or fail before the function returns.
Keep any underlying file open until the consumer finishes and close
it yourself, including on early exit.

## Related Snippets

<!-- catalog:related:start -->
- [Split a One-Shot Iterable Before a Matching Item](split-a-one-shot-iterable-before-a-matching-item.md)
- [Preview a Finite Stream with Disjoint Head and Tail Samples](../data-processing/preview-a-finite-stream-with-disjoint-head-and-tail-samples.md)

[Catalog](../../README.md) / [Python Language](README.md) / [Iterators](README.md#iterators)
<!-- catalog:related:end -->
