---
title: "Flag Keys Seen in the Previous N Records"
snippet_type: recipe
use_cases:
  - data-transformation
  - validation
tags: [intervals-and-windows, sliding-window]
tested_python:
  - "3.14"
dependencies: []
related:
  - count-distinct-active-keys-in-a-trailing-event-window.md
  - pair-repeated-keys-by-occurrence-across-two-extracts.md
---

# Flag Keys Seen in the Previous N Records

## Idea and Problem

Flag each record whose key appeared among the previous N input records, even when the previous occurrence was itself flagged.

A queue preserves arrival order while a counter records how many copies
of each key are still in the queue. Check membership before admitting
the new key. When an old copy expires, remove the key from the counter
only if no more copies remain.

## When to Use

Use this to annotate nearby repetitions in an ordered stream of string
keys. Supply a nonnegative integer lookback measured in records, not
distinct keys or seconds. Each input produces one boolean. A zero
lookback always produces false.

## Implementation

```python
from collections import Counter, deque
from collections.abc import Iterable, Iterator


def recent_repeats(keys: Iterable[str], lookback: int) -> Iterator[bool]:
    if type(lookback) is not int:
        raise TypeError("expected an integer lookback")
    if lookback < 0:
        raise ValueError("lookback must be nonnegative")
    history: deque[str] = deque()
    counts: Counter[str] = Counter()
    for key in keys:
        if type(key) is not str:
            raise TypeError("expected string keys")
        repeated = key in counts
        history.append(key)
        counts[key] += 1
        if len(history) > lookback:
            expired = history.popleft()
            counts[expired] -= 1
            if counts[expired] == 0:
                del counts[expired]
        yield repeated
```

## Example

```python
keys = ["a", "a", "b", "a", "c", "d", "a"]
flags = list(recent_repeats(iter(keys), 2))
assert flags == [False, True, False, True, False, False, False]
assert list(recent_repeats(["a", "a"], 0)) == [False, False]
assert list(recent_repeats(["", "x", ""], 2)) == [False, False, True]
```

## Trade-offs and Limitations

The generator stores up to the requested history length between yields,
plus counts for its distinct keys. Each record requires expected constant
work for ordinary short keys. This policy differs from suppressing repeats
relative to the last accepted record: a long run of the same key keeps
refreshing its own history even if a downstream filter drops flagged rows.

## Related Snippets

<!-- catalog:related:start -->
- [Count Distinct Active Keys in a Trailing Event Window](count-distinct-active-keys-in-a-trailing-event-window.md)
- [Pair Repeated Keys by Occurrence Across Two Extracts](pair-repeated-keys-by-occurrence-across-two-extracts.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Intervals and windows](README.md#intervals-and-windows)
<!-- catalog:related:end -->
