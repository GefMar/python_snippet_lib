---
title: "Preview a Small Stored ZIP Site on an Ephemeral Loopback Port"
snippet_type: testing-technique
use_cases:
  - testing
  - resource-management
  - validation
tags: [fixtures, zip, http]
tested_python:
  - "3.14"
dependencies: []
related:
  - ../security-privacy/audit-a-bounded-zip-central-directory-without-decompressing-members.md
  - ../storage-databases/read-an-archive-subtree-with-zipfile-path-without-extraction.md
---

# Preview a Small Stored ZIP Site on an Ephemeral Loopback Port

## Idea and Problem

Preview a tiny static site over real HTTP without extracting its files or reserving a fixed port.

Validate the entire ZIP and load its accepted text files before
binding a listener. Map parsed request paths to bytes in memory. Bind
only to IPv4 loopback on port zero and read the assigned port from
the server itself.

## When to Use

Preview trusted, non-sensitive HTML, CSS and text fixtures during a short
local test. Require a flat, uncompressed ZIP with `index.html`. Filenames use
lowercase ASCII letters, digits, hyphens and underscores before a single
extension. No directories, links, extra fields or optional ZIP flags are
supported.

## Implementation

```python
import re
import stat
from collections.abc import Iterator
from contextlib import closing, contextmanager
from http.client import HTTPConnection
from http.server import BaseHTTPRequestHandler, HTTPServer
from io import BytesIO
from threading import Thread
from zipfile import ZIP_STORED, ZipFile

TYPES = {"html": "text/html", "css": "text/css", "txt": "text/plain"}
NAME = re.compile(r"[a-z0-9][a-z0-9_-]{0,62}\.(html|css|txt)")
NON_FILE_FLAGS = 0x008 | 0x010 | 0x400  # Volume label, directory or reparse point.


def load_site(data: bytes) -> dict[str, tuple[str, bytes]]:
    if type(data) is not bytes or len(data) > 1_048_576:
        raise ValueError("expected at most one MiB of ZIP bytes")
    pages: dict[str, tuple[str, bytes]] = {}
    total = 0
    with ZipFile(BytesIO(data)) as archive:
        entries = archive.infolist()
        if not 1 <= len(entries) <= 32:
            raise ValueError("expected 1 to 32 files")
        for entry in entries:
            match = NAME.fullmatch(entry.filename)
            path = "/" + entry.filename
            if not match or entry.orig_filename != entry.filename or path in pages:
                raise ValueError("invalid or duplicate page name")
            kind = stat.S_IFMT(entry.external_attr >> 16)
            if (
                entry.create_system not in (0, 3)
                or kind not in (0, stat.S_IFREG)
                or entry.external_attr & NON_FILE_FLAGS
                or entry.extra
                or entry.flag_bits
                or entry.compress_type != ZIP_STORED
                or entry.compress_size != entry.file_size
            ):
                raise ValueError("expected a plain stored file")
            total += entry.file_size
            if entry.file_size > 131_072 or total > 524_288:
                raise ValueError("page or site too large")
            body = archive.read(entry)
            if len(body) != entry.file_size:
                raise ValueError("short page")
            body.decode("utf-8")
            pages[path] = TYPES[match[1]], body
    if "/index.html" not in pages:
        raise ValueError("missing index.html")
    return pages


@contextmanager
def preview(data: bytes) -> Iterator[HTTPServer]:
    pages = load_site(data)

    class Handler(BaseHTTPRequestHandler):
        timeout = 1.0

        def log_message(self, format: str, *args: object) -> None:
            pass

        def do_GET(self) -> None:
            path = "/index.html" if self.path == "/" else self.path
            if self.headers.get_all("Host") != [authority] or path not in pages:
                self.send_response(404)
                self.send_header("Content-Length", "0")
                self.end_headers()
                return
            media, body = pages[path]
            self.send_response(200)
            self.send_header("Content-Type", f"{media}; charset=utf-8")
            self.send_header("Content-Length", str(len(body)))
            self.send_header("X-Content-Type-Options", "nosniff")
            self.send_header("Cache-Control", "no-store")
            self.send_header(
                "Content-Security-Policy",
                "sandbox; default-src 'none'; style-src 'self'; base-uri 'none'; form-action 'none'",
            )
            self.end_headers()
            self.wfile.write(body)

    with HTTPServer(("127.0.0.1", 0), Handler) as server:
        host, port = server.server_address
        authority = f"{host}:{port}"
        thread = Thread(target=server.serve_forever, kwargs={"poll_interval": 0.05})
        thread.start()
        try:
            yield server
        finally:
            server.shutdown()
            thread.join()
```

## Example

```python
def fetch(server: HTTPServer, path: str) -> tuple[int, bytes]:
    with closing(HTTPConnection(*server.server_address, timeout=3)) as client:
        client.request("GET", path)
        with client.getresponse() as response:
            return response.status, response.read()


buffer = BytesIO()
with ZipFile(buffer, "w", compression=ZIP_STORED) as archive:
    archive.writestr("index.html", b"<h1>Sample</h1>")
    archive.writestr("note.txt", "caf\u00e9")


class EndTest(Exception):
    pass


try:
    with preview(buffer.getvalue()) as server:
        host, port = server.server_address
        assert host == "127.0.0.1" and port > 0
        assert fetch(server, "/") == (200, b"<h1>Sample</h1>")
        assert fetch(server, "/note.txt") == (200, b"caf\xc3\xa9")
        assert fetch(server, "/missing.txt") == (404, b"")
        raise EndTest
except EndTest:
    pass

assert server.fileno() == -1
```

## Trade-offs and Limitations

The archive cap is 1 MiB. At most 32 entries may contribute up to
128 KiB each and 512 KiB together. The ZIP reader parses directory
metadata before the entry count check. This policy checks the members
visible to that reader, not the entire binary layout. It never writes
archive paths to disk.

Use the numeric loopback address and assigned port in the URL.
Only GET is implemented. The HTTP handler collapses multiple leading
slashes before lookup. It does not strip queries or decode percent
escapes. The server handles one request at a time; even with an
idle timeout a slow client can delay shutdown. Local processes can
read the site. This is neither a sandbox for hostile pages nor a
production web server.

## Related Snippets

<!-- catalog:related:start -->
- [Audit a ZIP Central Directory Without Decompressing Members](../security-privacy/audit-a-bounded-zip-central-directory-without-decompressing-members.md)
- [Read an Archive Subtree with zipfile.Path Without Extraction](../storage-databases/read-an-archive-subtree-with-zipfile-path-without-extraction.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Fixtures](README.md#fixtures)
<!-- catalog:related:end -->
