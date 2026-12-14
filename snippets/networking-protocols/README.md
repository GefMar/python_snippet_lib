# Networking and Protocols

[All categories](../../README.md)

Handle HTTP messages, decode frames and check protocol fields before acting on them.

## Snippets

<!-- catalog:category:start -->
[Clients and pagination](README.md#clients-and-pagination) (8) · [Framing](README.md#framing) (5) · [HTTP caching](README.md#http-caching) (4) · [HTTP headers](README.md#http-headers) (13) · [HTTP messages](README.md#http-messages) (11) · [IP addressing](README.md#ip-addressing) (5) · [Network packets](README.md#network-packets) (14) · [RPC and messaging](README.md#rpc-and-messaging) (3) · [Trace context](README.md#trace-context) (2) · [WebSocket](README.md#websocket) (3)

### Clients and pagination

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Choose Grouped Endpoints with Explicit Random Fairness](choose-grouped-endpoints-with-explicit-random-fairness.md) | algorithm | Choose whether every endpoint or every nonempty group should have the same chance of selection. | load-balancing |
| [Collect Matching Cursor Pages with an Explicit Page Budget](collect-matching-cursor-pages-with-an-explicit-page-budget.md) | pattern | Collect a requested number of matching items across cursor pages while making every successful stop condition explicit. | cursor-pagination |
| [Distinguish Transport Status and Body Failures Across HTTP Checks](distinguish-transport-status-and-body-failures-across-http-checks.md) | recipe | Run a list of HTTP checks in order and report whether each failure came from the transport, the status code or an unexpected body. | status-codes |
| [Iterate Cursor-Paginated Results Lazily](iterate-cursor-paginated-results-lazily.md) | pattern | Hide cursor pagination behind an iterator while keeping page fetches lazy, ordered, and bounded by explicit safety checks. | cursor-pagination |
| [Parse a Three-State JSON Response Envelope](parse-a-bounded-three-state-json-response-envelope.md) | integration | Convert a success, fail or error response into a typed result and freeze the nested values. | json |
| [Release a Pooled Response Connection Only After Clean EOF](release-a-pooled-response-connection-only-after-clean-eof.md) | pattern | Return a borrowed connection to its pool only after consuming a complete response and confirming that reuse is safe. | connection-pooling |
| [Run Ordered HTTP Request and Response Layers Around One Handler](run-ordered-http-request-and-response-layers-around-one-handler.md) | pattern | Run HTTP request layers in order and response layers in reverse around a single call to the terminal handler. | middleware |
| [Set Default Timeouts and Limit Status Retries in a Requests Session](set-default-timeouts-and-limit-status-retries-in-a-requests-session.md) | integration | Give a Requests session a connect and read timeout while limiting automatic status retries to bodyless GET and HEAD requests. | requests, urllib3 |

[Back to topics](README.md#snippets)

### Framing

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Decode Little-Endian Length-Prefixed Frames Across Pauses](decode-little-endian-length-prefixed-frames-across-pauses.md) | recipe | Decode four-byte little-endian lengths and their payloads from arbitrary byte chunks without losing progress when the source pauses. | length-prefix |
| [Encode and Decode One Canonical Size-Capped Netstring](encode-and-decode-one-canonical-size-capped-netstring.md) | recipe | Encode and decode a netstring, rejecting incomplete payloads and noncanonical length prefixes. | netstrings |
| [Parse One Checksum-Valid Ogg Page](parse-one-checksum-valid-bounded-ogg-page.md) | recipe | Use the Ogg lacing table to locate the page body and verify its checksum before returning it. | ogg, struct |
| [Read and Write Size-Capped Varint Frames](read-and-write-size-capped-varint-frames.md) | recipe | Frame byte payloads on a blocking stream with a canonical unsigned LEB128 length while rejecting oversized declarations before reading their bodies. | varint |
| [Read One Async Byte Field with Either Line Feed or NUL Terminator](read-one-bounded-async-byte-field-with-either-line-feed-or-nul-terminator.md) | recipe | Read one byte field that ends at either line feed or NUL while preserving which terminator matched and enforcing a 4,096-byte payload limit. | async-io, asyncio |

[Back to topics](README.md#snippets)

### HTTP caching

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Apply an HTTP Patch Only When a Strong ETag Still Matches](apply-an-http-patch-only-when-a-strong-etag-still-matches.md) | integration | Send a conditional patch with the strong ETag from the preceding read so the server can reject stale updates. | etag |
| [Compute HTTP Current Age and Explicit Freshness from Parsed Metadata](compute-bounded-http-current-age-and-explicit-freshness-from-parsed-metadata.md) | recipe | Compute the age and freshness lifetime of an HTTP response and keep the intermediate values for diagnostics. | freshness |
| [Normalize HTTP Vary to a Wildcard or a Sorted List of Field Names](parse-and-render-a-bounded-http-vary-field-under-a-closed-profile.md) | recipe | Normalize a combined HTTP Vary field to a wildcard or a sorted list of distinct lowercase field names. | vary |
| [Parse Cache-Control Response Headers and Reject Unknown Directives](parse-a-bounded-response-cache-control-field-under-a-closed-profile.md) | recipe | Parse and render a restricted set of response Cache-Control directives, rejecting duplicates and unknown directives. | cache-control |

[Back to topics](README.md#snippets)

### HTTP headers

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Evaluate an HTTP If-None-Match Field Against an Optional Current Entity Tag](evaluate-a-bounded-http-if-none-match-field-against-an-optional-current-entity-tag.md) | recipe | Evaluate an HTTP If-None-Match condition without splitting commas inside quoted entity tags. | etag |
| [Extract Singleton HTTP Headers with Explicit Rules](extract-bounded-singleton-http-headers-with-explicit-rules.md) | recipe | Convert selected HTTP fields to typed values and reject duplicates where a field may occur only once. | duplicate-headers |
| [Negotiate One Supported Content Coding from an Accept-Encoding Field](negotiate-one-supported-content-coding-from-a-bounded-accept-encoding-field.md) | recipe | Negotiate a content coding while distinguishing an absent Accept-Encoding field from an empty one. | accept-encoding |
| [Negotiate One Supported Media Type from an Accept Field](negotiate-one-supported-media-type-from-a-bounded-accept-field.md) | recipe | Select a supported media type from an HTTP Accept field using exact integer quality weights. | content-negotiation |
| [Normalize a Closed HTTP Byte-Range Value into Bounded Half-Open Spans](normalize-a-closed-http-byte-range-value-into-bounded-half-open-spans.md) | recipe | Resolve byte ranges against a known length and merge overlapping or adjacent ranges into half-open spans. | range-requests |
| [Parse a Cookie Request Field Without Collapsing Duplicate Names](parse-a-bounded-cookie-request-field-without-collapsing-duplicate-names.md) | recipe | Parse a strict HTTP Cookie request field into ordered name-value pairs without silently overwriting repeated names. | cookies |
| [Parse an ASCII Media Type Value](parse-a-bounded-ascii-media-type-value.md) | recipe | Parse a media type and its parameters once so callers do not have to reinterpret the raw header. | media-type |
| [Parse and Rank an Accept-Language Value](parse-and-rank-a-bounded-accept-language-value.md) | recipe | Read HTTP Accept-Language preferences without rounding quality weights through binary floating point. | accept-language |
| [Parse and Render HTTP Server-Timing Metrics in Order](parse-and-render-a-bounded-server-timing-field-under-a-closed-profile.md) | recipe | Round-trip ordered Server-Timing metrics through a single canonical text representation. | server-timing, decimal |
| [Parse HTTP Retry-After as Delay Seconds or an IMF-fixdate](interpret-one-bounded-retry-after-value-under-a-closed-modern-sender-profile.md) | recipe | Convert a Retry-After value to a nonnegative delay, accepting decimal seconds or an IMF-fixdate. | retry-after |
| [Parse One RFC 9651 Structured Field Item](parse-one-bounded-rfc-9651-structured-field-item.md) | recipe | Parse an RFC 9651 Structured Field Item from ASCII bytes while preserving its type and parameter order. | structured-fields, decimal |
| [Render One Set-Cookie Field from Explicit Attributes](render-one-bounded-set-cookie-field-from-explicit-attributes.md) | recipe | Render a Set-Cookie field from typed attributes and a value that is already safe to send. | cookies |
| [Verify a SHA-256 HTTP Content-Digest](verify-one-rfc-9530-sha-256-content-digest-under-a-closed-profile.md) | recipe | Check HTTP message content against a single SHA-256 Content-Digest value. | content-digest |

[Back to topics](README.md#snippets)

### HTTP messages

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Build a Canonical HTTP Origin Key](build-a-canonical-http-origin-key.md) | recipe | Normalize an HTTP or HTTPS origin to a host and explicit port while keeping the scheme part of the key. | origin, ipaddress |
| [Build an HTTP Request Target from Typed Segments](build-a-bounded-http-request-target-from-typed-segments.md) | recipe | Build an HTTP request target from path segments, a cursor and sort options without confusing data with URL separators. | request-target |
| [Choose Buffered or Streaming Multipart Encoding from Bounded Parts](choose-buffered-or-streaming-multipart-encoding-from-bounded-parts.md) | integration | Buffer a small multipart form when all lengths are known; otherwise stream it without consuming one-shot inputs during planning. | multipart, itertools |
| [Classify One HTTP/1 Response Body Framing from Validated Metadata](classify-one-http-1-response-body-framing-from-validated-metadata.md) | recipe | Decide how to read an HTTP/1 response body before consuming its first byte. | body-framing |
| [Decode One HTTP/1.1 Chunked Body under a Closed No-Trailers Profile](decode-one-bounded-http-1-1-chunked-body-under-a-closed-no-trailers-profile.md) | recipe | Decode an isolated HTTP/1.1 chunked body, rejecting extensions, trailers and extra data. | chunked-encoding |
| [Encode an HTTP/1.1 Chunked Body for Protocol Tests](encode-a-bounded-http-1-1-chunked-body-for-protocol-tests.md) | recipe | Encode HTTP/1.1 chunked bodies with predictable wire bytes for each chunk boundary. | chunked-encoding |
| [Parse a Percent-Encoded Query String as Strict UTF-8 with Explicit Duplicate Rules](parse-a-bounded-percent-encoded-query-string-as-strict-utf-8-with-explicit-duplicate-rules.md) | recipe | Decode a raw query string into ordered fields with explicit rules for percent escapes and duplicate names. | query-string |
| [Parse One HTTP/2 SETTINGS Frame](parse-one-bounded-http-2-settings-frame.md) | recipe | Parse an HTTP/2 SETTINGS frame while preserving the order of its settings. | http2 |
| [Parse One Printable-ASCII HTTP/1 Field Section with Exact CRLF Framing](parse-one-bounded-printable-ascii-http-1-field-section-with-exact-crlf-framing.md) | recipe | Parse an HTTP/1 field section and reject bare line endings, folded fields and bytes after the terminator. | crlf |
| [Resume a Bounded HTTP Byte Stream with Validated Range Responses](resume-a-bounded-http-byte-stream-with-validated-range-responses.md) | integration | Resume an HTTP download only when the server confirms the same strong ETag and the exact next byte range. | range-requests |
| [Yield Bounded SSE Frames with Serialized Comment Keepalives](yield-bounded-sse-frames-with-serialized-comment-keepalives.md) | integration | Use one async iterator to serialize JSON events and idle keepalives without interleaving Server-Sent Event frames. | server-sent-events, asyncio |

[Back to topics](README.md#snippets)

### IP addressing

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Classify a Pre-Resolved IP Against a CIDR-Zone Snapshot](classify-a-pre-resolved-ip-against-a-bounded-cidr-zone-snapshot.md) | algorithm | Find the zone for a resolved IP address by matching the most specific CIDR prefix. | cidr, ipaddress |
| [Collapse a Same-Family CIDR Set Without Changing Its Address Union](collapse-a-bounded-same-family-cidr-set-without-changing-its-address-union.md) | algorithm | Collapse duplicate, nested and adjacent CIDR blocks without adding or removing any addresses. | cidr, ipaddress |
| [Collapse IPv4-Mapped IPv6 Literals to One Canonical Address Key](collapse-ipv4-mapped-ipv6-literals-to-one-canonical-address-key.md) | recipe | Give an IPv4 address and its IPv4-mapped IPv6 spelling the same lookup key. | ipv6, ipaddress |
| [Parse a Host and Port with Bracketed IPv6](parse-a-bounded-host-and-port-with-bracketed-ipv6.md) | recipe | Parse one conservative host-and-port value without confusing the colons inside an IPv6 literal with a port separator. | ipv6, ipaddress |
| [Subtract a Disjoint CIDR Exclusion Set from One Parent Network](subtract-a-bounded-disjoint-cidr-exclusion-set-from-one-parent-network.md) | algorithm | Subtract reserved CIDR blocks from a parent network and return the smallest equivalent set of remaining networks. | cidr, ipaddress |

[Back to topics](README.md#snippets)

### Network packets

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Compute a 16-Bit Internet Checksum Across Byte Segments](compute-a-16-bit-internet-checksum-across-bounded-byte-segments.md) | algorithm | Compute the Internet checksum over separate byte segments without concatenating them. | checksum, itertools |
| [Compute an RFC 6298 RTO Estimate from Explicit RTT Samples](compute-a-bounded-rfc-6298-rto-estimate-from-explicit-rtt-samples.md) | algorithm | Track the smoothed round-trip time and its variation with the RFC 6298 equations and exact arithmetic. | retransmission, fractions |
| [Decode One DNS Name with Strict Backward Compression Pointers](decode-one-bounded-dns-name-with-strict-backward-compression-pointers.md) | recipe | Read a DNS name as raw labels while restricting compression pointers to earlier offsets. | dns |
| [Encode One Raw-Label DNS Name Without Compression](encode-one-bounded-raw-label-dns-name-without-compression.md) | recipe | Turn raw DNS labels into an uncompressed wire-format name. | dns |
| [Parse One Checksum-Valid IPv4 Packet](parse-one-checksum-valid-bounded-ipv4-packet.md) | recipe | Split an IPv4 packet into validated header fields and payload without reading past its declared length. | ipv4, ipaddress |
| [Parse One Classic PCAP Version 2.4 Capture](parse-one-bounded-classic-pcap-version-2-4-capture.md) | recipe | Use the magic bytes of a classic PCAP 2.4 file to select byte order and timestamp resolution. | pcap, struct |
| [Parse One CoAP UDP Datagram Envelope](parse-one-bounded-coap-udp-datagram-envelope.md) | recipe | Parse a CoAP version 1 UDP datagram into its header, token, options and payload. | coap |
| [Parse One PROXY Protocol Version 1 Line](parse-one-bounded-proxy-protocol-version-one-line.md) | recipe | Extract the advertised endpoints from a PROXY protocol v1 line. | proxy-protocol, ipaddress |
| [Parse One PROXY Protocol Version Two TCP Header Without TLVs](parse-one-bounded-proxy-protocol-version-two-tcp-header-without-tlvs.md) | recipe | Read a TCP endpoint pair from a PROXY protocol v2 header with no TLVs or trailing data. | proxy-protocol, ipaddress |
| [Parse One RFC 8489 STUN Binding Request Envelope](parse-one-bounded-rfc-8489-stun-binding-request-envelope.md) | recipe | Extract the transaction ID and ordered raw attributes from a STUN Binding request. | stun, struct |
| [Reassemble DHCPv4 Options Across Overloaded Fields](reassemble-bounded-dhcpv4-options-across-overloaded-fields.md) | recipe | Combine repeated DHCPv4 options in RFC 3396 order, using option 52 to identify overloaded fields. | dhcp |
| [Reassemble One IPv4 Payload from Decoded Fragments](reassemble-one-bounded-ipv4-payload-from-decoded-fragments.md) | algorithm | Reassemble an IPv4 payload from grouped fragments, rejecting gaps and overlaps. | ipv4 |
| [Split One IPFIX v10 Message into Raw Set Envelopes](split-one-bounded-ipfix-v10-message-into-raw-set-envelopes.md) | recipe | Split an IPFIX version 10 message into Sets without guessing where records end and padding begins. | ipfix, struct |
| [Unwrap One uint32 Serial Around an Explicit Absolute Reference](unwrap-one-uint32-serial-around-an-explicit-absolute-reference.md) | algorithm | Map a wrapping 32-bit serial to the nearest absolute position, returning None when two positions are equally close. | serial-numbers |

[Back to topics](README.md#snippets)

### RPC and messaging

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Dispatch an RPC Envelope Through a Closed Path-to-Codec Registry](dispatch-a-bounded-rpc-envelope-through-a-closed-path-to-codec-registry.md) | integration | Select a trusted RPC decoder by path before dispatching the decoded request to a handler. | rpc |
| [Extract Field Violations from a google.rpc Status Payload](extract-bounded-field-violations-from-a-google-rpc-status-payload.md) | integration | Extract field-level validation errors from a serialized Google RPC status without a live RPC object. | protobuf |
| [Parse an ASCII Mailbox List with email.headerregistry](parse-a-bounded-ascii-mailbox-list-with-email-headerregistry.md) | recipe | Parse an unfolded email address field into ordered mailboxes without splitting quoted display names at commas. | email |

[Back to topics](README.md#snippets)

### Trace context

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Parse and Format a Strict W3C traceparent Version 00 Value](parse-and-format-a-strict-w3c-traceparent-version-00-value.md) | recipe | Parse and format version 00 of the W3C traceparent field, rejecting noncanonical identifiers and reserved flag bits. | traceparent |
| [Update One tracestate Member While Preserving Peer Order](update-one-bounded-tracestate-member-while-preserving-peer-order.md) | recipe | Update a tracestate member without reordering the other entries. | tracestate |

[Back to topics](README.md#snippets)

### WebSocket

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Parse and Render One WebSocket Close Payload](parse-and-render-one-bounded-websocket-close-payload.md) | recipe | Distinguish an empty WebSocket Close payload from a status code with an optional UTF-8 reason. | close-frame |
| [Parse One Complete Unfragmented WebSocket Data Frame Under Role Masking Rules](parse-one-complete-unfragmented-websocket-data-frame-under-role-masking-rules.md) | recipe | Decode an unfragmented WebSocket data frame and check that masking matches the sender's role. | masking |
| [Reassemble One WebSocket Message from Decoded Data Fragments](reassemble-one-bounded-websocket-message-from-decoded-data-fragments.md) | algorithm | Reassemble WebSocket data fragments before decoding text so that a UTF-8 character can span fragments. | fragmentation |

[Back to topics](README.md#snippets)
<!-- catalog:category:end -->
