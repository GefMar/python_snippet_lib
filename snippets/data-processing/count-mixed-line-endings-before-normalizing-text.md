---
title: "Count Mixed Line Endings Before Normalizing Text"
snippet_type: recipe
use_cases:
  - parsing
  - validation
tags: [text-and-unicode, newlines]
tested_python:
  - "3.14"
dependencies: []
related:
  - map-string-offsets-to-line-and-column-across-mixed-newlines.md
  - try-an-optional-text-header-without-consuming-a-mismatch.md
---

# Count Mixed Line Endings Before Normalizing Text

## Idea and Problem

Count the physical line endings in a text export without merging distinct formats during decoding.

Universal newline mode with `newline=""` recognizes all three terminators but returns them unchanged. Check the two-character ending first so its final LF is not counted twice.

## When to Use

Use this for a text import that must diagnose mixed line endings or a missing final terminator. Pass a newly opened text file with `newline=""` and a known encoding. Each line should fit in memory.

## Implementation

```python
from collections import Counter
from collections.abc import Iterable
from io import StringIO


def ending_counts(lines: Iterable[str]) -> Counter[str]:
    counts: Counter[str] = Counter()
    for line in lines:
        if line.endswith("\r\n"):
            counts["CRLF"] += 1
        elif line.endswith("\n"):
            counts["LF"] += 1
        elif line.endswith("\r"):
            counts["CR"] += 1
        else:
            counts["unterminated"] += 1
    return counts
```

## Example

```python
with StringIO("item\r\n\rsecond\nlast", newline="") as stream:
    counts = ending_counts(stream)
assert ending_counts([]) == {}
assert counts == {"CRLF": 1, "CR": 1, "LF": 1, "unterminated": 1}
```

## Trade-offs and Limitations

The function consumes complete physical lines, not arbitrary chunks or logical records such as quoted CSV rows. The default `newline=None` loses the distinction before this scan can see it. No extra empty line follows a final terminator, and empty input contributes no counts.

## Related Snippets

<!-- catalog:related:start -->
- [Map String Offsets to Line and Column Across Mixed Newlines](map-string-offsets-to-line-and-column-across-mixed-newlines.md)
- [Try an Optional Text Header Without Consuming a Mismatch](try-an-optional-text-header-without-consuming-a-mismatch.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Text and Unicode](README.md#text-and-unicode)
<!-- catalog:related:end -->
