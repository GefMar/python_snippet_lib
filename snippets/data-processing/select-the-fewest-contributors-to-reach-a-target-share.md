---
title: "Select the Fewest Contributors to Reach a Target Share"
snippet_type: recipe
use_cases:
  - data-transformation
  - resource-management
tags: [grouping-and-ranking, cumulative-share, fractions]
tested_python:
  - "3.14"
dependencies: []
related:
  - select-top-rows-per-group-with-all-cutoff-ties.md
  - derive-an-other-bucket-from-exact-pandas-totals.md
---

# Select the Fewest Contributors to Reach a Target Share

## Idea and Problem

Find the smallest number of contributors that together account for at least a specified fraction of a total.

The largest `k` contributions have the greatest possible sum among all
groups of size `k`. Sort by decreasing contribution and stop as soon
as the running total reaches the target. Cross multiplication checks the
fraction exactly without converting large totals to floating point.

## When to Use

Use this to identify which categories account for most of a workload.
Pass a list of nonnegative integer counts with a positive total and a
`Fraction` greater than zero and at most one. The result lists zero-based
indices in decreasing contribution order. Ties favor earlier input rows
even if only part of a tied group is needed.

## Implementation

```python
from fractions import Fraction


def contributors(counts: list[int], share: Fraction) -> list[int]:
    if not isinstance(counts, list) or any(type(x) is not int for x in counts):
        raise TypeError("expected a list of integer counts")
    if type(share) is not Fraction:
        raise TypeError("expected an exact fraction")
    if not 0 < share <= 1 or any(x < 0 for x in counts):
        raise ValueError("invalid share or negative count")

    total = sum(counts)
    if not total:
        raise ValueError("expected a positive total")
    target = total * share.numerator
    order = sorted(range(len(counts)), key=counts.__getitem__, reverse=True)
    running = 0
    selected = []
    for index in order:
        selected.append(index)
        running += counts[index]
        if running * share.denominator >= target:
            break
    return selected
```

## Example

```python
work = [20, 10, 50, 20, 0]
assert contributors(work, Fraction(7, 10)) == [2, 0]
assert contributors(work, Fraction(1)) == [2, 0, 3, 1]
large = 10**20
assert contributors([large, large, 1], Fraction(1, 2)) == [0, 1]
```

## Trade-offs and Limitations

Sorting needs linear extra space and up to `O(n log n)` comparisons.
The objective minimizes the number selected, not the excess above
the target or the cost of processing selected rows. If the threshold
is specified in decimal text, construct the fraction from that text
rather than from a rounded binary float.

## Related Snippets

<!-- catalog:related:start -->
- [Select Top Rows per Group with All Cutoff Ties](select-top-rows-per-group-with-all-cutoff-ties.md)
- [Derive an Other Bucket from Exact pandas Totals](derive-an-other-bucket-from-exact-pandas-totals.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Grouping and ranking](README.md#grouping-and-ranking)
<!-- catalog:related:end -->
