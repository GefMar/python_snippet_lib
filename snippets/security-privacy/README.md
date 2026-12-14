# Security and Privacy

[All categories](../../README.md)

Check access, handle secrets and constrain untrusted paths and archives.

## Snippets

<!-- catalog:category:start -->
[Archives](README.md#archives) (4) · [Authentication](README.md#authentication) (5) · [Authorization](README.md#authorization) (5) · [Files and paths](README.md#files-and-paths) (6) · [Integrity and keys](README.md#integrity-and-keys) (8) · [Redaction](README.md#redaction) (6)

### Archives

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Audit a ZIP Central Directory Without Decompressing Members](audit-a-bounded-zip-central-directory-without-decompressing-members.md) | recipe | Inspect a ZIP central directory for unsafe names and suspicious sizes without decompressing any members. | zip |
| [Audit Relative POSIX Archive Member Names Under a Closed Policy](audit-bounded-relative-posix-archive-member-names-under-a-closed-policy.md) | recipe | Check decoded archive names against a restricted relative POSIX path grammar before using them on disk. | path-validation |
| [Decompress Exactly One Zlib Stream Under Input and Output Limits](decompress-exactly-one-zlib-stream-under-input-and-output-limits.md) | recipe | Limit compressed input and decompressed output while accepting exactly one zlib stream. | zlib |
| [Decompress One Size-Capped Single Zstandard Frame](decompress-one-size-capped-single-zstandard-frame.md) | recipe | Check the declared size, dictionary requirements and decoder window before decompressing a Zstandard frame. | zstandard |

[Back to topics](README.md#snippets)

### Authentication

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Authenticate Payloads with Versioned HMAC Keys](authenticate-bounded-payloads-with-versioned-hmac-keys.md) | pattern | Authenticate a payload with the key for the current time period and verify older messages with retained keys. | hmac |
| [Create and Verify a Short-Lived HMAC Download URL](create-and-verify-a-short-lived-hmac-download-url.md) | pattern | Sign a time-limited HTTPS download URL that can be used more than once before expiry. | signed-urls, ipaddress |
| [Derive and Verify a Password Record with a Closed scrypt Profile](derive-and-verify-a-bounded-password-record-with-a-closed-scrypt-profile.md) | pattern | Derive a password-verification record with one fixed memory-hard profile so an untrusted stored record cannot choose excessive work factors. | scrypt |
| [Match RFC 6238 SHA-256 TOTP Codes over a Counter Window](match-rfc-6238-sha-256-totp-codes-over-a-bounded-counter-window.md) | recipe | Check an eight-digit TOTP code against the allowed time steps and report every matching counter. | totp |
| [Verify an RFC 7636 S256 PKCE Challenge](verify-an-rfc-7636-s256-pkce-challenge.md) | recipe | Validate an OAuth PKCE verifier and compare its RFC 7636 S256 transformation with an exact unpadded challenge. | pkce |

[Back to topics](README.md#snippets)

### Authorization

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Authorize a Handler Through Explicit Request Extractors](authorize-a-handler-through-explicit-request-extractors.md) | pattern | Check credentials and the requested resource before calling a synchronous handler. | request-validation, functools |
| [Authorize a Principal Against a Closed Route Policy Map](authorize-a-principal-against-a-closed-route-policy-map.md) | recipe | Require a known principal and route to share at least one permission, denying access when either is unknown. | route-matching |
| [Authorize One SQLite SELECT with a Fail-Closed Authorizer](authorize-one-sqlite-select-with-a-fail-closed-authorizer.md) | recipe | Restrict a SQLite SELECT to approved columns and functions using a connection authorizer. | sqlite |
| [Derive an Authentication Host from an Explicit DNS Suffix Policy](derive-an-authentication-host-from-an-explicit-dns-suffix-policy.md) | recipe | Keep a service prefix while moving it to the longest supported DNS suffix of a target host. | dns, ipaddress |
| [Resolve a Relative HTTP Reference under a Same-Origin Policy](resolve-a-bounded-relative-http-reference-under-a-same-origin-policy.md) | recipe | Resolve relative HTTP references while checking that the final URL stays on the original origin. | same-origin, ipaddress |

[Back to topics](README.md#snippets)

### Files and paths

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Audit Symlinks in a Directory Tree](audit-symlinks-in-a-bounded-directory-tree.md) | recipe | Inspect a stable directory without following links and reject any symbolic link whose resolved target is missing or outside the inspected root. | symlinks |
| [Parse Required Contacts and Expiry from an Unsigned security.txt](parse-required-contacts-and-expiry-from-a-bounded-unsigned-security-txt.md) | recipe | Read contact and expiry fields from an unsigned security.txt document without losing field order. | security-txt, expiry |
| [Plan a Notebook Storage Key with Collision Suggestions](plan-a-bounded-notebook-storage-key-with-collision-suggestions.md) | recipe | Choose a namespaced storage key for a notebook upload after checking its relative path and existing keys. | collision-detection |
| [Read One Descriptor-Relative Regular File Without Following Its Final Symlink](read-one-descriptor-relative-regular-file-without-following-its-final-symlink.md) | recipe | Read a regular file by name relative to an open directory without following a final symlink. | symlinks |
| [Resolve a Missing POSIX Path Beneath a Trusted Root](plan-a-bounded-missing-posix-path-beneath-a-trusted-root-with-allow-missing.md) | recipe | Resolve symlinks in the existing part of a future path and reject targets outside a trusted POSIX directory. | path-resolution |
| [Validate a Conservative Unicode Filename Component](validate-a-conservative-unicode-filename-component.md) | recipe | Normalize and validate one user-facing Unicode filename component without treating it as an authorized storage path. | unicode |

[Back to topics](README.md#snippets)

### Integrity and keys

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Audit Parsed Compose Services for Digest-Pinned Images](audit-parsed-compose-services-for-digest-pinned-images.md) | recipe | Flag Compose services whose declared images lack a lowercase SHA-256 digest pin. | container-images |
| [Build and Verify a SHA-256 Merkle Inclusion Proof](build-and-verify-a-bounded-sha-256-merkle-inclusion-proof.md) | recipe | Prove that a particular leaf occupies a given position in a batch without sending all the other leaves. | merkle-tree |
| [Build and Verify an HMAC-SHA-256 Record Chain](build-and-verify-a-bounded-hmac-sha-256-record-chain.md) | pattern | Chain record HMACs to detect changes to the contents or order of a segment of records. | hmac |
| [Derive Key Material with RFC 5869 HKDF-SHA-256](derive-bounded-key-material-with-rfc-5869-hkdf-sha-256.md) | recipe | Derive separate keys for different purposes from the same input material using HKDF-SHA-256. | hkdf |
| [Encrypt a Value with a Versioned AES-GCM Key Envelope](encrypt-a-bounded-value-with-a-versioned-aes-gcm-key-envelope.md) | integration | Encrypt a small value and authenticate the envelope version, purpose and key ID as associated data. | aes-gcm, cryptography |
| [Load an Authenticated Legacy Pickle with Restricted Globals](load-an-authenticated-legacy-pickle-with-restricted-globals.md) | recipe | Never unpickle untrusted data. For a trusted legacy format, authenticate the message before loading and allow only explicitly approved globals. | pickle, hmac |
| [Parse One Canonical OpenSSH Ed25519 Public Key and Compute Its SHA-256 Fingerprint](parse-one-canonical-openssh-ed25519-public-key-and-compute-its-sha-256-fingerprint.md) | recipe | Validate the wire fields of an OpenSSH Ed25519 public key and compute its unpadded SHA-256 fingerprint. | ed25519 |
| [Verify a Bounded Byte Stream Before Returning Its Payload](verify-a-bounded-byte-stream-before-returning-its-payload.md) | recipe | Verify the expected length and SHA-256 digest before releasing bytes assembled from chunks. | sha256 |

[Back to topics](README.md#snippets)

### Redaction

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Derive Collision-Audited Keyed Pseudonyms for Identifiers](derive-collision-audited-keyed-pseudonyms-for-bounded-identifiers.md) | pattern | Create stable pseudonyms for joining records within one purpose and detect collisions within the batch. | pseudonymization |
| [Redact a Printable ASCII Secret with a Bounded Visible Tail](redact-a-printable-ascii-secret-with-a-bounded-visible-tail.md) | recipe | Mask every character of a short secret and reveal only a bounded suffix of longer values while keeping at least eight characters hidden. | masking |
| [Redact Explicit Paths in JSON-Like Data](redact-explicit-paths-in-bounded-json-like-data.md) | recipe | Copy a JSON-like tree, redact the specified paths and report how often each path matched. | json |
| [Redact Userinfo and Selected Query Values in an HTTP URL](redact-userinfo-and-selected-query-values-in-a-bounded-http-url.md) | recipe | Prepare an HTTP or HTTPS URL for logging by removing credentials and fragments and masking selected query values. | query-string, ipaddress |
| [Scan Table Cells Without Retaining Matched Secrets](scan-bounded-table-cells-without-retaining-matched-secrets.md) | recipe | Scan table cells for possible credential assignments and return locations instead of candidate values. | secret-detection |
| [Separate Executable and Redacted Views of a Command Argument Vector](separate-executable-and-redacted-views-of-a-command-argument-vector.md) | pattern | Build a command argument vector alongside a separate display string that masks arguments marked as secret. | command-line, itertools |

[Back to topics](README.md#snippets)
<!-- catalog:category:end -->
