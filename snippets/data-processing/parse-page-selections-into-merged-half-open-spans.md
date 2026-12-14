---
title: "Parse Page Selections into Merged Half-Open Spans"
snippet_type: recipe
use_cases:
  - parsing
  - validation
tags: [parsing, page-ranges]
tested_python:
  - "3.14"
dependencies: []
related:
  - report-missing-grid-tick-runs-without-enumerating-the-grid.md
  - ../algorithms-data-structures/coalesce-bounded-half-open-integer-intervals-under-an-explicit-adjacency-policy.md
---

# Parse Page Selections into Merged Half-Open Spans

## Idea and Problem

Translate one-based page numbers and inclusive ranges into sorted, disjoint slices without expanding every selected page.

Subtract one from the first page number, but keep the last page number
as the exclusive stop. Sort the resulting intervals and merge overlapping
or touching spans. Duplicated and reordered selections then describe the
same set of pages.

## When to Use

Use this when a document reader accepts zero-based slices and each
selected page should appear once in document order. The input is a
comma-separated list such as `4,1-2,7`, at most 4096 characters long.
Numbers use ASCII digits without leading zeros. Spaces, open ranges
and descending ranges are not accepted. The document may have from
one to 999999999 pages.

## Implementation

```python
import re


def page_spans(selection: str, page_count: int) -> list[tuple[int, int]]:
    if type(selection) is not str or type(page_count) is not int:
        raise TypeError("expected a selection string and an integer page count")
    if not 1 <= page_count <= 999_999_999 or not 1 <= len(selection) <= 4096:
        raise ValueError("unsupported page count or selection length")

    spans = []
    for token in selection.split(","):
        match = re.fullmatch(r"([1-9][0-9]{0,8})(?:-([1-9][0-9]{0,8}))?", token)
        if not match:
            raise ValueError("invalid page selection")
        first = int(match[1])
        last = int(match[2]) if match[2] is not None else first
        if not first <= last <= page_count:
            raise ValueError("descending or out-of-bounds page range")
        spans.append((first - 1, last))

    merged: list[tuple[int, int]] = []
    for start, stop in sorted(spans):
        if merged and start <= merged[-1][1]:
            left, right = merged[-1]
            merged[-1] = (left, max(right, stop))
        else:
            merged.append((start, stop))
    return merged
```

## Example

```python
spans = page_spans("8,2-4,1,3-5,8,7", 8)
assert spans == [(0, 5), (6, 8)]
pages = list("ABCDEFGH")
assert [pages[i:j] for i, j in spans] == [list("ABCDE"), list("GH")]
assert page_spans("1-999999999", 999999999) == [(0, 999999999)]
```

## Trade-offs and Limitations

For `m` tokens, sorting takes up to `O(m log m)` comparisons and the
interval lists use linear space in the token count. A single range
costs the same number of intervals whether it contains one page or
millions. Do not merge when repeated page requests mean extra copies
or when the user explicitly controls output order.

## Related Snippets

<!-- catalog:related:start -->
- [Report Missing Grid-Tick Runs Without Enumerating the Grid](report-missing-grid-tick-runs-without-enumerating-the-grid.md)
- [Coalesce Half-Open Integer Intervals Under an Explicit Adjacency Policy](../algorithms-data-structures/coalesce-bounded-half-open-integer-intervals-under-an-explicit-adjacency-policy.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Parsing](README.md#parsing)
<!-- catalog:related:end -->
