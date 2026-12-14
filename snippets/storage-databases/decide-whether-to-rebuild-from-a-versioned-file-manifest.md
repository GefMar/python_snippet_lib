---
title: "Decide Whether to Rebuild from a Versioned File Manifest"
snippet_type: recipe
use_cases:
  - caching
  - automation
  - serialization
tags: [files-and-paths, manifests]
tested_python:
  - "3.14"
dependencies: []
related:
  - fingerprint-a-bounded-flat-file-set-with-framed-sha-256.md
  - check-whether-a-generated-file-is-older-than-its-inputs.md
  - ../configuration-serialization/derive-a-versioned-cache-key-from-deterministically-encoded-bounded-json.md
---

# Decide Whether to Rebuild from a Versioned File Manifest

## Idea and Problem

Reuse a generated artifact only when it is present and its saved manifest matches both the current builder version and every named file dependency.

Hash each file separately. Sort the entries by logical name and encode each
name, byte count and digest as a JSON array. This keeps file boundaries
distinct even if concatenating all the contents would give identical bytes.

## When to Use

Use this for small, deterministic builds from a stable mapping of logical
file names to captured file bytes. Bump the builder version when a change to
the algorithm, options or output format invalidates old results. Use the same
captured bytes for the build instead of reopening the files after planning.

## Implementation

```python
import json
from collections.abc import Mapping
from dataclasses import dataclass
from hashlib import sha256


@dataclass(frozen=True, slots=True)
class BuildPlan:
    rebuild: bool
    manifest: bytes


def plan_build(
    files: Mapping[str, bytes],
    *,
    version: str,
    saved_manifest: bytes | None,
    artifact_present: bool,
) -> BuildPlan:
    if type(version) is not str or not version:
        raise ValueError("version must be a nonempty string")
    if type(artifact_present) is not bool:
        raise TypeError("artifact_present must be a boolean")
    if saved_manifest is not None and type(saved_manifest) is not bytes:
        raise TypeError("saved_manifest must be bytes or None")

    entries = []
    for name, data in files.items():
        if type(name) is not str or not name or type(data) is not bytes:
            raise TypeError("expected nonempty file names and byte contents")
        entries.append((name, len(data), sha256(data).hexdigest()))

    manifest = json.dumps(
        {"format": 1, "builder": version, "files": sorted(entries)},
        ensure_ascii=False,
        separators=(",", ":"),
        sort_keys=True,
    ).encode("utf-8")
    return BuildPlan(not artifact_present or saved_manifest != manifest, manifest)
```

## Example

```python
files = {"a": b"ab", "b": b"c"}
initial = plan_build(files, version="1", saved_manifest=None, artifact_present=False)
assert initial.rebuild


# The artifact and its manifest have now been published together.
def needs_build(inputs: dict[str, bytes], version: str = "1", present: bool = True) -> bool:
    return plan_build(
        inputs, version=version, saved_manifest=initial.manifest, artifact_present=present
    ).rebuild


assert not needs_build({"b": b"c", "a": b"ab"})
assert needs_build(files, version="2")
assert needs_build(files, present=False)
assert needs_build({"a": b"a", "b": b"bc"})
assert needs_build({"a": b"ab"})
assert needs_build({"a": b"ab", "renamed": b"c"})
assert needs_build({**files, "extra": b""})
```

## Trade-offs and Limitations

The manifest is UTF-8 JSON, compared as bytes without deserializing stored
objects. Another encoding of the same fields causes a conservative rebuild.
File names are exact Unicode strings, with no case folding or path resolution.
The caller must supply all dependencies and stable names. Hashing reads every
input byte even on a hit.

Publish the artifact and manifest as one generation after a successful build.
Use a data-only artifact format such as schema-checked JSON. Presence alone
does not establish validity: verify the artifact separately before allowing
reuse. The manifest is not proof of authenticity.

## Related Snippets

<!-- catalog:related:start -->
- [Fingerprint a Flat File Set with Framed SHA-256](fingerprint-a-bounded-flat-file-set-with-framed-sha-256.md)
- [Check Whether a Generated File Is Older Than Its Inputs](check-whether-a-generated-file-is-older-than-its-inputs.md)
- [Derive a Versioned Cache Key from Deterministically Encoded JSON](../configuration-serialization/derive-a-versioned-cache-key-from-deterministically-encoded-bounded-json.md)

[Catalog](../../README.md) / [Storage and Databases](README.md) / [Files and paths](README.md#files-and-paths)
<!-- catalog:related:end -->
