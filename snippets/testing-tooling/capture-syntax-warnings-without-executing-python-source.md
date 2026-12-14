---
title: "Capture Syntax Warnings Without Executing Python Source"
snippet_type: testing-technique
use_cases:
  - testing
  - validation
tags: [source-analysis, syntax-warnings]
tested_python:
  - "3.14"
dependencies: []
related:
  - classify-bounded-interactive-python-source-as-complete-incomplete-or-invalid.md
  - find-top-level-definitions-with-missing-docstrings-without-importing-source.md
---

# Capture Syntax Warnings Without Executing Python Source

## Idea and Problem

Collect compiler warnings with their line numbers before running generated Python code.

Some warnings are emitted while the module is compiled, too early for a
filter inside that module to help. Install a temporary filter around the
compilation itself and discard the resulting code object.

## When to Use

Check how a specific compiler version diagnoses a short, trusted source string
without running the resulting code. The example targets CPython 3.14, which
warns when a return exits a finally block and can discard a pending exception.

## Implementation

```python
import warnings


def syntax_warnings(source: str) -> list[tuple[int, str]]:
    with warnings.catch_warnings(record=True) as messages:
        warnings.simplefilter("always", SyntaxWarning)
        compile(source, "<candidate>", "exec", dont_inherit=True)
    return [
        (item.lineno, str(item.message))
        for item in messages
        if issubclass(item.category, SyntaxWarning)
    ]
```

## Example

```python
source = """raise RuntimeError("must not run")
def load():
    try:
        return read()
    finally:
        return None
"""

with warnings.catch_warnings(record=True) as outside:
    warnings.simplefilter("ignore", SyntaxWarning)
    findings = syntax_warnings(source)
    compile(source, "<after>", "exec", dont_inherit=True)

assert [line for line, message in findings if message] == [6] and not outside
```

## Trade-offs and Limitations

Syntax errors still raise and prevent a report. Warning text and categories
can change across releases. Recording also captures other warnings emitted
in the scope, but the result excludes them. Avoid concurrent warning
filters if context-aware warnings are disabled. Compilation consumes
resources and is not a sandbox.

## Related Snippets

<!-- catalog:related:start -->
- [Classify Interactive Python Source as Complete, Incomplete, or Invalid](classify-bounded-interactive-python-source-as-complete-incomplete-or-invalid.md)
- [Find Top-Level Definitions with Missing Docstrings Without Importing Source](find-top-level-definitions-with-missing-docstrings-without-importing-source.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Source analysis](README.md#source-analysis)
<!-- catalog:related:end -->
