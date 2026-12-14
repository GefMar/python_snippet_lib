---
title: "Decode a Unary gRPC Message by Method and Direction"
snippet_type: integration
use_cases:
  - interoperability
  - serialization
  - validation
tags: [protobuf, grpc, framing]
tested_python:
  - "3.14"
dependencies:
  - name: protobuf
    version: "7.35.1"
related:
  - load-a-bounded-protobuf-descriptor-set-in-dependency-order.md
  - adapt-bounded-json-output-to-a-protobuf-message.md
---

# Decode a Unary gRPC Message by Method and Direction

## Idea and Problem

Choose the request or response message type from a unary method descriptor and decode exactly one uncompressed gRPC envelope.

## When to Use

Start with one complete envelope, a trusted descriptor pool, the exact
case-sensitive method path and a known direction. Request and response schemas
can differ even when the path is identical.

## Implementation

```python
from typing import Literal

from google.protobuf import descriptor_pb2, descriptor_pool, message_factory, wrappers_pb2
from google.protobuf.message import Message


def decode_unary(
    pool: descriptor_pool.DescriptorPool,
    path: str,
    direction: Literal["request", "response"],
    frame: bytes,
) -> Message:
    if type(frame) is not bytes:
        raise TypeError("expected a complete byte string")
    if len(frame) < 5 or frame[0] != 0:
        raise ValueError("expected an uncompressed five-byte header")
    size = int.from_bytes(frame[1:5], "big")
    if size > 65536 or size != len(frame) - 5:
        raise ValueError("invalid payload length")
    parts = path.split("/")
    if len(parts) != 3 or parts[0] or not parts[1] or not parts[2] or "\x00" in path:
        raise ValueError("expected /service/method")
    _, service_name, method_name = parts
    service = pool.FindServiceByName(service_name)
    if service.full_name != service_name:
        raise ValueError("use the exact service name")
    method = service.methods_by_name[method_name]
    if method.name != method_name:
        raise ValueError("use the exact method name")
    if method.client_streaming or method.server_streaming:
        raise ValueError("expected a unary method")
    if direction == "request":
        schema = method.input_type
    elif direction == "response":
        schema = method.output_type
    else:
        raise ValueError("unknown direction")
    message = message_factory.GetMessageClass(schema).FromString(frame[5:])
    if not message.IsInitialized():
        raise ValueError("required fields are missing")
    return message
```

## Example

```python
pool = descriptor_pool.DescriptorPool()
pool.AddSerializedFile(wrappers_pb2.DESCRIPTOR.serialized_pb)
file_spec = descriptor_pb2.FileDescriptorProto(
    name="sample.proto",
    package="sample",
    syntax="proto3",
    dependency=[wrappers_pb2.DESCRIPTOR.name],
)
file_spec.service.add(name="Length").method.add(
    name="Measure",
    input_type=".google.protobuf.StringValue",
    output_type=".google.protobuf.UInt32Value",
)
pool.Add(file_spec)


def wrap(message: Message) -> bytes:
    data = message.SerializeToString()
    return b"\x00" + len(data).to_bytes(4, "big") + data


path = "/sample.Length/Measure"
request_frame = wrap(wrappers_pb2.StringValue(value="pear"))
response_frame = wrap(wrappers_pb2.UInt32Value(value=4))
request = decode_unary(pool, path, "request", request_frame)
response = decode_unary(pool, path, "response", response_frame)
assert request.DESCRIPTOR.full_name == "google.protobuf.StringValue"
assert request.value == "pear"
assert response.DESCRIPTOR.full_name == "google.protobuf.UInt32Value"
assert response.value == 4

for bad in (request_frame[:-1], request_frame + response_frame, b"\x01" + request_frame[1:]):
    try:
        decode_unary(pool, path, "request", bad)
    except ValueError:
        pass
    else:
        raise AssertionError("invalid envelope accepted")
try:
    decode_unary(pool, path + "\x00suffix", "request", request_frame)
except ValueError:
    pass
else:
    raise AssertionError("method name was truncated")
assert decode_unary(pool, path, "response", bytes(5)).value == 0
```

## Trade-offs and Limitations

The five-byte prefix carries a compression flag and a big-endian payload length. The 64 KiB limit applies to the serialized payload, not the memory used by the decoded object. Unknown names raise KeyError and malformed payloads can raise DecodeError. Parsing cannot prove the direction: unknown fields may be ignored. This reads neither HTTP/2 frames nor trailers, does not verify call success and does not implement streaming.

## Related Snippets

<!-- catalog:related:start -->
- [Load a Protobuf Descriptor Set in Dependency Order](load-a-bounded-protobuf-descriptor-set-in-dependency-order.md)
- [Adapt JSON Output to a Protobuf Message](adapt-bounded-json-output-to-a-protobuf-message.md)

[Catalog](../../README.md) / [Configuration and Serialization](README.md) / [Protobuf](README.md#protobuf)
<!-- catalog:related:end -->
