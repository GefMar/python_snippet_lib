---
title: "Decode Little-Endian Length-Prefixed Frames Across Pauses"
snippet_type: recipe
use_cases:
  - networking
  - parsing
  - resource-management
tags: [framing, length-prefix]
tested_python:
  - "3.14"
dependencies: []
related:
  - read-and-write-size-capped-varint-frames.md
  - ../testing-tooling/enumerate-every-contiguous-chunking-of-bounded-bytes-for-stream-tests.md
---

# Decode Little-Endian Length-Prefixed Frames Across Pauses

## Idea and Problem

Decode four-byte little-endian lengths and their payloads from arbitrary byte chunks without losing progress when the source pauses.

Each unsigned length counts only the bytes after the header. Check it before
copying any payload, even when both arrived in the same chunk. A zero length
produces a real empty frame, distinct from a pause.

## When to Use

Use this for a binary format whose transport adapter supplies bytes, reports
temporary unavailability as `None`, and ends the iterable only at EOF. Resume
the same iterator after a pause. Empty input chunks are harmless; an adapter
for a stream socket must translate an EOF read into exhaustion instead.

## Implementation

```python
from collections.abc import Iterable, Iterator


def decode_frames(chunks: Iterable[bytes | None], *, max_bytes: int) -> Iterator[bytes | None]:
    if type(max_bytes) is not int or not 0 <= max_bytes < 2**32:
        raise ValueError("max_bytes must fit an unsigned four-byte length")

    pending = bytearray()
    size = None
    for chunk in chunks:
        if chunk is None:
            yield None
            continue
        if not isinstance(chunk, bytes):
            raise TypeError("expected bytes or a pause")
        offset = 0
        while offset < len(chunk):
            target = 4 if size is None else size
            end = min(len(chunk), offset + target - len(pending))
            pending.extend(chunk[offset:end])
            offset = end
            if len(pending) < target:
                break

            if size is None:
                size = int.from_bytes(pending, "little")
                pending.clear()
                if size > max_bytes:
                    raise ValueError("frame exceeds the payload limit")
                if size:
                    continue

            frame = bytes(pending)
            pending.clear()
            size = None
            yield frame

    if size is not None:
        raise EOFError("incomplete frame payload")
    if pending:
        raise EOFError("incomplete frame header")
```

## Example

```python
chunks = [b"\x03\x00", None, b"\x00\x00a", None, b"bc" + bytes(4)]
assert list(decode_frames(chunks, max_bytes=3)) == [None, None, b"abc", b""]

for bad in (b"\x02", b"\x02\x00\x00\x00a"):
    try:
        list(decode_frames([bad], max_bytes=3))
    except EOFError:
        pass
    else:
        raise AssertionError("truncation went unnoticed")

source = iter([b"\x00\x01\x00\x00", b"untouched"])
try:
    next(decode_frames(source, max_bytes=255))
except ValueError:
    pass
else:
    raise AssertionError("accepted an oversized frame")
assert next(source) == b"untouched"
```

## Trade-offs and Limitations

The decoder copies each byte a constant number of times. It retains the current
input chunk across yields and uses additional space proportional to the largest
accepted frame plus the header. Bound the adapter's chunk sizes independently.
This is a per-frame limit, not a bound on total input or time spent waiting.
A malformed tail cannot retract frames already delivered.

## Related Snippets

<!-- catalog:related:start -->
- [Read and Write Size-Capped Varint Frames](read-and-write-size-capped-varint-frames.md)
- [Enumerate Every Contiguous Chunking of Bounded Bytes for Stream Tests](../testing-tooling/enumerate-every-contiguous-chunking-of-bounded-bytes-for-stream-tests.md)

[Catalog](../../README.md) / [Networking and Protocols](README.md) / [Framing](README.md#framing)
<!-- catalog:related:end -->
