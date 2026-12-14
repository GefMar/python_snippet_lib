---
title: "Inventory Python Type Ignore Comments Without Matching String Literals"
snippet_type: recipe
use_cases:
  - testing
  - validation
tags: [source-analysis, type-comments, ast]
tested_python:
  - "3.14"
dependencies: []
related:
  - extract-a-bounded-static-python-annotation-index-without-evaluation.md
  - find-top-level-definitions-with-missing-docstrings-without-importing-source.md
---

# Inventory Python Type Ignore Comments Without Matching String Literals

## Idea and Problem

List type suppression comments by line number and tag without counting examples inside string literals.

Enable type comments when parsing the module. Python records recognized
ignores separately from ordinary annotations. Strip surrounding whitespace
from each tag but keep any code list and trailing explanation intact.

## When to Use

Review type-checking suppressions in a small trusted Python file without
importing it. An empty tag means no text follows the directive apart from
whitespace. The line numbers are one-based.

## Implementation

```python
import ast


def type_ignores(source: str) -> list[tuple[int, str]]:
    tree = ast.parse(source, type_comments=True)
    return [(item.lineno, item.tag.strip()) for item in tree.type_ignores]
```

## Example

```python
source = """raise RuntimeError("do not run")
example = "# type: ignore"
count = "many"  # type: ignore
value = lookup()  # type: ignore[assignment]
item = source.bad  # type: ignore[attr-defined]  # legacy
"""

assert type_ignores(source) == [
    (3, ""),
    (4, "[assignment]"),
    (5, "[attr-defined]  # legacy"),
]
```

## Trade-offs and Limitations

A tag is not necessarily a valid diagnostic code. This does not run a type
checker, decide whether an ignore is needed or determine its effective
scope. Syntax errors propagate, including errors from some misplaced type
comments. Parsing deeply nested or oversized input can exhaust resources.

## Related Snippets

<!-- catalog:related:start -->
- [Extract a Static Python Annotation Index without Evaluation](extract-a-bounded-static-python-annotation-index-without-evaluation.md)
- [Find Top-Level Definitions with Missing Docstrings Without Importing Source](find-top-level-definitions-with-missing-docstrings-without-importing-source.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Source analysis](README.md#source-analysis)
<!-- catalog:related:end -->
