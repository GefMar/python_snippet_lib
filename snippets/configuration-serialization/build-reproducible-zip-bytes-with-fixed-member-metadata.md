---
title: "Build Reproducible ZIP Bytes with Fixed Member Metadata"
snippet_type: recipe
use_cases:
  - serialization
  - testing
tags: [archives-and-compression, zip]
tested_python:
  - "3.14"
dependencies: []
related:
  - build-a-deterministic-size-capped-ustar-archive-from-bytes.md
  - ../storage-databases/read-every-named-zip-member-by-zipinfo-when-names-repeat.md
---

# Build Reproducible ZIP Bytes with Fixed Member Metadata

## Idea and Problem

Create identical ZIP bytes from the same small set of files regardless of mapping insertion order or the time of the build.

Writing by filename alone can insert the current local time. Supply a separate metadata record for each file, order the names, fix the platform and permissions, and store the bytes without a compressor.

## When to Use

Pin the Python runtime if a test compares entire ZIP archives byte for byte.
Supply unique flat names with a lowercase ASCII stem and extension, and
already encoded bytes. The fixed date is the earliest year representable by
the ZIP date field.

## Implementation

```python
import re
from io import BytesIO
from zipfile import ZIP_STORED, ZipFile, ZipInfo


def stable_zip(files: dict[str, bytes]) -> bytes:
    output = BytesIO()
    with ZipFile(output, "w", allowZip64=False) as archive:
        for name, payload in sorted(files.items()):
            if not re.fullmatch(r"[a-z][a-z0-9_-]{0,62}\.[a-z0-9]{1,8}", name):
                raise ValueError("invalid flat name")
            if type(payload) is not bytes:
                raise TypeError("expected bytes")
            member = ZipInfo(name, date_time=(1980, 1, 1, 0, 0, 0))
            member.create_system = 3
            member.external_attr = 0o100644 << 16
            archive.writestr(member, payload, compress_type=ZIP_STORED)
    return output.getvalue()
```

## Example

```python
files = {"z.bin": b"\x00\xff", "a.txt": b"hello\n"}
result = stable_zip(files)
assert result == stable_zip(dict(reversed(files.items())))
with ZipFile(BytesIO(result)) as archive:
    assert archive.namelist() == ["a.txt", "z.bin"]
    info = archive.getinfo("a.txt")
    assert info.date_time == (1980, 1, 1, 0, 0, 0)
    assert info.create_system == 3 and info.external_attr >> 16 == 0o100644
    restored = {name: archive.read(name) for name in archive.namelist()}
assert restored == files
```

## Trade-offs and Limitations

The metadata describes Unix regular files, not original filesystem attributes. This naming policy is not a portability check for every destination. The archive stays in memory, stored entries save no space and ZIP64 is disabled. Compare bytes on a pinned writer version; future implementations may emit different headers.

## Related Snippets

<!-- catalog:related:start -->
- [Build a Deterministic Size-Capped USTAR Archive from Bytes](build-a-deterministic-size-capped-ustar-archive-from-bytes.md)
- [Read Every Named ZIP Member by ZipInfo When Names Repeat](../storage-databases/read-every-named-zip-member-by-zipinfo-when-names-repeat.md)

[Catalog](../../README.md) / [Configuration and Serialization](README.md) / [Archives and compression](README.md#archives-and-compression)
<!-- catalog:related:end -->
