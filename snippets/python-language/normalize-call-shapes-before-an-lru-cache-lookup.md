---
title: "Normalize Call Shapes Before an LRU Cache Lookup"
snippet_type: idiom
use_cases:
  - caching
tags: [caching-and-weakrefs, lru-cache, functools]
tested_python:
  - "3.14"
dependencies: []
related:
  - bind-call-arguments-and-materialize-defaults-from-a-signature.md
  - bypass-an-lru-cache-with-a-per-call-predicate.md
---

# Normalize Call Shapes Before an LRU Cache Lookup

## Idea and Problem

Give equivalent calls one cache entry even when callers reorder keywords or omit default values.

A cache applied directly to a public function may see different argument
patterns before Python fills in the defaults. Let the public signature
bind the arguments, then call a private cached function in one fixed
positional order.

## When to Use

Avoid separate cache entries for equivalent positional and keyword calls to a
pure function with small, hashable inputs. Here the result is a tuple of lines
that callers can safely share.

## Implementation

```python
from functools import lru_cache
from textwrap import wrap


@lru_cache(maxsize=32)
def _lines(text: str, width: int, indent: str, /) -> tuple[str, ...]:
    return tuple(wrap(text, width, initial_indent=indent, subsequent_indent=indent))


def lines(text: str, width: int = 10, *, indent: str = "") -> tuple[str, ...]:
    return _lines(text, width, indent)
```

## Example

```python
phrase = "one two three"
first = lines(phrase)
explicit = lines(phrase, 10, indent="")
reordered = lines(indent="", width=10, text=phrase)
wider = lines(phrase, width=15)
stats = _lines.cache_info()

assert (
    first == explicit == reordered == ("one two", "three")
    and wider == ("one two three",)
    and (stats.hits, stats.misses, stats.currsize) == (2, 2, 2)
)
```

## Trade-offs and Limitations

This standardizes argument binding, not input values. All arguments that
affect the output must reach the cache key. The entry limit does not cap
retained bytes, and concurrent misses may compute a result more than once.
The example assumes a fresh cache and no other callers.

## Related Snippets

<!-- catalog:related:start -->
- [Bind Call Arguments and Materialize Defaults from a Signature](bind-call-arguments-and-materialize-defaults-from-a-signature.md)
- [Bypass an LRU Cache with a Per-Call Predicate](bypass-an-lru-cache-with-a-per-call-predicate.md)

[Catalog](../../README.md) / [Python Language](README.md) / [Caching and weak references](README.md#caching-and-weak-references)
<!-- catalog:related:end -->
