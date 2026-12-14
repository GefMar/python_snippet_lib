---
title: "Find the Longest Suffix-Prefix Overlap of Two Byte Blocks"
snippet_type: algorithm
use_cases:
  - data-transformation
  - performance-optimization
tags: [string-matching, prefix-function]
tested_python:
  - "3.14"
dependencies: []
related:
  - find-all-overlapping-exact-text-matches-with-knuth-morris-pratt.md
  - compute-the-z-array-of-bounded-unicode-text.md
---

# Find the Longest Suffix-Prefix Overlap of Two Byte Blocks

## Idea and Problem

Measure how many bytes at the end of one block match the beginning of another without reserving a delimiter byte.

Only the shorter block's length can overlap. Build a prefix table on
that much of the second block. Each entry gives the longest proper prefix
that is also a suffix of the pattern through that position. Use the table
to shorten a partial match after a mismatch while scanning the tail of
the first block. The final match length is the overlap.

## When to Use

Use this to compare adjacent binary chunks whose alignment is uncertain.
Pass two byte strings in order. All byte values are valid, including zero.
The result is a length in bytes, from zero up to the length of the
shorter block.

## Implementation

```python
def block_overlap(left: bytes, right: bytes) -> int:
    size = min(len(left), len(right))
    if not size:
        return 0
    fallback = [0] * size
    matched = 0
    for i in range(1, size):
        while matched and right[i] != right[matched]:
            matched = fallback[matched - 1]
        if right[i] == right[matched]:
            matched += 1
        fallback[i] = matched

    matched = 0
    for i in range(len(left) - size, len(left)):
        while matched and left[i] != right[matched]:
            matched = fallback[matched - 1]
        if left[i] == right[matched]:
            matched += 1
    return matched
```

## Example

```python
first = b"start\x00\xff"
second = b"\x00\xffend"
shared = block_overlap(first, second)
assert first + second[shared:] == b"start\x00\xffend"
assert block_overlap(b"ababab", b"ababcx") == 4
assert block_overlap(b"ababa", b"aba") == 3
assert block_overlap(b"", second) == 0
assert block_overlap(b"abc", b"def") == 0
```

## Trade-offs and Limitations

Time and auxiliary storage are linear in the shorter length. Because
the scan is limited to that many bytes, a full match cannot occur before
the last iteration. For short blocks it is simpler to try decreasing
prefix lengths with `bytes.endswith`. A coincidental match is not proof
of duplicate content. Only discard bytes when the framing rules justify
that interpretation.

## Related Snippets

<!-- catalog:related:start -->
- [Find All Overlapping Exact Text Matches with Knuth-Morris-Pratt](find-all-overlapping-exact-text-matches-with-knuth-morris-pratt.md)
- [Compute the Z-Array of Unicode Text](compute-the-z-array-of-bounded-unicode-text.md)

[Catalog](../../README.md) / [Algorithms and Data Structures](README.md) / [String matching](README.md#string-matching)
<!-- catalog:related:end -->
