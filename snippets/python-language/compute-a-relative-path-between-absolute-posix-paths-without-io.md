---
title: "Compute a Relative Path Between Absolute POSIX Paths Without I/O"
snippet_type: recipe
use_cases:
  - interoperability
tags: [paths-and-buffers, posix-paths]
tested_python:
  - "3.14"
dependencies: []
related:
  - ../configuration-serialization/match-bounded-relative-posix-paths-with-glob-translate.md
  - ../configuration-serialization/parse-a-canonical-empty-authority-file-uri-into-a-native-path.md
---

# Compute a Relative Path Between Absolute POSIX Paths Without I/O

## Idea and Problem

Compute a relative reference between absolute POSIX paths even when the target is outside the starting directory.

Use pure paths with upward traversal enabled. Reject parent components in
the inputs so the starting point and target do not require resolving any
parent references first. Upward components in the result are intentional.

## When to Use

Compute paths within a virtual tree that uses one leading slash, has no
symbolic links and treats names as case-sensitive. The start argument is a
directory; for a link from a document, pass its containing directory.

## Implementation

```python
from pathlib import PurePosixPath


def relative_reference(directory: str, target: str) -> str:
    for name in (directory, target):
        if not name.startswith("/") or name.startswith("//") or ".." in PurePosixPath(name).parts:
            raise ValueError("expected an absolute path without parent components")
    return str(PurePosixPath(target).relative_to(directory, walk_up=True))
```

## Example

```python
document = PurePosixPath("/guide/start/intro.txt")
base = str(document.parent)
assert relative_reference(base, "/guide/media/map.txt") == "../media/map.txt"
assert relative_reference(base, "/guide") == ".."
assert relative_reference(base, base) == "."
assert relative_reference("/", "/guide/start") == "guide/start"
```

## Trade-offs and Limitations

Python 3.12 added `walk_up`. Pure paths normalize redundant internal
separators and single-dot components. They do not check existence, resolve
symlinks, validate filesystem names or percent-encode a URL. Use actual
filesystem resolution instead when links can change the meaning of a
parent component.

## Related Snippets

<!-- catalog:related:start -->
- [Match Relative POSIX Paths with glob.translate](../configuration-serialization/match-bounded-relative-posix-paths-with-glob-translate.md)
- [Parse a Canonical Empty-Authority File URI into a Native Path](../configuration-serialization/parse-a-canonical-empty-authority-file-uri-into-a-native-path.md)

[Catalog](../../README.md) / [Python Language](README.md) / [Paths and buffers](README.md#paths-and-buffers)
<!-- catalog:related:end -->
