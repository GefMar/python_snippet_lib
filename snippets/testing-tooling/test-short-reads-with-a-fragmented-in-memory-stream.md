---
title: "Test Short Reads with a Fragmented In-Memory Stream"
snippet_type: testing-technique
use_cases:
  - testing
tags: [fixtures, fragmented-reads]
tested_python:
  - "3.14"
dependencies: []
related:
  - enumerate-every-contiguous-chunking-of-bounded-bytes-for-stream-tests.md
  - ../networking-protocols/read-and-write-size-capped-varint-frames.md
---

# Test Short Reads with a Fragmented In-Memory Stream

## Idea and Problem

Force short positive reads in a blocking stream fixture so a record reader cannot mistake partial progress for EOF.

A plain in-memory buffer often satisfies the whole request in one read.
Limit each raw transfer instead. A buffered reader can then assemble a
complete record from several raw reads; a partial record at EOF is still
an error.

## When to Use

Check that a synchronous reader assembles a complete record even when a read
returns fewer bytes than requested. The fixture exposes a real raw stream
interface so buffering, read-ahead and closure work without a mock call
sequence.

## Implementation

```python
from collections.abc import Buffer
from io import BufferedReader, RawIOBase


class FragmentedStream(RawIOBase):
    def __init__(self, data: bytes, limit: int) -> None:
        super().__init__()
        if limit < 1:
            raise ValueError("limit must be positive")
        self.data = data
        self.limit = limit
        self.offset = 0

    def readable(self) -> bool:
        return True

    def readinto(self, buffer: Buffer) -> int:
        if self.closed:
            raise ValueError("stream closed")
        with memoryview(buffer).cast("B") as target:
            count = min(len(target), self.limit, len(self.data) - self.offset)
            target[:count] = self.data[self.offset : self.offset + count]
            self.offset += count
            return count


def read_record(stream: BufferedReader) -> bytes | None:
    record = stream.read(4)
    if not record:
        return None
    if len(record) != 4:
        raise EOFError("truncated record")
    return record
```

## Example

```python
with FragmentedStream(b"abcd", 2) as raw:
    assert raw.read(4) == b"ab"
    assert raw.read(4) == b"cd"
    assert raw.read(4) == b""

with BufferedReader(FragmentedStream(b"abcdefgh", 3)) as source:
    records = read_record(source), read_record(source), read_record(source)

with BufferedReader(FragmentedStream(b"abc", 1)) as tail:
    try:
        read_record(tail)
    except EOFError as error:
        reason = str(error)
    else:
        raise AssertionError("partial record accepted")

assert records == (b"abcd", b"efgh", None) and reason == "truncated record"
```

## Trade-offs and Limitations

For a nonempty destination, zero means EOF in this blocking fixture.
A zero-length request does not test EOF. The fixture keeps all input in
memory and does not model nonblocking reads, delays or transport failures.
Read subsequent records from the same buffer because it may already hold
bytes fetched from the raw stream.

## Related Snippets

<!-- catalog:related:start -->
- [Enumerate Every Contiguous Chunking of Bounded Bytes for Stream Tests](enumerate-every-contiguous-chunking-of-bounded-bytes-for-stream-tests.md)
- [Read and Write Size-Capped Varint Frames](../networking-protocols/read-and-write-size-capped-varint-frames.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Fixtures](README.md#fixtures)
<!-- catalog:related:end -->
