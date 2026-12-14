---
title: "Split CSV into Standalone Parts by Exact UTF-8 Size"
snippet_type: recipe
use_cases:
  - data-transformation
  - serialization
tags: [csv, byte-budget]
tested_python:
  - "3.14"
dependencies: []
related:
  - batch-items-by-estimated-byte-size.md
  - track-physical-line-spans-for-multiline-csv-records.md
---

# Split CSV into Standalone Parts by Exact UTF-8 Size

## Idea and Problem

Split a table into independently readable CSV files that each fit a byte limit including the repeated header.

Serialize each record before deciding where to split. Counting characters misses UTF-8 expansion, doubled quotes and the CRLF terminator. Splitting on physical lines can break a quoted field.

## When to Use

Use this for ordered exports with a hard file size limit. Supply a nonempty header and rows of the same width, all tuples of strings. Keep individual records small enough to encode in memory.

## Implementation

```python
import csv
from collections.abc import Iterable, Iterator
from io import StringIO


def csv_parts(
    header: tuple[str, ...], rows: Iterable[tuple[str, ...]], limit: int
) -> Iterator[bytes]:
    if type(limit) is not int or limit <= 0 or not header:
        raise ValueError("need a positive byte limit and a header")

    def encode(row: tuple[str, ...]) -> bytes:
        if not isinstance(row, tuple):
            raise TypeError("expected a tuple of cells")
        if len(row) != len(header) or not all(isinstance(cell, str) for cell in row):
            raise ValueError("expected one string per column")
        text = StringIO(newline="")
        csv.writer(text, lineterminator="\r\n").writerow(row)
        return text.getvalue().encode("utf-8")

    prefix = encode(header)
    if len(prefix) > limit:
        raise ValueError("header exceeds limit")
    part = bytearray(prefix)
    for row in rows:
        record = encode(row)
        if len(prefix) + len(record) > limit:
            raise ValueError("record cannot fit with header")
        if len(part) + len(record) > limit:
            yield bytes(part)
            part = bytearray(prefix)
        part.extend(record)
    if len(part) > len(prefix):
        yield bytes(part)
```

## Example

```python
header = ("id", "note")
rows = [("1", 'x,"y"'), ("2", "a\nb"), ("3", "\u2603")]
parts = list(csv_parts(header, rows, 22))
decoded = [list(csv.reader(StringIO(p.decode(), newline=""))) for p in parts]
assert all(table[0] == list(header) for table in decoded)
assert [tuple(row) for table in decoded for row in table[1:]] == rows
assert [len(p) for p in parts] == [22, 18, 16]
```

## Trade-offs and Limitations

Empty input produces no files. The ceiling applies to uncompressed UTF-8 bytes without a byte order mark. The current record and copies of a part also consume memory. An invalid or oversized row raises before flushing the pending part; already yielded parts cannot be recalled.

## Related Snippets

<!-- catalog:related:start -->
- [Batch Items by Estimated Byte Size](batch-items-by-estimated-byte-size.md)
- [Track Physical Line Spans for Multiline CSV Records](track-physical-line-spans-for-multiline-csv-records.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [CSV](README.md#csv)
<!-- catalog:related:end -->
