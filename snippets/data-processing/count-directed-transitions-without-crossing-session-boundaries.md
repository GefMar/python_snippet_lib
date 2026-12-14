---
title: "Count Directed Transitions Without Crossing Session Boundaries"
snippet_type: recipe
use_cases:
  - data-transformation
  - observability
tags: [grouping-and-ranking, transitions, itertools]
tested_python:
  - "3.14"
dependencies: []
related:
  - partition-strictly-increasing-integer-timestamps-into-idle-gap-sessions.md
  - measure-time-in-a-state-within-a-half-open-window.md
---

# Count Directed Transitions Without Crossing Session Boundaries

## Idea and Problem

Count adjacent state pairs across sessions without inventing a transition from the end of one session to the start of the next.

Apply pairwise iteration inside each session and update one shared
counter. The last state of a session is never held as the predecessor
of another session's first state. Direction matters, and repeated
observations of the same state contribute self-transitions.

## When to Use

Use this to summarize navigation paths or recorded status histories
when the session boundaries are already known. Supply a stream of
lists or tuples of string labels in observation order. Empty sessions
and single observations contribute no pairs.

## Implementation

```python
from collections import Counter
from collections.abc import Iterable
from itertools import pairwise


def transition_counts(
    sessions: Iterable[list[str] | tuple[str, ...]],
) -> Counter[tuple[str, str]]:
    counts: Counter[tuple[str, str]] = Counter()
    for states in sessions:
        if not isinstance(states, (list, tuple)) or any(type(s) is not str for s in states):
            raise TypeError("expected each session to be a list or tuple of strings")
        counts.update(pairwise(states))
    return counts
```

## Example

```python
paths = [("list", "item", "item"), (), ("help",), ("item", "list", "item")]
counts = transition_counts(iter(paths))
assert counts[("list", "item")] == 2
assert counts[("item", "list")] == 1
assert counts[("item", "item")] == 1
assert counts[("item", "help")] == 0
assert counts.total() == 4
```

## Trade-offs and Limitations

The work is linear in sessions and observations for ordinary string
keys. Storage for the counter grows with distinct directed pairs,
which can be quadratic in vocabulary size. Counts reflect sampling
frequency, not elapsed time. Compress repeated states first if only
actual changes matter.

## Related Snippets

<!-- catalog:related:start -->
- [Partition Strictly Increasing Integer Timestamps into Idle-Gap Sessions](partition-strictly-increasing-integer-timestamps-into-idle-gap-sessions.md)
- [Measure Time in a State Within a Half-Open Window](measure-time-in-a-state-within-a-half-open-window.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Grouping and ranking](README.md#grouping-and-ranking)
<!-- catalog:related:end -->
