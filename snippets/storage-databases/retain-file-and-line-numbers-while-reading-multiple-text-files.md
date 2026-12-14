---
title: "Retain File and Line Numbers While Reading Multiple Text Files"
snippet_type: recipe
use_cases:
  - parsing
  - resource-management
tags: [streams-and-buffers, fileinput]
tested_python:
  - "3.14"
dependencies: []
related:
  - replay-a-text-record-using-an-opaque-stream-position.md
  - read-the-last-bounded-binary-lines-with-a-read-only-mmap.md
---

# Retain File and Line Numbers While Reading Multiple Text Files

## Idea and Problem

Keep both the original file location and the cumulative line number when reading several text files in order.

Use a separate FileInput instance and collect its counters immediately
after each read. Reject an empty file list and the special dash name
before opening anything, so neither can silently select standard input.

## When to Use

Use this for small reports from an explicit ordered list of trusted UTF-8
files. Empty files add no lines. A final unterminated line belongs to its
own file even if another file follows.

## Implementation

```python
from fileinput import FileInput
from pathlib import Path
from tempfile import TemporaryDirectory


def numbered_lines(paths: list[str]) -> list[tuple[str, int, int, str]]:
    if not paths or "-" in paths:
        raise ValueError("provide explicit file paths")

    with FileInput(files=paths, encoding="utf-8") as lines:
        return [(lines.filename(), lines.filelineno(), lines.lineno(), text) for text in lines]
```

## Example

```python
with TemporaryDirectory() as folder:
    first, blank, last = (Path(folder) / name for name in ("a", "b", "c"))
    first.write_bytes(b"one\r\ntwo")
    blank.write_bytes(b"")
    last.write_bytes(b"three\n")
    rows = numbered_lines([str(first), str(blank), str(last)])

assert rows == [
    (str(first), 1, 1, "one\n"),
    (str(first), 2, 2, "two"),
    (str(last), 1, 3, "three\n"),
]
```

## Trade-offs and Limitations

Universal newline handling changes the original line endings. I/O and
decoding errors propagate. The result holds all lines in memory; for large
inputs, process each row inside the context instead. Unlike the module's
shared input helper, this instance does not depend on global file counters.

## Related Snippets

<!-- catalog:related:start -->
- [Replay a Text Record Using an Opaque Stream Position](replay-a-text-record-using-an-opaque-stream-position.md)
- [Read the Last Bounded Binary Lines with a Read-Only mmap](read-the-last-bounded-binary-lines-with-a-read-only-mmap.md)

[Catalog](../../README.md) / [Storage and Databases](README.md) / [Streams and buffers](README.md#streams-and-buffers)
<!-- catalog:related:end -->
