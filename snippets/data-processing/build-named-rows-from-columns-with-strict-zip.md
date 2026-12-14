---
title: "Build Named Rows from Columns with Strict Zip"
snippet_type: recipe
use_cases:
  - data-transformation
  - validation
tags: [tables-and-columns, strict-zip]
tested_python:
  - "3.14"
dependencies: []
related:
  - transpose-bounded-ragged-exact-string-rows-with-none-for-missing-cells.md
  - assemble-fixed-width-feature-slots-from-bounded-named-sources.md
---

# Build Named Rows from Columns with Strict Zip

## Idea and Problem

Combine independent feature columns into named rows without silently discarding the tail of a longer column.

Zip the columns with strict length checking and materialize the result before returning it. This makes it impossible for the caller to receive the first rows of an invalid result before a length mismatch is detected.

## When to Use

Use this for finite, small columns in a named mapping. Preserve input column order in each row, and let a mismatch fail the conversion rather than supplying padding.

If only one trailing measurement column is optional, first validate the required rows. Attach measurements in order, leaving the field absent once they run out. An extra measurement must still fail.

## Implementation

```python
from collections.abc import Iterable, Mapping


def named_rows[T](columns: Mapping[str, Iterable[T]]) -> tuple[dict[str, T], ...]:
    names = tuple(columns)
    if not names:
        return ()
    aligned = zip(*(columns[name] for name in names), strict=True)
    return tuple(dict(zip(names, values, strict=True)) for values in aligned)


def attach_scores[T](
    columns: Mapping[str, Iterable[T]], scores: Iterable[int]
) -> tuple[dict[str, T | int], ...]:
    if "score" in columns:
        raise ValueError("reserved column")
    rows = named_rows(columns)
    values = iter(scores)
    output: list[dict[str, T | int]] = [dict(row) for row in rows]
    for row, score in zip(output, values, strict=False):
        if type(score) is not int:
            raise TypeError("expected an integer score")
        row["score"] = score
    missing = object()
    if next(values, missing) is not missing:
        raise ValueError("surplus score")
    return tuple(output)
```

## Example

```python
rows = named_rows({"label": iter(("small", "large")), "count": iter((2, 7))})
try:
    named_rows({"label": ["small", "extra"], "count": [2]})
except ValueError:
    mismatched_columns = True
else:
    mismatched_columns = False

assert (rows, tuple(rows[0]), named_rows({}), mismatched_columns) == (
    ({"label": "small", "count": 2}, {"label": "large", "count": 7}),
    ("label", "count"),
    (),
    True,
)

records = attach_scores({"item": ["a", "b"]}, iter([0]))
try:
    attach_scores({"item": ["a"]}, [1, 2])
except ValueError:
    extra = True
else:
    extra = False
assert records == ({"item": "a", "score": 0}, {"item": "b"}) and extra
```

## Trade-offs and Limitations

Materialization costs memory proportional to the output. A mismatch still consumes input iterators and does not undo their side effects. Do not pass the same single-pass iterator as two columns when the columns are meant to be independent. The rows copy references to values rather than deep-copying the values.

The optional column is a prefix of integer scores, not a sparse sequence. Put the required rows first in the second zip: checking the optional iterator first could silently consume a surplus value.

## Related Snippets

<!-- catalog:related:start -->
- [Transpose Ragged Exact-String Rows with None for Missing Cells](transpose-bounded-ragged-exact-string-rows-with-none-for-missing-cells.md)
- [Assemble Fixed-Width Feature Slots from Named Sources](assemble-fixed-width-feature-slots-from-bounded-named-sources.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Tables and columns](README.md#tables-and-columns)
<!-- catalog:related:end -->
