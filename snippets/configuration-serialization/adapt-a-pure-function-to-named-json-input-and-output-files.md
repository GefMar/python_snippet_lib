---
title: "Adapt a Pure Function to Named JSON Input and Output Files"
snippet_type: pattern
use_cases:
  - data-transformation
  - serialization
  - validation
tags: [json, file-io]
tested_python:
  - "3.14"
dependencies: []
related:
  - resolve-declared-input-paths-from-an-explicit-execution-mode.md
  - parse-bounded-utf-8-json-without-duplicate-object-names-or-non-finite-numbers.md
  - ../storage-databases/replace-a-file-atomically-with-a-sibling-temporary-file.md
---

# Adapt a Pure Function to Named JSON Input and Output Files

## Idea and Problem

Let a function transform named values without knowing their filenames, and check every result before writing the first output.

The keys in the output mapping are required. Compare the complete key
sets instead of using `get`: a result set to `None` must produce a JSON
`null`, while an omitted result must stop the run. Prepare UTF-8 bytes
for every destination before opening any of them for writing.

## When to Use

Keep small, trusted JSON documents in a private working directory. Provide
nonempty input and output mappings with text names and distinct output files.
The function receives a dictionary of decoded values and returns a dictionary
with exactly the requested output names. Use JSON-native values and string
keys in nested objects.

## Implementation

```python
import json
import stat
from collections.abc import Callable
from pathlib import Path
from tempfile import TemporaryDirectory

type Documents = dict[str, object]


def file_identity(path: Path) -> Path | tuple[int, int]:
    try:
        info = path.stat()
    except FileNotFoundError:
        return path.resolve()
    if not stat.S_ISREG(info.st_mode):
        raise ValueError("expected a regular file")
    return info.st_dev, info.st_ino


def transform_files(
    transform: Callable[[Documents], Documents],
    inputs: dict[str, Path],
    outputs: dict[str, Path],
) -> None:
    if not inputs or not outputs:
        raise ValueError("declare inputs and outputs")
    if any(type(name) is not str or not name for name in (*inputs, *outputs)):
        raise ValueError("use nonempty text names")

    occupied = {file_identity(path) for path in inputs.values()}
    for path in outputs.values():
        identity = file_identity(path)
        if identity in occupied:
            raise ValueError("an output overlaps another file")
        occupied.add(identity)

    values = {name: json.loads(path.read_text(encoding="utf-8")) for name, path in inputs.items()}
    results = transform(values)
    if type(results) is not dict or results.keys() != outputs.keys():
        raise ValueError("missing or unexpected output names")

    payloads = {
        name: json.dumps(results[name], ensure_ascii=False, allow_nan=False).encode("utf-8")
        for name in outputs
    }
    for name, path in outputs.items():
        path.write_bytes(payloads[name])
```

## Example

```python
def summarize(values: Documents) -> Documents:
    rows = values["rows"]
    limit = values["limit"]
    if type(rows) is not list or type(limit) is not int:
        raise TypeError("expected a list and an integer")
    return {"count": len(rows), "warning": "over limit" if len(rows) > limit else None}


with TemporaryDirectory() as directory:
    root = Path(directory)
    sources = {"rows": root / "items.json", "limit": root / "maximum.json"}
    targets = {"count": root / "size.json", "warning": root / "notice.json"}
    sources["rows"].write_bytes(b"[1, 2]")
    sources["limit"].write_bytes(b"3")

    transform_files(summarize, sources, targets)
    assert targets["count"].read_bytes() == b"2"
    assert targets["warning"].read_bytes() == b"null"

    for bad in ({"count": 9}, {"count": 9, "warning": object()}):
        try:
            transform_files(lambda values, bad=bad: bad, sources, targets)
        except ValueError, TypeError:
            pass
        else:
            raise AssertionError("an incomplete or unencodable result must fail")
        assert targets["count"].read_bytes() == b"2"
        assert targets["warning"].read_bytes() == b"null"

assert summarize({"rows": [1], "limit": 0}) == {"count": 1, "warning": "over limit"}
```

## Trade-offs and Limitations

This keeps all inputs, results and encoded payloads in memory. The
standard decoder does not enforce a schema or reject duplicate input
keys. Use stricter parsing for untrusted data.

Existing files are compared by device and inode, missing files by
resolved path. Use stable paths in existing directories, without
symlinks, case aliases or concurrent changes. This is not a security
boundary. Writes are sequential: a disk error can leave a partial
file or a mixture of generations. Publish a directory generation
through one manifest if readers require a consistent set.

## Related Snippets

<!-- catalog:related:start -->
- [Resolve Declared Input Paths from an Explicit Execution Mode](resolve-declared-input-paths-from-an-explicit-execution-mode.md)
- [Parse UTF-8 JSON Without Duplicate Object Names or Non-Finite Numbers](parse-bounded-utf-8-json-without-duplicate-object-names-or-non-finite-numbers.md)
- [Replace a File Atomically with a Sibling Temporary File](../storage-databases/replace-a-file-atomically-with-a-sibling-temporary-file.md)

[Catalog](../../README.md) / [Configuration and Serialization](README.md) / [JSON](README.md#json)
<!-- catalog:related:end -->
