---
title: "Resolve Conflicting Editorial Rules Before Applying an Edit"
snippet_type: pattern
use_cases:
  - data-transformation
  - validation
tags: [records-and-schemas, conflict-resolution]
tested_python:
  - "3.14"
dependencies: []
related:
  - route-estimated-work-by-ordered-source-and-size-rules.md
  - ../algorithms-data-structures/choose-the-first-eligible-candidate-from-ordered-priority-groups.md
---

# Resolve Conflicting Editorial Rules Before Applying an Edit

## Idea and Problem

Decide whether an edit can proceed automatically when more than one editorial rule applies.

A punctuation fix may look routine but still change a quotation.
Return the first decisive reason in policy order: withdrawal takes
precedence over review, and review takes precedence over automatic
approval. A boolean alone would conflate a rejection with a request
for an editor to decide.

## When to Use

Use this when an upstream classifier supplies a set of edit labels
and independent facts about the draft. Unknown labels need review.
So does an empty set: it is a subset of every allowed set but offers
no evidence that the change is routine.

## Implementation

```python
from dataclasses import dataclass
from enum import Enum, auto


class Decision(Enum):
    ALLOW = auto()
    DENY = auto()
    MANUAL_REVIEW = auto()


@dataclass(frozen=True)
class Verdict:
    decision: Decision
    reason: str


def assess_edit(edits: frozenset[str], *, withdrawn: bool, touches_quote: bool) -> Verdict:
    if type(withdrawn) is not bool or type(touches_quote) is not bool:
        raise TypeError("expected boolean draft flags")
    if type(edits) is not frozenset or not all(type(label) is str for label in edits):
        raise TypeError("expected a frozenset of text labels")

    if withdrawn:
        return Verdict(Decision.DENY, "Draft withdrawn")
    if touches_quote:
        return Verdict(Decision.MANUAL_REVIEW, "Quotation affected")
    if not edits:
        return Verdict(Decision.MANUAL_REVIEW, "No edit labels")
    if edits <= {"spacing", "punctuation"}:
        return Verdict(Decision.ALLOW, "Only routine edits")
    return Verdict(Decision.MANUAL_REVIEW, "Nonroutine or unknown edit")
```

## Example

```python
routine = frozenset({"punctuation", "spacing"})
assert assess_edit(routine, withdrawn=True, touches_quote=True) == Verdict(
    Decision.DENY, "Draft withdrawn"
)
assert assess_edit(routine, withdrawn=False, touches_quote=True) == Verdict(
    Decision.MANUAL_REVIEW, "Quotation affected"
)
assert assess_edit(routine, withdrawn=False, touches_quote=False).decision is Decision.ALLOW

mixed = routine | {"rewrite"}
assert assess_edit(mixed, withdrawn=False, touches_quote=False).decision is Decision.MANUAL_REVIEW
assert assess_edit(frozenset(), withdrawn=False, touches_quote=False) == Verdict(
    Decision.MANUAL_REVIEW, "No edit labels"
)
```

## Trade-offs and Limitations

Moving a branch changes policy for overlapping cases. Keep a test
where each higher-priority condition conflicts with a lower one.
The result explains only the winning rule, not every match. Use
the enum for routing and the reason for display. This code cannot
verify that the edit labels actually describe the underlying text.

## Related Snippets

<!-- catalog:related:start -->
- [Route Estimated Work by Ordered Source and Size Rules](route-estimated-work-by-ordered-source-and-size-rules.md)
- [Choose the First Eligible Candidate from Ordered Priority Groups](../algorithms-data-structures/choose-the-first-eligible-candidate-from-ordered-priority-groups.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Records and schemas](README.md#records-and-schemas)
<!-- catalog:related:end -->
