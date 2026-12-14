---
title: "Locate the First Differing Byte in Two Files"
snippet_type: recipe
use_cases:
  - validation
  - data-transformation
tags: [files-and-paths, file-comparison]
tested_python:
  - "3.14"
dependencies: []
related:
  - fingerprint-a-bounded-flat-file-set-with-framed-sha-256.md
  - read-an-exact-posix-byte-range-with-os-pread-without-moving-the-file-descriptor-offset.md
---

# Locate the First Differing Byte in Two Files

## Idea and Problem

Find the first byte offset where two binary files disagree, including the point where a shorter file ends.

Compare whole blocks until the first unequal pair. Only that pair needs a byte-by-byte scan. If every shared byte matches, the first absent byte is the difference.

## When to Use

Use this for two stable regular files when diagnosing a mismatched export. The result is a zero-based offset, or `None` for identical contents. If you only need a yes or no answer, consider `filecmp.cmp` with `shallow=False` and its caching behavior in mind.

## Implementation

```python
from pathlib import Path
from tempfile import TemporaryDirectory


def first_difference(left: Path, right: Path) -> int | None:
    offset = 0
    with left.open("rb") as a, right.open("rb") as b:
        while True:
            x = a.read(65536)
            y = b.read(65536)
            if x != y:
                for index, (u, v) in enumerate(zip(x, y, strict=False)):
                    if u != v:
                        return offset + index
                return offset + min(len(x), len(y))
            if not x:
                return None
            offset += len(x)
```

## Example

```python
with TemporaryDirectory() as folder:
    left, right = Path(folder) / "a.bin", Path(folder) / "b.bin"
    prefix = b"\x00" * 65536
    left.write_bytes(prefix + b"ab")
    right.write_bytes(prefix + b"ab")
    same = first_difference(left, right)
    right.write_bytes(prefix + b"ac")
    changed = first_difference(left, right)
    right.write_bytes(prefix)
    shorter = first_difference(right, left)

assert (same, changed, shorter) == (None, 65537, 65536)
```

## Trade-offs and Limitations

Memory use is bounded by the block size, but identical files must be read in full. The two buffered reads assume blocking regular files, not streams that may deliver different short chunks. An error opening or reading either file propagates. Concurrent edits can invalidate the offset.

## Related Snippets

<!-- catalog:related:start -->
- [Fingerprint a Flat File Set with Framed SHA-256](fingerprint-a-bounded-flat-file-set-with-framed-sha-256.md)
- [Read an Exact POSIX Byte Range with os.pread Without Moving the File Descriptor Offset](read-an-exact-posix-byte-range-with-os-pread-without-moving-the-file-descriptor-offset.md)

[Catalog](../../README.md) / [Storage and Databases](README.md) / [Files and paths](README.md#files-and-paths)
<!-- catalog:related:end -->
