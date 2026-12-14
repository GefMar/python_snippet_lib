---
title: "Encode Nullable Labels with Stable First-Seen Codes"
snippet_type: recipe
use_cases:
  - data-transformation
  - serialization
tags: [tables-and-columns, categorical-encoding]
tested_python:
  - "3.14"
dependencies: []
related:
  - report-unicode-nfc-collisions-before-importing-keys.md
  - align-uneven-nullable-columns-without-losing-the-presence-bit.md
---

# Encode Nullable Labels with Stable First-Seen Codes

## Idea and Problem

Encode repeated text labels as dense integer codes while keeping missing values separate from the vocabulary.

Assign the next index only when a label first appears. A dictionary
preserves insertion order, so its keys in iteration order form the
decoding table. Keep `None` in the output instead of assigning it a
code that could collide with a real label.

## When to Use

Use this to prepare a categorical column for a table format with a
separate dictionary. Pass a finite ordered stream of strings and
`None`, not a single string, mapping or set. Labels compare exactly:
an empty string is a category and letter case matters. The result is
`(vocabulary, codes)` with zero-based codes.

## Implementation

```python
from collections.abc import Iterable, Mapping, Set


def encode_labels(labels: Iterable[str | None]) -> tuple[list[str], list[int | None]]:
    if isinstance(labels, (str, bytes, bytearray, Mapping, Set)):
        raise TypeError("expected an ordered stream of labels")
    indices: dict[str, int] = {}
    codes: list[int | None] = []
    for label in labels:
        if label is None:
            codes.append(None)
        elif type(label) is str:
            codes.append(indices.setdefault(label, len(indices)))
        else:
            raise TypeError("labels must be strings or None")
    return list(indices), codes
```

## Example

```python
labels = ["blue", None, "", "blue", "Blue", ""]
vocabulary, codes = encode_labels(iter(labels))
assert vocabulary == ["blue", "", "Blue"]
assert codes == [0, None, 1, 0, 2, 1]
restored = [None if code is None else vocabulary[code] for code in codes]
assert restored == labels
assert encode_labels([None, None]) == ([], [None, None])
```

## Trade-offs and Limitations

The output stores one code per input and a dictionary entry is needed
for each distinct label during encoding. Python objects may cost more
than the original column; savings depend on the eventual storage format.
Codes are stable for a given input order, not across independent batches.
Share a fixed vocabulary when different extracts must use identical codes.

## Related Snippets

<!-- catalog:related:start -->
- [Report Unicode NFC Collisions Before Importing Keys](report-unicode-nfc-collisions-before-importing-keys.md)
- [Align Uneven Nullable Columns Without Losing the Presence Bit](align-uneven-nullable-columns-without-losing-the-presence-bit.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Tables and columns](README.md#tables-and-columns)
<!-- catalog:related:end -->
