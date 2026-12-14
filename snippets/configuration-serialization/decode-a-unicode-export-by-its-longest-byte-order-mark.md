---
title: "Decode a Unicode Export by Its Longest Byte Order Mark"
snippet_type: recipe
use_cases:
  - parsing
  - interoperability
tags: [text-encoding, byte-order-mark]
tested_python:
  - "3.14"
dependencies: []
related:
  - decode-one-bounded-strict-utf-8-stream-across-arbitrary-byte-chunks.md
  - round-trip-mixed-utf-8-bytes-with-surrogateescape.md
---

# Decode a Unicode Export by Its Longest Byte Order Mark

## Idea and Problem

Select a strict Unicode decoder by matching the longest permitted byte order mark first.

The little-endian UTF-32 signature starts with the entire little-endian UTF-16 signature. Checking the shorter one first can silently insert null characters into the result. Let the selected codec consume the signature exactly once.

## When to Use

Check the longest byte-order mark first for small, complete exports that
require a signature and give UTF-32 precedence. If the sender declares an
encoding separately, validate that declaration instead of guessing.

## Implementation

```python
import codecs


def decode_export(data: bytes) -> str:
    if data.startswith((codecs.BOM_UTF32_LE, codecs.BOM_UTF32_BE)):
        return data.decode("utf-32")
    if data.startswith((codecs.BOM_UTF16_LE, codecs.BOM_UTF16_BE)):
        return data.decode("utf-16")
    if data.startswith(codecs.BOM_UTF8):
        return data.decode("utf-8-sig")
    raise ValueError("missing Unicode signature")
```

## Example

```python
label = decode_export(codecs.BOM_UTF32_LE + "AB".encode("utf-32-le"))
marked = decode_export(codecs.BOM_UTF8 * 2 + b"X")
try:
    decode_export(codecs.BOM_UTF16_BE + b"\x00")
except UnicodeDecodeError:
    truncated = True
else:
    truncated = False

assert (label, marked, truncated) == ("AB", "\ufeffX", True)
```

## Trade-offs and Limitations

The longest match is a format rule, not proof of the encoding. A UTF-16LE file beginning with a null character after its signature is ambiguous. A recognized but malformed payload raises a decoding error without trying a shorter signature. Read the full prefix before applying this rule to streamed input.

## Related Snippets

<!-- catalog:related:start -->
- [Decode One Strict UTF-8 Stream Across Arbitrary Byte Chunks](decode-one-bounded-strict-utf-8-stream-across-arbitrary-byte-chunks.md)
- [Round Trip Mixed UTF-8 Bytes with surrogateescape](round-trip-mixed-utf-8-bytes-with-surrogateescape.md)

[Catalog](../../README.md) / [Configuration and Serialization](README.md) / [Text encoding](README.md#text-encoding)
<!-- catalog:related:end -->
