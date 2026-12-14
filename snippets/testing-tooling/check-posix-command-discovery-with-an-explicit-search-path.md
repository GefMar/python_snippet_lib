---
title: "Check POSIX Command Discovery with an Explicit Search Path"
snippet_type: testing-technique
use_cases:
  - configuration
  - testing
tags: [command-line, path-lookup]
tested_python:
  - "3.14"
dependencies: []
related:
  - find-a-top-level-module-candidate-without-importing-it.md
  - ../storage-databases/report-missing-and-extra-posix-permission-bits-without-changing-a-file.md
---

# Check POSIX Command Discovery with an Explicit Search Path

## Idea and Problem

Test command lookup order in temporary directories without running a program or modifying the process search path.

Pass an explicit path to `shutil.which`. Require a bare command name
because a directory component bypasses the search. Reject empty, relative
and separator-containing directory entries so the resulting path contains
only the intended directories.

## When to Use

Check which executable a POSIX search path selects without starting the
command. The fixture needs a temporary filesystem that honors executable
permission bits and allows executable access.

## Implementation

```python
import os
from pathlib import Path
from shutil import which
from tempfile import TemporaryDirectory


def find_command(name: str, folders: list[Path]) -> str | None:
    if os.name != "posix":
        raise NotImplementedError("POSIX lookup required")
    if name in ("", ".", "..") or "/" in name:
        raise ValueError("expected a bare command name")
    if not folders or any(
        not folder.is_absolute() or os.pathsep in str(folder) for folder in folders
    ):
        raise ValueError("expected explicit absolute search directories")
    return which(name, path=os.pathsep.join(map(str, folders)))
```

## Example

```python
with TemporaryDirectory() as root:
    folders = [Path(root) / name for name in ("first", "second")]
    left, right = (folder / "probe" for folder in folders)
    for folder in folders:
        folder.mkdir()
    left.touch()
    right.touch()
    left.chmod(0o600)
    right.chmod(0o700)
    skipped = find_command("probe", folders)
    left.chmod(0o700)
    preferred = find_command("probe", folders)
    missing = find_command("absent", folders)

assert (skipped, preferred, missing) == (str(right), str(left), None)
```

## Trade-offs and Limitations

An empty placeholder can pass this lookup even though it is not a valid
program. A `noexec` mount or access controls can prevent a match despite
the mode bits. Results describe the current filesystem, not future execution
or shell aliases. Windows has different search and extension rules.

## Related Snippets

<!-- catalog:related:start -->
- [Find a Top-Level Module Candidate Without Importing It](find-a-top-level-module-candidate-without-importing-it.md)
- [Report Missing and Extra POSIX Permission Bits Without Changing a File](../storage-databases/report-missing-and-extra-posix-permission-bits-without-changing-a-file.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Command line](README.md#command-line)
<!-- catalog:related:end -->
