---
title: "Append Complete Gzip Members to a Borrowed Binary Stream"
snippet_type: recipe
use_cases:
  - resource-management
  - serialization
tags: [archives-and-checksums, gzip]
tested_python:
  - "3.14"
dependencies: []
related:
  - ../configuration-serialization/create-reproducible-gzip-bytes-with-an-explicit-zero-modification-time.md
  - ../configuration-serialization/decompress-gzip-bytes-with-an-explicit-output-limit.md
---

# Append Complete Gzip Members to a Borrowed Binary Stream

## Idea and Problem

Append a new batch of compressed bytes without recompressing earlier batches or closing the destination.

Seek to the end of the borrowed stream before opening a fresh gzip
wrapper. Exiting the wrapper writes the member trailer but leaves the
supplied stream open. The next batch can start a separate member there.

## When to Use

Use this for an empty stream or a sequence of complete gzip members.
The destination must be seekable, blocking and writable, with exclusive
access and full writes. Readers must support concatenated members.

## Implementation

```python
from gzip import GzipFile, decompress
from io import SEEK_END, BufferedIOBase, BytesIO


def append_member(destination: BufferedIOBase, data: bytes) -> None:
    destination.seek(0, SEEK_END)
    with GzipFile(filename="", mode="wb", fileobj=destination, mtime=0) as member:
        member.write(data)
```

## Example

```python
with BytesIO() as output:
    append_member(output, b"one\n")
    first = output.getvalue()
    output.seek(0)
    append_member(output, b"two\n")
    assert not output.closed
    both = output.getvalue()

assert (
    both.startswith(first)
    and decompress(first) == b"one\n"
    and decompress(both[len(first) :]) == b"two\n"
    and decompress(both) == b"one\ntwo\n"
)
```

## Trade-offs and Limitations

Each member adds a header and trailer and resets the compression history.
Some readers stop after the first member. The function leaves the cursor
at the end and does not verify earlier members or roll back partial writes.
The caller owns flushing and closing the underlying stream. Use small
trusted inputs for the in-memory decompression checks.

## Related Snippets

<!-- catalog:related:start -->
- [Create Reproducible gzip Bytes with an Explicit Zero Modification Time](../configuration-serialization/create-reproducible-gzip-bytes-with-an-explicit-zero-modification-time.md)
- [Decompress Gzip Bytes with an Explicit Output Limit](../configuration-serialization/decompress-gzip-bytes-with-an-explicit-output-limit.md)

[Catalog](../../README.md) / [Storage and Databases](README.md) / [Archives and checksums](README.md#archives-and-checksums)
<!-- catalog:related:end -->
