---
title: "Distinguish a Missing Optional Module from a Broken Import"
snippet_type: recipe
use_cases:
  - configuration
tags: [imports-and-packages, optional-imports]
tested_python:
  - "3.14"
dependencies: []
related:
  - ../testing-tooling/find-a-top-level-module-candidate-without-importing-it.md
  - load-bounded-trusted-extension-factories-by-one-entry-point.md
---

# Distinguish a Missing Optional Module from a Broken Import

## Idea and Problem

Select a fallback only for a missing optional module, not for a missing dependency inside it.

Catch `ModuleNotFoundError` and compare the reported module name with
the requested top-level name. Re-raise other missing-module errors with
their original traceback. Other import failures propagate normally.

## When to Use

Provide a fallback for a known optional top-level module without masking
failures inside the module itself. The name is an import name, not necessarily
the name of an installable distribution.

## Implementation

```python
import sys
from importlib import import_module
from pathlib import Path
from tempfile import TemporaryDirectory
from types import ModuleType
from uuid import uuid4


def optional_module(name: str) -> ModuleType | None:
    if not name.isidentifier():
        raise ValueError("expected one top-level module name")
    try:
        return import_module(name)
    except ModuleNotFoundError as error:
        if error.name != name:
            raise
        return None
```

## Example

```python
suffix = uuid4().hex
missing = "missing_" + suffix
broken = "broken_" + suffix
assert optional_module("sys") is sys
assert optional_module(missing) is None

with TemporaryDirectory() as folder:
    Path(folder, broken + ".py").write_text(f"import {missing}\n", encoding="utf-8")
    sys.path.insert(0, folder)
    try:
        try:
            optional_module(broken)
        except ModuleNotFoundError as error:
            dependency = error.name
        else:
            raise AssertionError("dependency failure hidden")
    finally:
        sys.path.remove(folder)
        sys.path_importer_cache.pop(folder, None)

assert dependency == missing and broken not in sys.modules
```

## Trade-offs and Limitations

Imports execute module code and may have lasting side effects. Run the
temporary search-path example in isolation. A custom importer, an explicit
`None` entry in `sys.modules`, or code raising an error with the requested
name can look like absence. A missing parent of a dotted path would name a
different module; this policy rejects dotted paths.

## Related Snippets

<!-- catalog:related:start -->
- [Find a Top-Level Module Candidate Without Importing It](../testing-tooling/find-a-top-level-module-candidate-without-importing-it.md)
- [Load a Named Factory from Each Trusted Module](load-bounded-trusted-extension-factories-by-one-entry-point.md)

[Catalog](../../README.md) / [Python Language](README.md) / [Imports and packages](README.md#imports-and-packages)
<!-- catalog:related:end -->
