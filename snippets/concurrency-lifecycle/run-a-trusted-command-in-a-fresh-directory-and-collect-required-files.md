---
title: "Run a Trusted Command in a Fresh Directory and Collect Required Files"
snippet_type: integration
use_cases:
  - automation
  - lifecycle-management
  - resource-management
tags: [processes, temporary-directory]
tested_python:
  - "3.14"
dependencies: []
related:
  - stream-bounded-stdout-and-stderr-lines-from-a-posix-process.md
  - ../security-privacy/read-one-descriptor-relative-regular-file-without-following-its-final-symlink.md
  - ../security-privacy/separate-executable-and-redacted-views-of-a-command-argument-vector.md
---

# Run a Trusted Command in a Fresh Directory and Collect Required Files

## Idea and Problem

Run a trusted POSIX tool in a temporary working directory and return its required files only after both the exit status and the files pass validation.

A fresh directory prevents an earlier run's files from satisfying this run's
requirements. Give the child an explicit argument vector, a minimal environment
and no interactive streams. Read each expected file into memory before removing
the directory.

## When to Use

Supply an absolute path to a trusted POSIX tool that writes small files directly
in its working directory and leaves no background writers. Require distinct simple
basenames. Do not pass secrets in arguments: the operating system and process
exceptions can expose the command line.

## Implementation

```python
import os
import re
import stat
import subprocess
import sys
from tempfile import TemporaryDirectory

_MAX_BYTES = 1_048_576
_NAME = re.compile(r"[A-Za-z0-9][A-Za-z0-9._-]{0,127}")


def run_generator(
    argv: tuple[str, ...],
    required: tuple[str, ...],
    *,
    timeout: float,
) -> dict[str, bytes]:
    if os.name != "posix":
        raise NotImplementedError("requires POSIX descriptor-relative opens")
    if (
        type(argv) is not tuple
        or not argv
        or any(type(arg) is not str or "\0" in arg for arg in argv)
        or not os.path.isabs(argv[0])
    ):
        raise ValueError("use a string tuple with an absolute executable")
    if (
        type(required) is not tuple
        or not 1 <= len(required) <= 16
        or any(type(name) is not str or not _NAME.fullmatch(name) for name in required)
        or len({name.lower() for name in required}) != len(required)
    ):
        raise ValueError("expected 1 to 16 unique output basenames")
    if type(timeout) not in (int, float) or not 0 < timeout <= 300:
        raise ValueError("timeout must be in (0, 300] seconds")

    with TemporaryDirectory() as work:
        root = os.open(work, os.O_RDONLY | os.O_DIRECTORY | os.O_NOFOLLOW)
        try:
            subprocess.run(
                argv,
                shell=False,
                cwd=work,
                env={"LC_ALL": "C"},
                stdin=subprocess.DEVNULL,
                stdout=subprocess.DEVNULL,
                stderr=subprocess.DEVNULL,
                timeout=timeout,
                check=True,
            )
            outputs = {}
            flags = os.O_RDONLY | os.O_NOFOLLOW | os.O_NONBLOCK
            for name in required:
                fd = os.open(name, flags, dir_fd=root)
                try:
                    info = os.fstat(fd)
                    if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1:
                        raise ValueError("expected a single-link regular file")
                    with os.fdopen(fd, "rb", closefd=False) as stream:
                        data = stream.read(_MAX_BYTES + 1)
                    if len(data) > _MAX_BYTES:
                        raise ValueError("output exceeds the byte limit")
                    outputs[name] = data
                finally:
                    os.close(fd)
            return outputs
        finally:
            os.close(root)
```

## Example

```python
program = """
from pathlib import Path
import sys

Path("value.txt").write_text(sys.argv[1], encoding="utf-8")
Path("directory.txt").write_bytes(bytes(Path.cwd()))
"""
argv = (sys.executable, "-IS", "-c", program, "two words *")
files = run_generator(argv, ("value.txt", "directory.txt"), timeout=5)
assert files["value.txt"] == b"two words *"
assert not os.path.exists(files["directory.txt"])

try:
    run_generator(argv, ("missing.txt",), timeout=5)
except FileNotFoundError:
    pass
else:
    raise AssertionError("an exit code of zero is not enough")
assert set(files) == {"directory.txt", "value.txt"}
```

## Trade-offs and Limitations

This is workspace hygiene, not a sandbox. The child retains the caller's
permissions and can access other paths. The working directory and its parent
must remain trusted. The single-component policy rules out traversal;
descriptor-relative opens refuse final symlinks. Requested names must remain
distinct even when compared without ASCII case distinctions.

Each returned file is limited to one MiB; empty files are valid. These checks
do not limit the child's disk usage or validate file contents. A nonzero
exit or timeout raises before collection. The timeout covers waiting for the
direct child, not process creation, descendants, file reads or cleanup.
The directory context attempts cleanup on every exit and reports failures.

## Related Snippets

<!-- catalog:related:start -->
- [Stream Bounded stdout and stderr Lines from a POSIX Process](stream-bounded-stdout-and-stderr-lines-from-a-posix-process.md)
- [Read One Descriptor-Relative Regular File Without Following Its Final Symlink](../security-privacy/read-one-descriptor-relative-regular-file-without-following-its-final-symlink.md)
- [Separate Executable and Redacted Views of a Command Argument Vector](../security-privacy/separate-executable-and-redacted-views-of-a-command-argument-vector.md)

[Catalog](../../README.md) / [Concurrency and Lifecycle](README.md) / [Processes](README.md#processes)
<!-- catalog:related:end -->
