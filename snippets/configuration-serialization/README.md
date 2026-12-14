# Configuration and Serialization

[All categories](../../README.md)

Parse file formats, layer settings and round-trip data without losing information.

## Snippets

<!-- catalog:category:start -->
[Archives and compression](README.md#archives-and-compression) (12) · [Binary formats](README.md#binary-formats) (17) · [CLI and paths](README.md#cli-and-paths) (5) · [Dates and times](README.md#dates-and-times) (6) · [Document formats](README.md#document-formats) (8) · [Expressions and templates](README.md#expressions-and-templates) (7) · [Identifiers and versions](README.md#identifiers-and-versions) (8) · [JSON](README.md#json) (14) · [Media formats](README.md#media-formats) (3) · [Numbers and units](README.md#numbers-and-units) (5) · [Protobuf](README.md#protobuf) (4) · [Rules and schemas](README.md#rules-and-schemas) (8) · [Settings](README.md#settings) (14) · [Text encoding](README.md#text-encoding) (7)

### Archives and compression

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Build a Canonical Binary Prefix Codebook from Declared Byte Code Lengths](build-a-canonical-binary-prefix-codebook-from-declared-byte-code-lengths.md) | algorithm | Assign deterministic binary prefix codes when each byte symbol's code length is already known. | prefix-codes |
| [Build a Deterministic Size-Capped USTAR Archive from Bytes](build-a-deterministic-size-capped-ustar-archive-from-bytes.md) | recipe | Build one reproducible USTAR payload from explicit in-memory files only after proving its final padded size fits a fixed budget. | tar |
| [Build Reproducible ZIP Bytes with Fixed Member Metadata](build-reproducible-zip-bytes-with-fixed-member-metadata.md) | recipe | Create identical ZIP bytes from the same small set of files regardless of mapping insertion order or the time of the build. | zip |
| [Compress and Restore Bytes with Greedy LZ77](encode-and-decode-a-bounded-byte-block-with-a-canonical-greedy-lz77-profile.md) | algorithm | Replace repeated byte substrings with deterministic backward-reference tokens and restore them under one small, fully bounded LZ77 profile. | lz77, itertools |
| [Create Reproducible gzip Bytes with an Explicit Zero Modification Time](create-reproducible-gzip-bytes-with-an-explicit-zero-modification-time.md) | recipe | Remove wall-clock metadata from one bounded in-memory gzip result while keeping the compression settings explicit. | gzip |
| [Decode an Uncompressed TAR into Regular-File Byte Records](decode-a-bounded-uncompressed-tar-into-regular-file-byte-records.md) | recipe | Read a small closed-profile TAR archive into immutable name-and-bytes records without creating filesystem paths. | tar |
| [Decompress Gzip Bytes with an Explicit Output Limit](decompress-gzip-bytes-with-an-explicit-output-limit.md) | recipe | Read gzip bytes without returning more decoded data than the caller's budget allows. | gzip |
| [Derive Deterministic Huffman Code Lengths from Byte Frequencies](derive-deterministic-huffman-code-lengths-from-bounded-byte-frequencies.md) | algorithm | Derive optimal binary prefix-code lengths from exact byte frequencies while making every equal-weight merge deterministic. | huffman, heapq |
| [Encode and Decode Bytes with LZW Code Tuples](encode-and-decode-bounded-bytes-with-a-canonical-lzw-code-tuple-profile.md) | algorithm | Replace repeated byte phrases with codes from an evolving shared dictionary and restore only the canonical code tuple defined by one bounded LZW profile. | lzw |
| [Encode and Decode Bytes with Move-to-Front](transform-and-restore-bounded-bytes-with-a-canonical-move-to-front-profile.md) | algorithm | Replace each byte with its current recency rank under one completely specified, reversible move-to-front transform. | move-to-front |
| [Encode and Decode Bytes with PackBits](encode-and-decode-bounded-bytes-with-a-canonical-packbits-profile.md) | algorithm | Represent a bounded byte string as literal and repeated-byte packets while choosing one deterministic minimum-length encoding. | packbits |
| [Transform and Restore Bytes with a Sentinel-Free Burrows-Wheeler Transform](transform-and-restore-bounded-bytes-with-a-sentinel-free-burrows-wheeler-transform.md) | algorithm | Reorder a byte block so equal contexts tend to become adjacent while retaining one row index that makes the transformation reversible. | burrows-wheeler, itertools |

[Back to topics](README.md#snippets)

### Binary formats

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Decode a Closed Integer Capability Mask with Strict IntFlag Boundaries](decode-a-closed-integer-capability-mask-with-strict-intflag-boundaries.md) | recipe | Decode one nonnegative integer from a closed external schema into canonical single-bit capability names while rejecting every unknown bit. | intflag |
| [Decode Fixed-Endian Signed 16-Bit Samples into a Native Array](decode-fixed-endian-signed-16-bit-samples-into-a-native-array.md) | recipe | Convert an entire signed 16-bit sample block into a compact native array even if the wire byte order differs. | endianness |
| [Decode Fixed-Width Packed Rows with a struct Iterator](decode-fixed-width-packed-rows-with-struct-iter-unpack.md) | recipe | Iterate complete fixed-width binary records without slicing the byte buffer for each row. | struct |
| [Encode a Signed Integer in Its Shortest Big-Endian Two's-Complement Byte String](encode-a-bounded-signed-integer-in-its-shortest-big-endian-twos-complement-byte-string.md) | algorithm | Encode an exact signed integer with the fewest non-empty big-endian two's-complement bytes that preserve its value and sign. | twos-complement |
| [Encode a Sortable Eight-Byte Key for Each Finite Binary64 Float](encode-a-sortable-eight-byte-key-for-each-finite-binary64-float.md) | recipe | Encode finite binary64 floating-point values so bytewise lexicographic order matches numeric order, with negative zero before positive zero. | floating-point, struct |
| [Encode and Decode a Big-Endian Complex Vector with struct](encode-and-decode-a-bounded-big-endian-complex-vector-with-struct.md) | recipe | Encode one bounded vector of finite complex numbers in an explicit big-endian binary profile with a precision tag and exact framing. | struct |
| [Encode and Decode a Non-Negative Integer Tuple with Canonical Golomb–Rice Coding](encode-and-decode-a-bounded-non-negative-integer-tuple-with-canonical-golomb-rice-coding.md) | algorithm | Pack bounded non-negative integers with a fixed Rice parameter while defining one strict, reversible bit representation. | golomb-rice |
| [Encode and Decode Canonical Bencode Under Structural Limits](encode-and-decode-canonical-bencode-under-structural-limits.md) | recipe | Round-trip a small immutable bencode model while rejecting ambiguous spellings and structurally excessive inputs. | bencode |
| [Encode and Decode Canonical Signed 64-Bit LEB128](encode-and-decode-canonical-signed-64-bit-leb128.md) | algorithm | Represent one signed 64-bit integer as canonical signed LEB128 and reject every alternate or incomplete byte spelling. | leb128 |
| [Encode and Decode One Exact-Size Big-Endian Binary Record with struct.Struct](encode-and-decode-one-exact-size-big-endian-binary-record-with-struct.md) | recipe | Compile one fixed binary layout once, validate its complete value ranges, and require exactly one record on decode. | struct |
| [Encode and Decode One Size-Capped COBS Byte Block](encode-and-decode-one-size-capped-cobs-byte-block.md) | algorithm | Represent arbitrary bounded bytes as one canonical zero-free block so a separate zero byte can delimit it on a transport. | cobs, itertools |
| [Encode and Decode RFC 8949 Core Deterministic CBOR Under Structural Limits](encode-and-decode-rfc-8949-core-deterministic-cbor-under-structural-limits.md) | recipe | Round-trip a closed immutable CBOR model while accepting only one bounded core-deterministic encoding. | cbor |
| [Encode and Decode Signed 64-Bit Integers with ZigZag Mapping](encode-and-decode-signed-64-bit-integers-with-zigzag-mapping.md) | algorithm | Map every signed 64-bit integer bijectively to one unsigned 64-bit integer while placing small absolute values near zero. | zigzag |
| [Interleave Two Unsigned Coordinates into a Morton Key](interleave-two-unsigned-coordinates-into-a-morton-key.md) | algorithm | Combine two unsigned grid coordinates into one reversible integer key that sorts cells in Morton order. | morton-code |
| [Pack and Restore Increasing Integers with Elias–Fano](pack-and-restore-a-bounded-strictly-increasing-integer-sequence-with-elias-fano.md) | algorithm | Pack a bounded strictly increasing non-negative integer sequence by separating fixed-width lower bits from monotone upper bits, then restore it after validating the exact canonical layout. | elias-fano |
| [Pack Boolean Values into Bytes and Preserve the Bit Length](pack-and-unpack-a-bounded-boolean-tuple-with-explicit-bit-length.md) | algorithm | Store a bounded Boolean tuple as canonical MSB-first bytes while carrying its exact logical bit length. | bit-packing |
| [Parse and Render an Intel HEX Image Under a Closed Addressing Profile](parse-and-render-a-bounded-intel-hex-image-under-a-closed-addressing-profile.md) | recipe | Validate a bounded Intel HEX32 text and normalize its data records into sorted non-overlapping byte segments that can be rendered canonically. | intel-hex |

[Back to topics](README.md#snippets)

### CLI and paths

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Match Relative POSIX Paths with glob.translate](match-bounded-relative-posix-paths-with-glob-translate.md) | pattern | Classify bounded canonical relative POSIX paths by the first matching segment-aware glob pattern without accessing a filesystem. | glob |
| [Overlay Explicit CLI Boolean Flags on Loaded Settings](overlay-explicit-cli-boolean-flags-on-loaded-settings.md) | recipe | Override loaded boolean settings only when the caller supplies an explicit positive or negative CLI flag. | argparse |
| [Parse a Canonical Empty-Authority File URI into a Native Path](parse-a-canonical-empty-authority-file-uri-into-a-native-path.md) | recipe | Convert one canonical local file URI to a native absolute path without accepting alternate authorities or spellings. | file-uri |
| [Parse CLI Arguments Without Reading sys.argv or Exiting](parse-a-bounded-explicit-cli-argument-tuple-without-reading-sys-argv-or-exiting.md) | recipe | Parse one explicit, size-bounded argument tuple against a fixed command schema without consulting process-global arguments, writing diagnostics, or terminating the interpreter. | argparse |
| [Tokenize a POSIX-Style Argument String Without Expansion](tokenize-a-bounded-posix-style-argument-string-without-expansion.md) | recipe | Turn one small single-line configuration string into an immutable tuple of tokens under one fixed POSIX-style lexical mode. | shlex |

[Back to topics](README.md#snippets)

### Dates and times

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Classify a Naive Local Datetime Against an Explicit ZoneInfo Transition](classify-a-naive-local-datetime-against-an-explicit-zoneinfo-transition.md) | algorithm | Classify one naive local datetime as unique, ambiguous, or nonexistent under the transition rules of one explicit ZoneInfo. | zoneinfo |
| [Convert a Weekday Bitmask to a Canonical Cron Schedule](convert-a-weekday-bitmask-to-a-canonical-cron-schedule.md) | recipe | Translate a checkbox-style weekday bitmask and strict local wall time into one deliberately limited five-field cron representation. | cron |
| [Parse a Closed RFC 3339 Timestamp Subset into an Aware Datetime](parse-a-closed-rfc-3339-timestamp-subset-into-an-aware-datetime.md) | recipe | Parse one bounded timestamp with an explicit UTC designator or numeric offset into an aware datetime under a deliberately closed RFC 3339 subset. | rfc-3339 |
| [Parse and Render a Canonical ISO Week Date](parse-and-render-a-canonical-iso-week-date.md) | recipe | Parse and render an ISO week date without confusing its week-year with its Gregorian year. | iso-week |
| [Parse Compact Durations into timedelta](parse-compact-durations-into-timedelta.md) | recipe | Parse one unsigned ASCII integer and one explicit lowercase unit into a timedelta under a deliberately small grammar. | timedelta |
| [Render Fixed Date Placeholders from an Explicit Anchor](render-fixed-date-placeholders-from-an-explicit-anchor.md) | recipe | Render five fixed ISO date placeholders deterministically from exact date values and an explicit anchor instead of consulting an ambient clock. | placeholders |

[Back to topics](README.md#snippets)

### Document formats

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Canonicalize Trusted Size-Capped XML for Stable UTF-8 Comparison](canonicalize-trusted-size-capped-xml-for-stable-utf-8-comparison.md) | recipe | Canonicalize one small trusted XML string into bounded UTF-8 bytes so equivalent attribute order and empty-element syntax can be compared consistently. | xml |
| [Parse an INI File Without Interpolation and Reject Unknown Fields](parse-a-bounded-ini-document-under-a-closed-no-interpolation-schema.md) | recipe | Parse an INI document without interpolation, rejecting unknown sections, unknown options and unsupported syntax. | ini |
| [Parse an XML Envelope with Closed Variant Dispatch](parse-a-bounded-xml-envelope-with-closed-variant-dispatch.md) | integration | Parse one size-capped XML document into an accepted, action-needed, or rejected immutable value under a closed namespaced grammar. | xml, defusedxml |
| [Parse TOML into an Immutable Typed Tree](parse-bounded-toml-into-an-immutable-typed-tree.md) | recipe | Parse a size-capped TOML document while preserving typed scalars, exact decimal floats, and an immutable canonical table representation. | toml, decimal |
| [Patch One YAML Scalar While Preserving Round-Trip Layout](patch-one-yaml-scalar-while-preserving-round-trip-layout.md) | integration | Update one existing scalar in a bounded YAML mapping while retaining ordinary comments, mapping order, and supported scalar style around that value. | yaml |
| [Report JSON and TOML Syntax Locations Without Echoing Input](report-json-and-toml-syntax-locations-without-echoing-input.md) | recipe | Give an editor a line and column for a configuration error without returning the document or a raw parser message. | syntax-errors |
| [Round-Trip Nullable Strings with CSV and Unquoted Nulls](round-trip-a-bounded-nullable-string-table-with-csv-quote-notnull.md) | recipe | Encode and decode a bounded string table while preserving the difference between None and an empty string in canonical CSV text. | csv |
| [Serialize an INI Mapping Only When It Round-Trips Exactly](serialize-a-bounded-ini-mapping-only-when-it-round-trips-exactly.md) | recipe | Serialize one bounded, ordered INI model only if a fresh parser reconstructs every section, option, value, and ordering choice exactly. | ini |

[Back to topics](README.md#snippets)

### Expressions and templates

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Expand Nested Brace Alternatives](expand-bounded-nested-brace-alternatives.md) | algorithm | Expand a small brace-alternative grammar deterministically while bounding the number of materialized results. | brace-expansion |
| [Parse a Component Options Expression](parse-a-bounded-component-options-expression.md) | algorithm | Parse a small ordered component list with optional integer options under one explicit bounded ASCII grammar. | options |
| [Parse a Flat Placeholder Template](parse-a-bounded-flat-placeholder-template.md) | algorithm | Parse a small text template into immutable literal and placeholder tokens while accepting only declared flat ASCII field names. | placeholders |
| [Parse a Nested Bracket Tree](parse-a-bounded-nested-bracket-tree.md) | algorithm | Parse one small nested bracket document into immutable nodes while preserving the order of text and child-node parts. | brackets |
| [Report Missing Template Variables Before Substitution](report-missing-template-variables-before-substitution.md) | recipe | Report every missing input for a flat string template before producing any rendered output. | placeholders |
| [Substitute Typed Values into a JSON-Like Template](substitute-typed-values-into-a-json-like-template.md) | recipe | Replace exact structural placeholders with already typed JSON-compatible values without parsing values from strings or evaluating expressions. | substitution |
| [Tokenize Simple Expressions Without Skipping Invalid Characters](tokenize-simple-expressions-without-skipping-invalid-characters.md) | recipe | Identify the first unrecognized character in an expression instead of silently resuming at the next valid token. | tokenizer |

[Back to topics](README.md#snippets)

### Identifiers and versions

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Append a Fixed-Width CRC Check to a Human-Readable Identifier](append-a-fixed-width-crc-check-to-a-human-readable-identifier.md) | recipe | Append four canonical base-32 symbols derived from CRC-32 so common transcription errors can be detected before an identifier is accepted. | crc |
| [Derive a Versioned Record Key from Explicit Identity Fields](derive-a-versioned-record-key-from-explicit-identity-fields.md) | algorithm | Hash only an explicit bounded identity projection into a stable record key while keeping mutable metadata outside the key contract. | identity, hashing |
| [Embed a Small Routing Hint in a Random UUIDv8](embed-a-small-routing-hint-in-a-random-uuidv8.md) | recipe | Reserve one to eight custom bits in a UUIDv8 for a small routing hint while filling every remaining custom bit with cryptographically secure randomness. | uuid |
| [Expand an EUI-48 Address Interval](expand-a-bounded-eui-48-address-interval.md) | algorithm | Parse two explicit EUI-48 endpoints, validate the inclusive interval size before allocation, and return every address in one canonical form. | eui-48 |
| [Locate Every Occurrence of Repeated Integer IDs in a Document](locate-every-occurrence-of-repeated-integer-ids-in-a-document.md) | recipe | Report all paths that share the same identifier value, including the first occurrence and any occurrences inside arrays. | indexing |
| [Parse a Canonical UUIDv7 with an Explicit Millisecond Window](parse-a-canonical-uuidv7-with-an-explicit-millisecond-window.md) | recipe | Parse one canonical UUIDv7 and require its embedded Unix-millisecond field to lie inside a caller-supplied inclusive window. | uuid |
| [Parse and Compare Semantic Versions 2.0.0](parse-and-compare-bounded-semantic-versions-2-0-0.md) | recipe | Parse a bounded Semantic Versioning 2.0.0 value without losing its spelling, then compare two values by SemVer precedence. | semver, itertools |
| [Select a Compatible PEP 440 Version with Explicit Prerelease Fallback](select-a-compatible-pep-440-version-with-explicit-prerelease-fallback.md) | recipe | Choose a compatible Python distribution version from a known candidate set while making prerelease fallback explicit. | pep-440 |

[Back to topics](README.md#snippets)

### JSON

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Adapt a Pure Function to Named JSON Input and Output Files](adapt-a-pure-function-to-named-json-input-and-output-files.md) | pattern | Let a function transform named values without knowing their filenames, and check every result before writing the first output. | file-io |
| [Apply an RFC 6902 JSON Patch Atomically to a Detached JSON Tree](apply-a-bounded-rfc-6902-json-patch-atomically-to-a-detached-json-tree.md) | pattern | Apply a bounded RFC 6902 JSON Patch to an already parsed JSON tree while returning a fully detached result or leaving both caller-owned inputs untouched. | json-patch |
| [Apply an RFC 7396 JSON Merge Patch without Mutating Inputs](apply-a-bounded-rfc-7396-json-merge-patch-without-mutating-inputs.md) | pattern | Apply the object-merge and replacement rules of RFC 7396 to already parsed JSON trees while returning a fully detached result. | merge-patch |
| [Decode One JSON Prefix Before an Explicit Separator](decode-one-json-prefix-before-an-explicit-separator.md) | recipe | Decode a leading JSON value and locate its following separator without mistaking punctuation inside a string for framing. | raw-decode, decimal |
| [Derive a Versioned Cache Key from Deterministically Encoded JSON](derive-a-versioned-cache-key-from-deterministically-encoded-bounded-json.md) | algorithm | Validate, copy, and deterministically encode one defaults-expanded JSON-like configuration before deriving a versioned BLAKE2b cache key. | cache-keys |
| [Fingerprint a Set-Like JSON Array Deterministically](fingerprint-a-set-like-json-array-deterministically.md) | algorithm | Fingerprint a strict JSON array as an unordered multiset while preserving duplicate counts and the order of every nested array. | hashing |
| [Keep JSON Number Spellings Distinct from Quoted Text](keep-json-number-spellings-distinct-from-quoted-text.md) | recipe | Compare the original spelling of JSON numbers without confusing a numeric token with a string that contains the same characters. | number-parsing |
| [Migrate One JSON Record to a Current Version](migrate-one-bounded-json-record-to-a-current-version.md) | recipe | Decode one size-capped JSON record under either of two closed schemas and return one frozen current representation. | schema-migration |
| [Normalize a JSON Copy Before Standard Schema Validation](normalize-a-bounded-json-copy-before-standard-schema-validation.md) | integration | Apply trusted adapters to explicit paths in a defensive JSON copy, then validate the normalized document with an unchanged standard schema. | jsonschema |
| [Parse UTF-8 JSON Without Duplicate Object Names or Non-Finite Numbers](parse-bounded-utf-8-json-without-duplicate-object-names-or-non-finite-numbers.md) | recipe | Own the bytes-to-value boundary so duplicate object names, unsafe numbers, malformed text, and oversized trees are rejected before application validation begins. | duplicate-keys |
| [Plan a JSON Reconciliation Under Explicit Path Policies](plan-a-bounded-json-reconciliation-under-explicit-path-policies.md) | pattern | Compare optional current and required desired JSON-object snapshots under a small, explicit path policy. | reconciliation |
| [Prune Empty Values from JSON-Like Data](prune-empty-values-from-json-like-data.md) | recipe | Remove explicitly defined empty values from generated JSON-like data while preserving meaningful falsy scalars and leaving the input untouched. | pruning |
| [Render a Stable Unified Diff for Nested JSON Values](render-a-stable-unified-diff-for-nested-json-values.md) | recipe | Flatten nested JSON into deterministic, type-preserving path lines before rendering a compact unified diff for human review. | difflib |
| [Resolve a Plain JSON Pointer](resolve-a-bounded-plain-json-pointer.md) | recipe | Decode one bounded plain JSON Pointer and follow its tokens through already-validated JSON-like containers without copying the selected value. | json-pointer |

[Back to topics](README.md#snippets)

### Media formats

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Extract Uncompressed PCM Frames from an In-Memory WAV](extract-bounded-uncompressed-pcm-frames-from-an-in-memory-wav.md) | recipe | Extract metadata and canonical raw little-endian PCM frame bytes from one bounded in-memory WAV using the standard library's format parser. | wav |
| [Inspect a Native FLAC Metadata Prefix without Decoding Audio](inspect-a-bounded-native-flac-metadata-prefix-without-decoding-audio.md) | recipe | Locate and inventory a complete native FLAC metadata prefix inside a bounded byte window without interpreting metadata payloads or decoding audio frames. | flac |
| [Inspect PNG Critical-Chunk Structure without Decompressing Pixels](inspect-bounded-png-critical-chunk-structure-without-decompressing-pixels.md) | recipe | Inspect the critical-chunk structure and checksums of a bounded PNG byte string without constructing or decompressing a decoded pixel buffer. | png |

[Back to topics](README.md#snippets)

### Numbers and units

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Convert Decimal Values to Exact Minor Units](convert-decimal-values-to-exact-minor-units.md) | recipe | Convert a finite decimal value to an integer at an explicitly supplied scale without rounding or depending on ambient precision. | decimal |
| [Parse Explicit Decimal and Binary Byte Sizes](parse-explicit-decimal-and-binary-byte-sizes.md) | recipe | Parse case-sensitive decimal and binary unit suffixes into an exact non-negative integer number of bytes. | byte-sizes, decimal |
| [Render a Finite Decimal in Canonical Plain Notation](render-a-finite-decimal-in-canonical-plain-notation.md) | recipe | Render a bounded finite decimal value as one context-independent plain ASCII representation without exponent notation or insignificant fractional zeroes. | decimal |
| [Resolve an Absolute or Percentage Limit](resolve-an-absolute-or-percentage-limit.md) | recipe | Resolve one strict configuration value as either an absolute count or a percentage of a known non-negative total. | percentages, decimal |
| [Round Trip Finite Floats with Canonical Hexadecimal Text](round-trip-finite-floats-with-canonical-hexadecimal-text.md) | recipe | Represent a finite Python float as exact hexadecimal text for a record that must retain every stored bit of a numeric value. | floating-point |

[Back to topics](README.md#snippets)

### Protobuf

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Adapt JSON Output to a Protobuf Message](adapt-bounded-json-output-to-a-protobuf-message.md) | integration | Validate one already-captured JSON byte string before adapting its sole object into a fresh Protobuf message. | json |
| [Decode a Unary gRPC Message by Method and Direction](decode-one-unary-protobuf-frame-by-method-and-direction.md) | integration | Choose the request or response message type from a unary method descriptor and decode exactly one uncompressed gRPC envelope. | grpc, framing |
| [Load a Protobuf Descriptor Set in Dependency Order](load-a-bounded-protobuf-descriptor-set-in-dependency-order.md) | integration | Validate one closed, bounded Protobuf descriptor set before loading its files into a fresh private pool in stable dependency order. | descriptors, heapq |
| [Plan Trusted Field Adapters from Registered Protobuf Options](plan-trusted-field-adapters-from-registered-protobuf-options.md) | integration | Read a registered custom field option into a bounded immutable adapter plan without turning descriptor metadata into executable plugin loading. | field-options |

[Back to topics](README.md#snippets)

### Rules and schemas

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Build an Ordered Rule Pipeline from JSON Settings](build-a-bounded-ordered-rule-pipeline-from-closed-json-configuration.md) | pattern | Compile duplicate-free bounded JSON into an immutable ordered pipeline whose versioned rules and scalar parameters come from one explicit trusted registry. | rule-engine |
| [Evaluate a Boolean Tag Expression with an AST Allowlist](evaluate-a-bounded-boolean-tag-expression-with-an-ast-allowlist.md) | algorithm | Evaluate a tiny boolean tag language by validating and walking Python's expression AST without executing compiled code. | ast |
| [Evaluate Boolean Rules from a JSON Tree](evaluate-a-bounded-boolean-rule-tree-from-closed-json.md) | pattern | Turn a small JSON tree into immutable Boolean nodes only after validating every operator and predicate argument against a closed trusted registry. | json |
| [Evaluate Salted Percentage Rollouts with Integer Buckets](evaluate-salted-percentage-rollouts-with-integer-buckets.md) | algorithm | Make a repeatable percentage-rollout decision by hashing a bounded subject and public namespace into an integer bucket, then testing one half-open bucket range. | feature-flags |
| [Expand a Plan Matrix with Explicit Target Overrides](expand-a-bounded-plan-matrix-with-explicit-target-overrides.md) | algorithm | Expand closed immutable templates into ordered plans while applying an exact target override only after base options and axis bindings. | matrix-expansion, itertools |
| [Load an Allocation Rule with Marshmallow Cross-Field Validation](load-a-bounded-allocation-rule-with-marshmallow-cross-field-validation.md) | integration | Load one closed allocation-rule mapping through strict Marshmallow fields, deterministic cross-field validation, and a frozen result type. | marshmallow |
| [Match a Client Against a Platform Availability Rule](match-a-client-against-a-bounded-platform-availability-rule.md) | recipe | Evaluate one immutable client description against bounded data-only platform, version, authentication, and tag constraints while returning ordered blocking reasons. | platform-matching |
| [Project Complete Artifact Bundles into Closed Tagged Views](project-complete-artifact-bundles-into-closed-tagged-views.md) | recipe | Validate a bounded tuple of complete immutable artifact bundles, then project their passive byte payloads into frozen views for every member of a closed tag enum. | enum |

[Back to topics](README.md#snippets)

### Settings

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Decode a Prefixed Environment Snapshot under an Explicit Typed Schema](decode-a-bounded-prefixed-environment-snapshot-under-an-explicit-typed-schema.md) | recipe | Decode one caller-supplied environment snapshot through a small prefix-scoped schema without reading process-global state or exposing invalid values in errors. | environment-variables |
| [Elide Nested Mapping Values That Match Explicit Defaults](elide-nested-mapping-values-that-match-explicit-defaults.md) | recipe | Store only the type-sensitive differences between a complete JSON mapping and explicit defaults, then reconstruct an independent complete document from the same defaults. | defaults |
| [Get Nested Values with a Validated Dot Path](get-nested-values-with-a-validated-dot-path.md) | recipe | Resolve a small dot-path grammar against JSON-like mappings and lists while keeping missing values distinct from malformed paths. | dot-paths |
| [Load Settings in Dependency Order](resolve-bounded-configuration-through-dependent-adapters.md) | pattern | Activate a closed set of configuration adapters only when their declared option dependencies have already been produced, then publish one immutable mapping after complete success. | dependency-graph |
| [Merge Nested Configuration with an Explicit Delete Sentinel](merge-nested-configuration-with-an-explicit-delete-sentinel.md) | recipe | Merge nested configuration mappings while distinguishing deletion from ordinary values such as None, false, zero, and an empty mapping. | delete-sentinel |
| [Merge Nested Mappings Without Mutating Inputs](merge-nested-mappings-without-mutating-inputs.md) | recipe | Merge nested dictionaries without changing either input, replacing lists by default or moving the incoming items to the end. | deep-merge |
| [Merge Ordered Nodes with Qualified Tombstones](merge-bounded-ordered-nodes-with-qualified-tombstones.md) | algorithm | Merge two bounded immutable ordered node trees by qualified sibling identity while applying exact tombstones without changing either input. | tombstones |
| [Normalize Named Options with Explicit Default Semantics](normalize-bounded-named-options-with-explicit-default-semantics.md) | recipe | Normalize a closed mapping of named scalar options only after validating a complete ordered schema with explicit missing, default, and nullable semantics. | defaults |
| [Overlay Typed Sections Without Losing Explicit Empty Values](overlay-typed-sections-without-losing-explicit-empty-values.md) | recipe | Apply an optional update to a typed section, inheriting missing values but replacing a supplied dictionary as a whole. | overrides |
| [Reject Unknown Options with Conservative Typo Suggestions](reject-unknown-options-with-conservative-typo-suggestions.md) | recipe | Reject every unknown option name while attaching a small deterministic typo hint when one allowed name is sufficiently similar. | typo-suggestions, difflib |
| [Resolve a Configuration Fragment Graph](resolve-a-bounded-configuration-fragment-graph.md) | algorithm | Resolve a closed graph of already-parsed configuration fragments only after validating the entire graph and a conservative expansion-work budget. | dependency-graph |
| [Resolve Configuration Layers with Winner Provenance](resolve-bounded-configuration-layers-with-winner-provenance.md) | recipe | Overlay a small ordered set of flat configuration mappings while retaining the exact layer that supplied every winning value. | precedence |
| [Resolve Declared Input Paths from an Explicit Execution Mode](resolve-declared-input-paths-from-an-explicit-execution-mode.md) | pattern | Select one complete immutable input snapshot from a closed execution mode, then return frozen path bindings in declared-name order. | paths |
| [Scope Live Configuration Overrides with ChainMap](scope-live-configuration-overrides-with-chainmap.md) | idiom | Add one local layer of settings without copying the parent mappings or overwriting their values. | chainmap |

[Back to topics](README.md#snippets)

### Text encoding

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Decode a Unicode Export by Its Longest Byte Order Mark](decode-a-unicode-export-by-its-longest-byte-order-mark.md) | recipe | Select a strict Unicode decoder by matching the longest permitted byte order mark first. | byte-order-mark |
| [Decode Canonical Unpadded Base64url Under Encoded and Decoded Byte Limits](decode-canonical-unpadded-base64url-under-encoded-and-decoded-byte-limits.md) | recipe | Decode one exact non-empty ASCII string only when it is the canonical unpadded base64url representation of bounded bytes. | base64url |
| [Decode One Strict UTF-8 Stream Across Arbitrary Byte Chunks](decode-one-bounded-strict-utf-8-stream-across-arbitrary-byte-chunks.md) | recipe | Decode one bounded UTF-8 stream without treating byte-chunk boundaries as character boundaries. | utf-8 |
| [Encode and Decode a Canonical Size-Capped RFC 7468 Textual Block Under a Closed Profile](encode-and-decode-a-canonical-size-capped-rfc-7468-textual-block-under-a-closed-profile.md) | recipe | Encode or decode one non-empty bounded payload using a deliberately canonical RFC 7468 textual block with an explicitly expected label. | base64 |
| [Encode and Decode a Full-Block Z85 Frame](encode-and-decode-a-bounded-full-block-z85-frame.md) | recipe | Encode and decode one bounded Z85 frame while accepting only complete binary and textual blocks. | z85 |
| [Register and Unregister a Single-Byte Charmap Codec](register-and-unregister-a-bounded-single-byte-charmap-codec.md) | integration | Temporarily expose a complete reversible single-byte character map through Python's standard codec lookup and text I/O interfaces. | codecs |
| [Round Trip Mixed UTF-8 Bytes with surrogateescape](round-trip-mixed-utf-8-bytes-with-surrogateescape.md) | idiom | Edit known Unicode text in a byte record while round-tripping undecodable UTF-8 bytes that were not changed. | surrogateescape |

[Back to topics](README.md#snippets)
<!-- catalog:category:end -->
