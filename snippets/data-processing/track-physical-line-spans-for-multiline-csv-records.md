---
title: "Track Physical Line Spans for Multiline CSV Records"
snippet_type: recipe
use_cases:
  - parsing
  - validation
tags: [csv, multiline-fields]
tested_python:
  - "3.14"
dependencies: []
related:
  - decode-strict-csv-records-across-arbitrary-text-chunks.md
  - validate-parsed-csv-rows-with-bounded-structured-problems.md
---

# Track Physical Line Spans for Multiline CSV Records

## Idea and Problem

Locate the first and last physical lines of each CSV record even when a quoted field contains newlines.

The reader counts source lines consumed, not records returned. The line after the previous record is the next start. Read the counter again after parsing a record to obtain its inclusive end.

## When to Use

Use this for diagnostics on a text file opened with `newline=""` and positioned at the beginning. Keep the stream open while iterating. Each input item must be one physical line, including its original terminator if present.

## Implementation

```python
import csv
from collections.abc import Iterable, Iterator
from io import StringIO


def located_rows(lines: Iterable[str]) -> Iterator[tuple[int, int, list[str]]]:
    reader = csv.reader(lines, strict=True)
    start = 1
    for row in reader:
        yield start, reader.line_num, row
        start = reader.line_num + 1
```

## Example

```python
with StringIO('id,note\r\n1,"red\r\nblue"\r\n\r\n2,green', newline="") as stream:
    rows = list(located_rows(stream))

assert rows == [
    (1, 1, ["id", "note"]),
    (2, 3, ["1", "red\r\nblue"]),
    (4, 4, []),
    (5, 5, ["2", "green"]),
]
```

## Trade-offs and Limitations

The header is an ordinary record. Blank lines outside quotes become empty rows; filter them after recording the spans. Positions are relative to the supplied input, not byte offsets. Malformed quoting can raise `csv.Error` after earlier records have already been yielded. The method does not check row widths or types.

## Related Snippets

<!-- catalog:related:start -->
- [Decode Strict CSV Records Across Arbitrary Text Chunks](decode-strict-csv-records-across-arbitrary-text-chunks.md)
- [Validate CSV Rows and Limit the Number of Reported Errors](validate-parsed-csv-rows-with-bounded-structured-problems.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [CSV](README.md#csv)
<!-- catalog:related:end -->
