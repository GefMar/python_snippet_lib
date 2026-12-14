---
title: "Split Byte Chunks on an Exact Multibyte Separator"
snippet_type: recipe
use_cases:
  - parsing
  - data-transformation
tags: [parsing, byte-stream]
tested_python:
  - "3.14"
dependencies: []
related:
  - decode-bounded-fixed-width-ascii-records-across-arbitrary-byte-chunks.md
  - ../testing-tooling/enumerate-every-contiguous-chunking-of-bounded-bytes-for-stream-tests.md
---

# Split Byte Chunks on an Exact Multibyte Separator

## Idea and Problem

Split a stream of byte chunks on a literal separator while preserving empty fields and partial matches across reads.

Track the length of the separator prefix that currently matches the end
of the pending field. On a mismatch, a prefix table gives the next shorter
candidate without rescanning the field. After consuming a whole separator,
reset the match length to zero because separators cannot overlap.

## When to Use

Use this when a binary export uses a fixed, nonempty byte separator
and chunk boundaries carry no meaning. The yielded fields match
`bytes.split` with an explicit separator, including a final empty field
after a trailing separator and a single empty field for empty input.

## Implementation

```python
from collections.abc import Iterable, Iterator


def split_chunks(chunks: Iterable[bytes], separator: bytes) -> Iterator[bytes]:
    if type(separator) is not bytes:
        raise TypeError("expected a byte separator")
    if not separator:
        raise ValueError("empty separator")

    fallback = [0] * len(separator)
    matched = 0
    for i in range(1, len(separator)):
        while matched and separator[i] != separator[matched]:
            matched = fallback[matched - 1]
        if separator[i] == separator[matched]:
            matched += 1
        fallback[i] = matched

    field = bytearray()
    matched = 0
    for chunk in chunks:
        if type(chunk) is not bytes:
            raise TypeError("expected byte chunks")
        for byte in chunk:
            field.append(byte)
            while matched and byte != separator[matched]:
                matched = fallback[matched - 1]
            if byte == separator[matched]:
                matched += 1
            if matched == len(separator):
                del field[-matched:]
                yield bytes(field)
                field.clear()
                matched = 0
    yield bytes(field)
```

## Example

```python
chunks = [b"a\r", b"", b"\n\r", b"\nb\r\n"]
assert list(split_chunks(iter(chunks), b"\r\n")) == [b"a", b"", b"b", b""]
assert list(split_chunks([b"ab", b"aba"], b"aba")) == [b"", b"ba"]
assert list(split_chunks([], b"--")) == [b""]
assert list(split_chunks([b"aaa", b"aab"], b"aaab")) == [b"aa", b""]
```

## Trade-offs and Limitations

Each fallback shortens a match and each new byte can extend it by at
most one. Work is linear in separator length, input bytes and chunk count.
The current field stays in memory until a match or end of input. Bound
field sizes separately for untrusted data. Prefer the built-in split on
an already materialized block; this Python loop trades throughput for
incremental consumption.

## Related Snippets

<!-- catalog:related:start -->
- [Parse Fixed-Width ASCII Records Across Chunk Boundaries](decode-bounded-fixed-width-ascii-records-across-arbitrary-byte-chunks.md)
- [Enumerate Every Contiguous Chunking of Bounded Bytes for Stream Tests](../testing-tooling/enumerate-every-contiguous-chunking-of-bounded-bytes-for-stream-tests.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Parsing](README.md#parsing)
<!-- catalog:related:end -->
