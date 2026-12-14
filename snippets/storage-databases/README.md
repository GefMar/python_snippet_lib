# Storage and Databases

[All categories](../../README.md)

Query SQLite, load PostgreSQL tables and update files without losing prior state.

## Snippets

<!-- catalog:category:start -->
[Archives and checksums](README.md#archives-and-checksums) (6) · [Database writes](README.md#database-writes) (5) · [Files and paths](README.md#files-and-paths) (15) · [Snapshots and retention](README.md#snapshots-and-retention) (13) · [SQLite files](README.md#sqlite-files) (6) · [SQLite queries](README.md#sqlite-queries) (12) · [SQLite schema](README.md#sqlite-schema) (6) · [SQLite transactions](README.md#sqlite-transactions) (10) · [Streams and buffers](README.md#streams-and-buffers) (11)

### Archives and checksums

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Append Complete Gzip Members to a Borrowed Binary Stream](append-complete-gzip-members-to-a-borrowed-binary-stream.md) | recipe | Append a new batch of compressed bytes without recompressing earlier batches or closing the destination. | gzip |
| [Combine zlib CRC-32 Values for Concatenated Byte Segments](combine-zlib-crc-32-values-for-concatenated-byte-segments.md) | algorithm | Combine two zlib CRC-32 checksums using the length of the second segment instead of rereading either segment. | crc32 |
| [Fingerprint a Flat File Set with Framed SHA-256](fingerprint-a-bounded-flat-file-set-with-framed-sha-256.md) | recipe | Fingerprint a flat directory with SHA-256 using a stable order and explicit boundaries between names and contents. | sha256 |
| [Read an Archive Subtree with zipfile.Path Without Extraction](read-an-archive-subtree-with-zipfile-path-without-extraction.md) | recipe | Read just the text files immediately inside a ZIP directory even if the archive has no explicit directory entries. | zip |
| [Read Every Named ZIP Member by ZipInfo When Names Repeat](read-every-named-zip-member-by-zipinfo-when-names-repeat.md) | recipe | Read every ZIP member with an exact matching name, including repeated names, in archive order. | zip |
| [Recover a Verified Prefix from a Bounded CRC-Framed Byte Log](recover-a-verified-prefix-from-a-bounded-crc-framed-byte-log.md) | recipe | Recover complete records from an append-only byte log that ends in a partial frame. | checksums |

[Back to topics](README.md#snippets)

### Database writes

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Audit a Transaction Schedule for Conflict Serializability](audit-a-bounded-transaction-schedule-for-conflict-serializability.md) | algorithm | Find a serial order equivalent to a transaction schedule or show a cycle of conflicting operations. | serializability, heapq |
| [Plan Parameterized Backfill Statements by Date Window](plan-bounded-parameterized-backfill-statements-by-date-window.md) | pattern | Prepare named SQL parameters for each day of a backfill without rewriting the statements. | backfill |
| [Plan Table Initialization and Ordered Row Batches](plan-bounded-table-initialization-and-ordered-row-batches.md) | pattern | Check the target schema and every input row before planning table creation and insert batches. | batching |
| [Project a Dataclass into a Validated Insert Row](project-a-dataclass-into-a-validated-insert-row.md) | recipe | Build an insert row from marked dataclass fields in declaration order after validating all column metadata. | dataclasses |
| [Stream PostgreSQL COPY into Staging and Upsert Newer Revisions](stream-postgresql-copy-into-staging-and-upsert-newer-revisions.md) | integration | Stream rows into a temporary PostgreSQL table, choose the highest revision per key and update the target only when the incoming revision is newer. | postgresql, psycopg |

[Back to topics](README.md#snippets)

### Files and paths

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Build a File Manifest with Internal Symlink Aliases](build-a-bounded-file-manifest-with-internal-symlink-aliases.md) | recipe | Build a directory manifest that distinguishes regular files from symbolic links to those files. | manifests, itertools |
| [Check Whether a Generated File Is Older Than Its Inputs](check-whether-a-generated-file-is-older-than-its-inputs.md) | recipe | Decide whether an output needs rebuilding by comparing its modification time with those of its declared inputs. | timestamps |
| [Compare Apparent Sizes of Two File-Tree Snapshots](compare-bounded-apparent-sizes-of-two-file-tree-snapshots.md) | recipe | Compare two directory snapshots to find which files and parent directories changed in apparent size. | disk-usage |
| [Compare Two Stable Regular Files by Content in Bounded Memory](compare-two-stable-regular-files-by-content-in-bounded-memory.md) | recipe | Compare the full contents of two stable regular files without loading them into memory or relying on cached file metadata. | file-comparison |
| [Decide Whether to Rebuild from a Versioned File Manifest](decide-whether-to-rebuild-from-a-versioned-file-manifest.md) | recipe | Reuse a generated artifact only when it is present and its saved manifest matches both the current builder version and every named file dependency. | manifests |
| [Group Hard-Linked Names in One POSIX Directory](group-hard-linked-names-in-one-posix-directory.md) | recipe | Find which regular-file names in one directory refer to the same filesystem object without reading file contents. | hard-links |
| [List an Open POSIX Directory After Its Path Is Replaced](list-an-open-posix-directory-after-its-path-is-replaced.md) | recipe | Keep listing the same local directory when a new directory takes over its old pathname. | file-descriptors |
| [Locate the First Differing Byte in Two Files](locate-the-first-differing-byte-in-two-files.md) | recipe | Find the first byte offset where two binary files disagree, including the point where a shorter file ends. | file-comparison |
| [Map a Namespaced POSIX Path Beneath a Logical Local Root](map-a-namespaced-posix-path-beneath-a-logical-local-root.md) | recipe | Translate a path between POSIX directory roots while keeping its relative suffix. | posix-paths |
| [Plan a Named POSIX Layout Under Explicit Roots](plan-a-bounded-named-posix-layout-under-explicit-roots.md) | algorithm | Plan an ordered set of related POSIX paths from named roots and roles. | posix-paths |
| [Plan Collision-Free Renames in a Flat File Namespace](plan-collision-free-renames-in-a-bounded-flat-file-namespace.md) | algorithm | Order a set of renames so none overwrites an occupied name, using a temporary name to break cycles. | renaming |
| [Publish a New POSIX File Without Replacement and Sync Directory Entries](publish-a-new-posix-file-without-replacement-and-sync-directory-entries.md) | recipe | Publish a new file without overwriting an existing path and synchronize the directory after linking and cleanup. | atomic-writes |
| [Replace a File Atomically with a Sibling Temporary File](replace-a-file-atomically-with-a-sibling-temporary-file.md) | recipe | Write and synchronize a sibling temporary file before replacing the target so readers never observe partially written content. | atomic-writes |
| [Report Missing and Extra POSIX Permission Bits Without Changing a File](report-missing-and-extra-posix-permission-bits-without-changing-a-file.md) | recipe | Find both missing and unexpected read, write, and execute bits in a POSIX mode snapshot. | permissions |
| [Suggest One-to-One File Content Matches Between Removed and Added Paths](suggest-one-to-one-file-content-matches-between-removed-and-added-paths.md) | recipe | Pair vanished and newly discovered paths when their content signature matches exactly once on each side of a snapshot comparison. | file-comparison |

[Back to topics](README.md#snippets)

### Snapshots and retention

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Build and Apply a Deterministic Mapping Delta](build-and-apply-a-deterministic-mapping-delta.md) | algorithm | Describe mapping changes as sorted assignments and deletions that can be applied to a shallow copy. | delta-encoding |
| [Cache a JSON Snapshot Across Runs with an Explicit Expiry](cache-a-json-snapshot-across-runs-with-an-explicit-expiry.md) | recipe | Reuse a saved list of identifiers between runs until its recorded age reaches a caller-defined limit. | caching |
| [Decide Whether to Restore a Versioned Snapshot](decide-whether-to-restore-a-versioned-snapshot.md) | algorithm | Compare snapshot identities before opening an archive or writing restored files. | snapshot-restore |
| [Plan an Incremental Cumulative Snapshot from Partition Dates](plan-an-incremental-cumulative-snapshot-from-partition-dates.md) | algorithm | Identify which daily partitions to apply after the latest cumulative snapshot. | incremental-snapshots, itertools |
| [Plan Mark-and-Sweep Garbage Collection for a Content-Addressed Object Graph](plan-mark-and-sweep-garbage-collection-for-a-bounded-content-addressed-object-graph.md) | algorithm | Trace objects reachable from retained roots and list the remaining objects as collection candidates. | garbage-collection |
| [Plan Verified Staged Partition Publication](plan-verified-staged-partition-publication.md) | algorithm | Decide which partitions to publish, skip or investigate without letting one conflict block the others. | staging |
| [Select Elapsed-Time Coverage Anchors from Snapshots](select-elapsed-time-coverage-anchors-from-bounded-snapshots.md) | algorithm | Keep a set of snapshots so every skipped snapshot has a newer or equally recent representative within the allowed time gap. | retention-policy |
| [Select Expired Backup Names with Strict UTC Timestamps](select-expired-backup-names-with-strict-utc-timestamps.md) | recipe | Classify backups by the UTC timestamp in each filename without consulting filesystem metadata. | backup, itertools |
| [Select Snapshot Representatives by UTC Calendar Buckets](select-snapshot-representatives-by-utc-calendar-buckets.md) | algorithm | Choose the newest snapshot for each populated UTC day, ISO week and month covered by a retention policy. | retention-policy |
| [Split a Half-Open UTC Range Across Ordered Storage Tiers](split-a-half-open-utc-range-across-ordered-storage-tiers.md) | algorithm | Split a time range at storage cutovers so each instant belongs to exactly one query interval. | storage-tiers |
| [Store Bytes by Their Content Digest](store-bytes-by-their-content-digest.md) | recipe | Store identical payloads at the same path by using the SHA-256 digest as the storage key. | content-addressing |
| [Validate a Chunk Manifest Before a Conditional Version Switch](validate-a-bounded-chunk-manifest-before-a-conditional-version-switch.md) | pattern | Validate staged chunks against a manifest before proposing a conditional switch to the new version. | manifests |
| [Validate a Stage-Verify-Pointer-Switch Log](validate-a-bounded-stage-verify-pointer-switch-log.md) | pattern | Replay a publication log to reject out-of-order staging, verification or activation and stale pointer updates. | state-machine |

[Back to topics](README.md#snippets)

### SQLite files

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Clone an In-Memory SQLite Fixture with Connection.backup](clone-a-bounded-in-memory-sqlite-fixture-with-connection-backup.md) | recipe | Copy an in-memory SQLite fixture into an independent connection under explicit page and byte limits. | backup, sqlite |
| [Inspect a SQLite Database Header from In-Memory Bytes](inspect-a-bounded-sqlite-database-header-from-in-memory-bytes.md) | recipe | Inspect the first 100 bytes of a SQLite database to read selected header fields and check their consistency. | file-header |
| [Inspect the Checksum-Valid Prefix of a SQLite WAL Image](inspect-the-checksum-valid-prefix-of-a-bounded-sqlite-wal-image.md) | recipe | Find where the valid checksum chain ends in a SQLite WAL and where the last committed transaction ends. | wal |
| [Open a Verified Read-Only SQLite Connection Under a Closed Hardening Profile](open-a-verified-read-only-sqlite-connection-under-a-closed-hardening-profile.md) | recipe | Open an existing SQLite file read-only and verify the connection settings before handing it to the caller. | read-only, sqlite |
| [Read and Write SQLite BLOB Slices with blobopen](read-and-write-bounded-sqlite-blob-slices-with-blobopen.md) | pattern | Read or overwrite a slice of a fixed-size SQLite BLOB without loading the entire value or committing the transaction. | blob-io, sqlite |
| [Restore Independent In-Memory SQLite Fixtures from One Trusted Byte Snapshot](restore-independent-in-memory-sqlite-fixtures-from-one-trusted-byte-snapshot.md) | recipe | Build a SQLite fixture once, close its source connection, and restore independent copies for tests. | fixtures, sqlite |

[Back to topics](README.md#snippets)

### SQLite queries

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Batch a SQLite IN Query Under the Connection Bind Limit](batch-a-sqlite-in-query-under-the-connection-bind-limit.md) | recipe | Look up a finite set of IDs in SQLite without exceeding the active connection's statement parameter limit. | bind-parameters, sqlite |
| [Compare SQLite Row Multiplicities with a Signed Union](compare-sqlite-row-multiplicities-with-a-signed-union.md) | recipe | Find which rows occur more or less often in two SQLite tables even when neither side has unique rows. | multiset-difference, sqlite |
| [Compile a T-String into SQLite Qmark SQL and Parameters](compile-a-bounded-t-string-into-sqlite-qmark-sql-and-parameters.md) | pattern | Bind the values interpolated in a trusted Python t-string as SQLite parameters rather than SQL text. | t-strings, sqlite |
| [Execute a Trusted SQLite Query Under Progress-Callback and Row Caps](execute-a-trusted-sqlite-query-under-progress-callback-and-row-caps.md) | recipe | Run a trusted SQLite query with separate limits on execution progress, result dimensions and value sizes. | progress-handler, sqlite |
| [Find Reachable Vertices with a Recursive SQLite CTE](find-reachable-vertices-with-a-recursive-sqlite-cte.md) | recipe | Find the vertices reachable from one start in a directed graph stored in SQLite, including when the graph contains cycles. | recursive-cte, sqlite |
| [Find Unassigned SQLite Records When Child Keys Can Be Null](find-unassigned-sqlite-records-when-child-keys-can-be-null.md) | recipe | Find parent rows with no matching child even when some children have no parent assigned. | null-handling, sqlite |
| [Group Consecutive Activity Days per Key in SQLite](group-consecutive-activity-days-per-key-in-sqlite.md) | recipe | Collapse duplicate events into inclusive runs of consecutive active days for each key. | window-functions, sqlite |
| [Group SQLite Console Lines into Lexically Complete Batches Without Execution](group-bounded-sqlite-console-lines-into-lexically-complete-batches-without-execution.md) | recipe | Collect complete SQLite statements from console lines while keeping an unfinished tail for the next prompt. | sql-parsing, sqlite |
| [Match a Literal Prefix with SQLite LIKE and an Explicit Escape](match-a-literal-prefix-with-sqlite-like-and-an-explicit-escape.md) | recipe | Find labels that start with a supplied prefix without letting characters inside it act as wildcards. | like, sqlite |
| [Page Bounded SQLite Rows with a Composite Keyset Cursor](page-bounded-sqlite-rows-with-a-composite-keyset-cursor.md) | pattern | Page through a SQLite table by the last sort key and ID instead of skipping all previous rows. | keyset-pagination, sqlite |
| [Reject Ambiguous SQLite Row Aliases Before Fetching](reject-ambiguous-sqlite-row-aliases-before-fetching.md) | pattern | Check a SQLite result's column names before reading any rows by name. | column-aliases, sqlite |
| [Sum Only Earlier Timestamp Groups in SQLite](sum-only-earlier-timestamp-groups-in-sqlite.md) | recipe | Give every observation the total for its key strictly before its timestamp, even when several rows share that time. | window-functions, sqlite |

[Back to topics](README.md#snippets)

### SQLite schema

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Audit Existing SQLite Foreign Key Violations Without Changing Enforcement](audit-existing-sqlite-foreign-key-violations-without-changing-enforcement.md) | testing-technique | Find existing foreign key violations in SQLite while preserving the connection's enforcement setting. | foreign-keys, sqlite |
| [Audit One SQLite Table Against an Exact Ordered Column Contract](audit-one-sqlite-table-against-an-exact-ordered-column-contract.md) | testing-technique | Compare the declared columns of a SQLite table with an expected layout without changing the database. | schema-validation, sqlite |
| [Enable SQLite Foreign Keys Before Starting Managed Transactions](enable-sqlite-foreign-keys-before-starting-managed-transactions.md) | recipe | Enable and verify SQLite foreign key enforcement before handing a new connection to code that uses managed transactions. | foreign-keys, sqlite |
| [Enforce Normalized Label Uniqueness with a Deterministic SQLite Function](enforce-normalized-label-uniqueness-with-a-deterministic-sqlite-function.md) | pattern | Keep the original spelling of a label while enforcing uniqueness under an explicit text normalization rule. | user-defined-functions, sqlite |
| [Enforce One Active SQLite Row per Key with a Partial Unique Index](enforce-one-active-sqlite-row-per-key-with-a-partial-unique-index.md) | pattern | Keep an assignment history while letting SQLite enforce at most one active assignment per resource. | unique-index, sqlite |
| [Plan an Additive SQLite Column Projection](plan-an-additive-sqlite-column-projection.md) | recipe | Build a SQLite projection that preserves existing columns and supplies defaults for newly added columns. | migrations |

[Back to topics](README.md#snippets)

### SQLite transactions

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Claim the Oldest Pending SQLite Job in One Statement](claim-the-oldest-pending-sqlite-job-in-one-statement.md) | recipe | Select and mark one pending job without leaving a gap between a separate read and write. | job-queue, sqlite |
| [Commit One SQLite Item Mutation and Its Checkpoint Atomically](commit-one-sqlite-item-mutation-and-its-checkpoint-atomically.md) | pattern | Put one item's local database mutation and its processed checkpoint in the same SQLite transaction so neither can commit alone. | checkpoints, sqlite |
| [Compare and Swap a Versioned SQLite Setting with One Conditional Update](compare-and-swap-a-versioned-sqlite-setting-with-one-conditional-update.md) | recipe | Replace a SQLite setting only when its stored version still matches the version previously observed by the caller. | compare-and-swap, sqlite |
| [Compare Direct and Triggered SQLite Row Changes for One Write](compare-direct-and-triggered-sqlite-row-changes-for-one-write.md) | testing-technique | Compare the rows touched by one SQLite update with the connection's broader change count to see the effects of a known trigger. | triggers, sqlite |
| [Hold One SQLite WAL Read Snapshot Across Multiple Queries](hold-one-sqlite-wal-read-snapshot-across-multiple-queries.md) | pattern | Read several related results from a single SQLite snapshot while another connection continues to commit writes. | wal, sqlite |
| [Recognize a Stale SQLite WAL Write Upgrade by Its Extended Error Code](recognize-a-stale-sqlite-wal-write-upgrade-by-its-extended-error-code.md) | recipe | Recognize when a SQLite transaction is too old to become a writer and needs a new snapshot. | wal, sqlite |
| [Refresh a SQLite Read Cache After External Commits](refresh-a-sqlite-read-cache-after-external-commits.md) | pattern | Reuse an in-memory snapshot of a small SQLite table until another connection commits a change to the database. | cache-invalidation, sqlite |
| [Replace a Complete SQLite Cache Snapshot with a Generation](replace-a-complete-bounded-sqlite-cache-snapshot-with-a-generation.md) | pattern | Refresh a SQLite lookup cache in one transaction after validating the complete replacement snapshot. | caching, sqlite |
| [Scope Caller-Owned SQLite Work with an Explicit Savepoint](scope-caller-owned-sqlite-work-with-an-explicit-savepoint.md) | pattern | Let a helper roll back only its own SQLite work while leaving the caller in control of an already active outer transaction. | savepoints, sqlite |
| [Skip Unchanged SQLite Upserts with a Null-Safe WHERE Clause](skip-unchanged-sqlite-upserts-with-a-null-safe-where-clause.md) | recipe | Insert new settings and update existing ones only when the stored value differs. | upsert, sqlite |

[Back to topics](README.md#snippets)

### Streams and buffers

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Fill a Preallocated Bytearray Exactly with os.readinto](fill-a-preallocated-bytearray-exactly-with-os-readinto.md) | recipe | Fill a bytearray from a blocking file descriptor and report the number of bytes read on early EOF. | readinto |
| [Hand Off Bytes Through a Scoped Named Temporary Path](hand-off-bounded-bytes-through-a-scoped-named-temporary-path.md) | recipe | Give a path-only library a temporary file containing in-memory bytes and remove it when the call finishes. | temporary-files |
| [Read an Exact POSIX Byte Range with os.pread Without Moving the File Descriptor Offset](read-an-exact-posix-byte-range-with-os-pread-without-moving-the-file-descriptor-offset.md) | recipe | Read a byte range from a POSIX file descriptor without moving its shared offset. | pread |
| [Read from a Borrowed File Descriptor Without Closing or Reading Ahead](read-from-a-borrowed-file-descriptor-without-closing-or-reading-ahead.md) | recipe | Consume one record tag from a borrowed file descriptor and leave the next byte for its owner. | file-descriptors |
| [Read the Last Bounded Binary Lines with a Read-Only mmap](read-the-last-bounded-binary-lines-with-a-read-only-mmap.md) | recipe | Read the last few lines of a binary file in reverse order without scanning forward from the beginning. | mmap |
| [Replay a Text Record Using an Opaque Stream Position](replay-a-text-record-using-an-opaque-stream-position.md) | recipe | Preview the next line without consuming it even when the text stream translates newlines or decodes multibyte characters. | seek |
| [Retain File and Line Numbers While Reading Multiple Text Files](retain-file-and-line-numbers-while-reading-multiple-text-files.md) | recipe | Keep both the original file location and the cumulative line number when reading several text files in order. | fileinput |
| [Split a Binary Stream into Exclusively Created Numbered Parts](split-a-binary-stream-into-exclusively-created-numbered-parts.md) | recipe | Split a binary stream into numbered files without overwriting existing paths. | file-splitting |
| [Spool a Bounded Byte Iterable into a Scoped Seekable Temporary File](spool-a-bounded-byte-iterable-into-a-scoped-seekable-temporary-file.md) | recipe | Turn incoming byte chunks into a seekable file that spills to disk above a memory threshold. | temporary-files |
| [Write Byte Segments Exactly with os.writev](write-bounded-byte-segments-exactly-with-os-writev.md) | recipe | Finish a vectored write after short writes, even when the last write stopped in the middle of a segment. | writev, unittest |
| [Write One Noninterleaved Record to a Shared POSIX Pipe](write-one-noninterleaved-record-to-a-shared-posix-pipe.md) | recipe | Keep each small record contiguous when several producers write to one pipe. | pipes |

[Back to topics](README.md#snippets)
<!-- catalog:category:end -->
