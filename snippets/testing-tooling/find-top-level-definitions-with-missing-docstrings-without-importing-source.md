---
title: "Find Top-Level Definitions with Missing Docstrings Without Importing Source"
snippet_type: testing-technique
use_cases:
  - testing
  - validation
tags: [source-analysis, docstrings, ast]
tested_python:
  - "3.14"
dependencies: []
related:
  - extract-a-bounded-static-python-annotation-index-without-evaluation.md
  - extract-function-default-expressions-from-python-source.md
---

# Find Top-Level Definitions with Missing Docstrings Without Importing Source

## Idea and Problem

List public functions and classes that lack a meaningful first string statement without importing the module.

Read only the direct statements in the module body. For each definition,
ask the AST for its docstring and treat a whitespace-only string as missing.
Keep definition line numbers so repeated names remain distinguishable.

## When to Use

Check a small trusted Python file for public definitions that still need
docstrings. Here public means that the name does not start with an underscore.
The rule covers synchronous functions, asynchronous functions and classes, but
not methods or nested definitions.

## Implementation

```python
import ast


def missing_docstrings(source: str) -> list[tuple[int, str]]:
    missing = []
    for node in ast.parse(source).body:
        if not isinstance(node, (ast.FunctionDef, ast.AsyncFunctionDef, ast.ClassDef)):
            continue
        if node.name.startswith("_"):
            continue
        doc = ast.get_docstring(node, clean=False)
        if not doc or not doc.strip():
            missing.append((node.lineno, node.name))
    return missing
```

## Example

```python
source = """raise RuntimeError("must not execute")
class Record:
    "   "
    def method(self): pass

def _helper(): pass
def load():
    "Read a record."
    def nested(): pass

@decorate
async def flush(): pass
def save():
    pass
    "Too late."
"""

assert missing_docstrings(source) == [(2, "Record"), (12, "flush"), (13, "save")]
```

## Trade-offs and Limitations

The reported line is the definition, not the first decorator. This policy
ignores conditional definitions, exports declared in `__all__` and inherited
documentation. It does not evaluate decorators or measure writing quality.
Syntax errors propagate; parsing very large or deeply nested inputs can
exhaust interpreter resources.

## Related Snippets

<!-- catalog:related:start -->
- [Extract a Static Python Annotation Index without Evaluation](extract-a-bounded-static-python-annotation-index-without-evaluation.md)
- [Extract Function Default Expressions from Python Source](extract-function-default-expressions-from-python-source.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Source analysis](README.md#source-analysis)
<!-- catalog:related:end -->
