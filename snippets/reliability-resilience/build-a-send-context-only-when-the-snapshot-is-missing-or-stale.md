---
title: "Build a Send Context Only When the Snapshot Is Missing or Stale"
snippet_type: recipe
use_cases:
  - caching
  - lifecycle-management
tags: [caching-and-fallbacks, freshness]
tested_python:
  - "3.14"
dependencies: []
related:
  - ../storage-databases/decide-whether-to-restore-a-versioned-snapshot.md
  - ../python-language/invalidate-a-cached-property-when-replacing-its-source-data.md
---

# Build a Send Context Only When the Snapshot Is Missing or Stale

## Idea and Problem

Build a send context on first use or when its input revision changes, and reuse even an empty context on a cache hit.

Keep the revision and the completed context in a single snapshot. A missing
snapshot cannot match any revision, including zero. A failed build never
publishes the new revision alongside old data.

## When to Use

Use this for one logical message whose string-valued delivery fields are
expensive to derive. The caller supplies the current revision and a builder
that reads that exact version. Change the revision whenever any input to the
fields changes. Keep separate snapshots for unrelated messages.

## Implementation

```python
from collections.abc import Callable, Mapping
from dataclasses import dataclass
from types import MappingProxyType


def _check_revision(revision: int) -> None:
    if type(revision) is not int or revision < 0:
        raise ValueError("revision must be a nonnegative integer")


@dataclass(frozen=True, slots=True)
class SendSnapshot:
    revision: int
    context: Mapping[str, str]

    def __post_init__(self) -> None:
        _check_revision(self.revision)
        if not isinstance(self.context, Mapping):
            raise TypeError("context must be a mapping")
        fields = dict(self.context)
        if any(type(k) is not str or type(v) is not str for k, v in fields.items()):
            raise TypeError("context keys and values must be strings")
        object.__setattr__(self, "context", MappingProxyType(fields))


def prepare_send(
    snapshot: SendSnapshot | None,
    revision: int,
    build: Callable[[int], Mapping[str, str]],
) -> SendSnapshot:
    _check_revision(revision)
    if snapshot is not None and snapshot.revision == revision:
        return snapshot
    return SendSnapshot(revision, build(revision))
```

## Example

```python
calls = []
fields = {"format": "short"}


def build(revision: int) -> dict[str, str]:
    calls.append(revision)
    if revision == 0:
        return {}
    if revision == 2:
        raise LookupError("version unavailable")
    return fields


snapshot = prepare_send(None, 0, build)
assert snapshot.context == {}
assert prepare_send(snapshot, 0, build) is snapshot
snapshot = prepare_send(snapshot, 1, build)
fields["format"] = "long"
assert snapshot.context == {"format": "short"}

try:
    snapshot = prepare_send(snapshot, 2, build)
except LookupError:
    pass
else:
    raise AssertionError("an unavailable revision must not be sent")
assert snapshot.revision == 1 and calls == [0, 1, 2]
```

## Trade-offs and Limitations

Assign the result only on success. A failure propagates; do not send the old
snapshot as a fallback for the new revision. Copying the fields before exposing
a read-only view isolates the snapshot from later changes to the builder's
dictionary. The copy is shallow, which suffices for strings.

A different revision always triggers a build, even if it is older. This helper
does not order events, coordinate concurrent callers or send anything. Reusing
a context does not prevent duplicate delivery.

## Related Snippets

<!-- catalog:related:start -->
- [Decide Whether to Restore a Versioned Snapshot](../storage-databases/decide-whether-to-restore-a-versioned-snapshot.md)
- [Invalidate a Cached Property When Replacing Its Source Data](../python-language/invalidate-a-cached-property-when-replacing-its-source-data.md)

[Catalog](../../README.md) / [Reliability and Resilience](README.md) / [Caching and fallbacks](README.md#caching-and-fallbacks)
<!-- catalog:related:end -->
