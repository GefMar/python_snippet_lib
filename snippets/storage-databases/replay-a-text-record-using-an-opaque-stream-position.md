---
title: "Replay a Text Record Using an Opaque Stream Position"
snippet_type: recipe
use_cases:
  - parsing
  - resource-management
tags: [streams-and-buffers, seek]
tested_python:
  - "3.14"
dependencies: []
related:
  - ../python-language/keep-stream-ownership-when-accepting-a-path-or-an-open-text-stream.md
  - read-from-a-borrowed-file-descriptor-without-closing-or-reading-ahead.md
---

# Replay a Text Record Using an Opaque Stream Position

## Idea and Problem

Preview the next line without consuming it even when the text stream translates newlines or decodes multibyte characters.

Save the text stream's position before reading and pass it back unchanged
to the same stream. The position can encode decoder state. Subtracting
the character count from a byte offset cannot reliably reconstruct it.

## When to Use

Use this to choose a parser by inspecting one line of a stable, seekable
text stream with reasonably sized records. Use `readline()` consistently;
iteration with `next()` can disable position reporting on a text wrapper.

## Implementation

```python
from io import BytesIO, TextIOWrapper


def peek_line(stream: TextIOWrapper) -> str:
    position = stream.tell()
    try:
        return stream.readline()
    finally:
        stream.seek(position)
```

## Example

```python
raw = "caf\u00e9\r\n\u2603\r\n\r\ntail".encode("utf-8")
with TextIOWrapper(BytesIO(raw), encoding="utf-8", newline=None) as text:
    assert text.readline() == "caf\u00e9\n"
    preview = peek_line(text)
    replayed = text.readline()
    assert peek_line(text) == text.readline() == "\n"
    assert peek_line(text) == text.readline() == "tail"
    end = peek_line(text)
    after_end = text.readline()

assert preview == replayed == "\u2603\n" and end == after_end == ""
```

## Trade-offs and Limitations

The empty string indicates EOF, not a blank line. The caller still owns
the stream. Do not mix underlying binary reads with text operations or
reuse a position after editing the file. A failed seek can mask a read
error. For pipes, retain the previewed line explicitly instead.

## Related Snippets

<!-- catalog:related:start -->
- [Keep Stream Ownership When Accepting a Path or an Open Text Stream](../python-language/keep-stream-ownership-when-accepting-a-path-or-an-open-text-stream.md)
- [Read from a Borrowed File Descriptor Without Closing or Reading Ahead](read-from-a-borrowed-file-descriptor-without-closing-or-reading-ahead.md)

[Catalog](../../README.md) / [Storage and Databases](README.md) / [Streams and buffers](README.md#streams-and-buffers)
<!-- catalog:related:end -->
