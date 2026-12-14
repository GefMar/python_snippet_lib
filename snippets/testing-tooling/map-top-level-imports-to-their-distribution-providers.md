---
title: "Map Top-Level Imports to Their Distribution Providers"
snippet_type: recipe
use_cases:
  - interoperability
  - testing
tags: [runtime-introspection, importlib, unittest]
tested_python:
  - "3.14"
dependencies: []
related:
  - find-a-top-level-module-candidate-without-importing-it.md
  - report-duplicate-entry-point-names-without-loading-plugins.md
---

# Map Top-Level Imports to Their Distribution Providers

## Idea and Problem

Find all distribution names associated with a top-level import without importing the target module.

An import name can differ from its distribution name, and a namespace
package can have several providers. Read the metadata mapping once per
report, sort the provider names and keep empty results explicit.

## When to Use

Find which installed distributions may provide a top-level import when the
environment's metadata finders are trusted. Supply top-level import names, not
dotted submodules. An empty tuple means no provider was reported, not that
importing the name must fail.

## Implementation

```python
import sys
from importlib.metadata import packages_distributions
from pathlib import Path
from tempfile import TemporaryDirectory
from unittest.mock import patch
from uuid import uuid4


def providers(names: list[str]) -> dict[str, tuple[str, ...]]:
    index = packages_distributions()
    return {name: tuple(sorted(index.get(name, ()))) for name in names}
```

## Example

```python
shared = "fixture_" + uuid4().hex
missing = shared + "_missing"
with TemporaryDirectory() as folder:
    root = Path(folder)
    (root / f"{shared}.py").write_text('raise RuntimeError("unexpected import")', encoding="utf-8")
    for name in ("second", "first"):
        info = root / f"{name}-1.0.dist-info"
        info.mkdir()
        (info / "METADATA").write_text(
            f"Metadata-Version: 2.1\nName: {name}\nVersion: 1.0\n", encoding="utf-8"
        )
        (info / "top_level.txt").write_text(shared + "\n", encoding="utf-8")

    with patch.object(sys, "path", [folder, *sys.path]):
        report = providers([shared, missing])

assert report == {shared: ("first", "second"), missing: ()} and shared not in sys.modules
```

## Trade-offs and Limitations

The fixture simulates two metadata claims, not two installed packages.
It uses unique import names and temporarily extends the search path;
run it without concurrent imports. Discovery scans the environment and
some editable installs lack reliable top-level metadata. This cannot tell
which file the import machinery would actually select.

## Related Snippets

<!-- catalog:related:start -->
- [Find a Top-Level Module Candidate Without Importing It](find-a-top-level-module-candidate-without-importing-it.md)
- [Report Duplicate Entry Point Names Without Loading Plugins](report-duplicate-entry-point-names-without-loading-plugins.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Runtime introspection](README.md#runtime-introspection)
<!-- catalog:related:end -->
