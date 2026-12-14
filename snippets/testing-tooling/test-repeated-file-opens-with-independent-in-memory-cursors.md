---
title: "Test Repeated File Opens with Independent In-Memory Cursors"
snippet_type: testing-technique
use_cases:
  - testing
  - resource-management
tags: [fixtures, file-io]
tested_python:
  - "3.14"
dependencies: []
related:
  - test-short-reads-with-a-fragmented-in-memory-stream.md
  - copy-a-test-fixture-tree-with-an-explicit-symlink-policy.md
---

# Test Repeated File Opens with Independent In-Memory Cursors

## Idea and Problem

Give each test reader its own cursor so reopening a name does not inherit the previous reader's position or closed state.

Keep the text in a mapping, not in reusable open streams. Construct a fresh
`StringIO` for every successful lookup and let the caller close it. Translate
a missing key into the exception expected by the consumer.

## When to Use

Give each call to a text opener an independent cursor so a test can overlap
reads and verify that the caller closes every stream without creating files.

## Implementation

```python
from collections import defaultdict
from collections.abc import Callable
from io import StringIO


def fixture_reader(files: dict[str, str]) -> Callable[[str], StringIO]:
    contents = dict(files)

    def open_text(name: str) -> StringIO:
        try:
            text = contents[name]
        except KeyError:
            raise FileNotFoundError(name) from None
        return StringIO(text)

    return open_text
```

## Example

```python
files = defaultdict(str, {"items": "red\nblue\n", "empty": ""})
read = fixture_reader(files)
with read("items") as first:
    assert first.readline() == "red\n"
    with read("items") as second:
        assert second.read() == "red\nblue\n"
    assert second.closed and first.read() == "blue\n"

try:
    with read("items") as existing, read("missing"):
        raise AssertionError("missing fixture opened")
except FileNotFoundError as error:
    missing = error.args

with read("empty") as empty:
    assert empty.read() == ""

assert first.closed and existing.closed and empty.closed and missing == ("missing",)
```

## Trade-offs and Limitations

The fixture takes a plain dictionary snapshot so a default factory cannot
turn a missing file into an empty one. Each stream has its
own buffer; writes are possible but are not persisted to later opens.
This does not simulate encoding, permissions, filesystem metadata or the
full signature and exceptions of `open`. Use real temporary files for
those contracts.

## Related Snippets

<!-- catalog:related:start -->
- [Test Short Reads with a Fragmented In-Memory Stream](test-short-reads-with-a-fragmented-in-memory-stream.md)
- [Copy a Test Fixture Tree with an Explicit Symlink Policy](copy-a-test-fixture-tree-with-an-explicit-symlink-policy.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Fixtures](README.md#fixtures)
<!-- catalog:related:end -->
