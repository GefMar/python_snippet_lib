---
title: "Read from a Borrowed File Descriptor Without Closing or Reading Ahead"
snippet_type: recipe
use_cases:
  - resource-management
  - parsing
tags: [streams-and-buffers, file-descriptors]
tested_python:
  - "3.14"
dependencies: []
related:
  - read-an-exact-posix-byte-range-with-os-pread-without-moving-the-file-descriptor-offset.md
  - ../python-language/keep-stream-ownership-when-accepting-a-path-or-an-open-text-stream.md
---

# Read from a Borrowed File Descriptor Without Closing or Reading Ahead

## Idea and Problem

Consume one record tag from a borrowed file descriptor and leave the next byte for its owner.

Wrapping a descriptor in an ordinary buffered reader can advance the
underlying offset past the byte the caller asked for. Disable buffering to
avoid read-ahead, and use `closefd=False` so exiting the wrapper leaves
the descriptor open.

## When to Use

Use this to adapt a descriptor for an existing stream-based parser
when a caller lends exclusive access to a readable, blocking
regular file descriptor in binary mode. The shared offset should advance
by the bytes consumed. The caller must not have pending buffered data.

## Implementation

```python
from io import FileIO
from tempfile import TemporaryFile


def parse_tag(reader: FileIO) -> bytes:
    tag = reader.read(1)
    if not tag:
        raise EOFError("missing tag")
    if tag not in (b"A", b"B"):
        raise ValueError("unknown tag")
    return tag


def read_tag(fd: int) -> bytes:
    with open(fd, "rb", buffering=0, closefd=False) as reader:
        return parse_tag(reader)
```

## Example

```python
with TemporaryFile(mode="w+b", buffering=0) as owner:
    owner.write(b"A1?2")
    owner.seek(0)
    tag = read_tag(owner.fileno())
    after_tag = owner.tell()
    first = owner.read(1)
    try:
        read_tag(owner.fileno())
    except ValueError as error:
        assert str(error) == "unknown tag"
    else:
        raise AssertionError("invalid tag accepted")
    after_error = owner.tell()
    second = owner.read(1)

assert (tag, after_tag, first, after_error, second) == (b"A", 1, b"1", 3, b"2")
```

## Trade-offs and Limitations

A rejected tag is consumed; closing the wrapper does not roll back the
offset. The owner must close the descriptor and prevent competing reads.
Use a caller-supplied stream for repeated reads, or `os.read` for direct
descriptor access. Where supported, `os.pread` reads at a specified
offset without advancing the shared file position.

## Related Snippets

<!-- catalog:related:start -->
- [Read an Exact POSIX Byte Range with os.pread Without Moving the File Descriptor Offset](read-an-exact-posix-byte-range-with-os-pread-without-moving-the-file-descriptor-offset.md)
- [Keep Stream Ownership When Accepting a Path or an Open Text Stream](../python-language/keep-stream-ownership-when-accepting-a-path-or-an-open-text-stream.md)

[Catalog](../../README.md) / [Storage and Databases](README.md) / [Streams and buffers](README.md#streams-and-buffers)
<!-- catalog:related:end -->
