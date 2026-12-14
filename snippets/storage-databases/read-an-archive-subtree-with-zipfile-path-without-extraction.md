---
title: "Read an Archive Subtree with zipfile.Path Without Extraction"
snippet_type: recipe
use_cases:
  - parsing
  - resource-management
tags: [archives-and-checksums, zip]
tested_python:
  - "3.14"
dependencies: []
related:
  - read-every-named-zip-member-by-zipinfo-when-names-repeat.md
  - ../testing-tooling/identify-a-corrupted-member-in-an-owned-in-memory-zip-fixture.md
---

# Read an Archive Subtree with zipfile.Path Without Extraction

## Idea and Problem

Read just the text files immediately inside a ZIP directory even if the archive has no explicit directory entries.

Use the archive's path view to iterate over direct children rather than
matching every member with the same prefix. Sort the selected names before
reading, then decode bytes explicitly to preserve original line endings.

## When to Use

Use this for small trusted archives with unique, unambiguous member names,
ordinary files and directories, and UTF-8 text. Here the directory must
be named `notes` and the suffix must be exactly `.txt`.

## Implementation

```python
from io import BytesIO
from zipfile import Path as ZipPath
from zipfile import ZipFile


def read_notes(payload: bytes) -> list[tuple[str, str]]:
    with BytesIO(payload) as source, ZipFile(source) as archive:
        folder = ZipPath(archive) / "notes"
        if not folder.is_dir():
            raise NotADirectoryError("notes")
        files = [entry for entry in folder.iterdir() if entry.is_file() and entry.suffix == ".txt"]
        return [
            (entry.name, entry.read_bytes().decode("utf-8"))
            for entry in sorted(files, key=lambda item: item.name)
        ]
```

## Example

```python
with BytesIO() as data:
    with ZipFile(data, "w") as archive:
        archive.writestr("notes/z.txt", b"last\r\n")
        archive.writestr("notes/deep/other.txt", b"nested")
        archive.writestr("notes/index.bin", b"\xff")
        archive.writestr("notes-old/b.txt", b"outside")
        archive.writestr("notes/a.txt", "caf\u00e9")
    notes = read_notes(data.getvalue())

assert notes == [("a.txt", "caf\u00e9"), ("z.txt", "last\r\n")]
```

## Trade-offs and Limitations

Missing directories and invalid text raise errors. An existing directory
without matches gives an empty list. The result holds all selected text
in memory. This does not limit decompression or sanitize paths for writing
to disk. Use individual `ZipInfo` objects when member names can repeat.

## Related Snippets

<!-- catalog:related:start -->
- [Read Every Named ZIP Member by ZipInfo When Names Repeat](read-every-named-zip-member-by-zipinfo-when-names-repeat.md)
- [Identify a Corrupted Member in an Owned In-Memory ZIP Fixture](../testing-tooling/identify-a-corrupted-member-in-an-owned-in-memory-zip-fixture.md)

[Catalog](../../README.md) / [Storage and Databases](README.md) / [Archives and checksums](README.md#archives-and-checksums)
<!-- catalog:related:end -->
