---
title: "Test Whether Two Strings Are Exactly One Edit Apart"
snippet_type: algorithm
use_cases:
  - validation
  - performance-optimization
tags: [string-matching, edit-distance]
tested_python:
  - "3.14"
dependencies: []
related:
  - build-a-canonical-minimum-unit-cost-edit-script-between-bounded-unicode-texts.md
  - rank-hierarchy-paths-with-bounded-weighted-edit-distance.md
---

# Test Whether Two Strings Are Exactly One Edit Apart

## Idea and Problem

Recognize one insertion, deletion or substitution between two strings without building an edit table.

Put the shorter string first. At the first mismatch, equal lengths
require replacing one character; a length difference of one requires
skipping a character only in the longer string. The suffixes must then
match. If there is no mismatch along the shorter string, only one
trailing extra character qualifies.

## When to Use

Use this to mark near misses among short labels when exact matches are
handled separately. Each edit affects one Unicode code point. A swap
of two different adjacent characters counts as two edits, not one.

## Implementation

```python
def one_edit_apart(first: str, second: str) -> bool:
    if len(first) > len(second):
        first, second = second, first
    extra = len(second) - len(first)
    if extra > 1:
        return False

    for i, char in enumerate(first):
        if char != second[i]:
            start = i if extra else i + 1
            return all(first[j] == second[j + extra] for j in range(start, len(first)))
    return extra == 1
```

## Example

```python
assert one_edit_apart("rack", "rock")
assert one_edit_apart("rack", "track")
assert one_edit_apart("racks", "rack")
assert one_edit_apart("", "x")
assert not one_edit_apart("rack", "rack")
assert not one_edit_apart("rack", "rake")
assert not one_edit_apart("rack", "rakc")
```

## Trade-offs and Limitations

The scan takes linear time and constant extra space since it compares
by index instead of slicing. It performs no normalization or case folding.
A user-perceived character may span multiple code points. Use a full edit
distance algorithm to rank candidates beyond this single-edit threshold.

## Related Snippets

<!-- catalog:related:start -->
- [Reconstruct a Levenshtein Edit Script Between Unicode Strings](build-a-canonical-minimum-unit-cost-edit-script-between-bounded-unicode-texts.md)
- [Rank Hierarchy Paths with Weighted Edit Distance](rank-hierarchy-paths-with-bounded-weighted-edit-distance.md)

[Catalog](../../README.md) / [Algorithms and Data Structures](README.md) / [String matching](README.md#string-matching)
<!-- catalog:related:end -->
