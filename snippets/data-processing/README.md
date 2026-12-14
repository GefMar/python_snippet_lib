# Data Processing

[All categories](../../README.md)

Clean rows, join records, window event streams and handle missing values.

## Snippets

<!-- catalog:category:start -->
[CSV](README.md#csv) (8) · [Dates and times](README.md#dates-and-times) (8) · [Grouping and ranking](README.md#grouping-and-ranking) (12) · [Intervals and windows](README.md#intervals-and-windows) (11) · [Joins and diffs](README.md#joins-and-diffs) (13) · [pandas](README.md#pandas) (10) · [Parsing](README.md#parsing) (12) · [Precision and rounding](README.md#precision-and-rounding) (9) · [Records and schemas](README.md#records-and-schemas) (11) · [Streams and batching](README.md#streams-and-batching) (13) · [Tables and columns](README.md#tables-and-columns) (13) · [Text and Unicode](README.md#text-and-unicode) (9) · [Time series](README.md#time-series) (20)

### CSV

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Decode Strict CSV Records Across Arbitrary Text Chunks](decode-strict-csv-records-across-arbitrary-text-chunks.md) | pattern | Decode a bounded CSV document without treating arbitrary producer chunks as CSV lines. | stream-parsing |
| [Normalize Optional CSV Columns in a Single Pass](normalize-optional-csv-columns-in-a-single-pass.md) | recipe | Normalize selected columns in already parsed CSV rows while handling optional columns, short rows, and duplicate normalized records explicitly. | optional-columns |
| [Read CSV from a Borrowed Binary Stream Without Closing It](read-csv-from-a-borrowed-binary-stream-without-closing-it.md) | recipe | Decode and parse a CSV document from an open binary stream while leaving its caller responsible for closing it. | binary-stream |
| [Reject Ambiguous DictReader Headers and Ragged CSV Rows](reject-ambiguous-dictreader-headers-and-ragged-csv-rows.md) | recipe | Read CSV into named rows while rejecting duplicate headers, missing fields, and surplus fields. | headers |
| [Select a CSV Delimiter from an Exact Header](select-a-csv-delimiter-from-an-exact-header.md) | recipe | Select a delimiter from known alternatives using an exact expected header rather than a punctuation heuristic. | delimiter |
| [Split CSV into Standalone Parts by Exact UTF-8 Size](split-csv-into-standalone-parts-by-exact-utf-8-size.md) | recipe | Split a table into independently readable CSV files that each fit a byte limit including the repeated header. | byte-budget |
| [Track Physical Line Spans for Multiline CSV Records](track-physical-line-spans-for-multiline-csv-records.md) | recipe | Locate the first and last physical lines of each CSV record even when a quoted field contains newlines. | multiline-fields |
| [Validate CSV Rows and Limit the Number of Reported Errors](validate-parsed-csv-rows-with-bounded-structured-problems.md) | recipe | Validate already parsed CSV rows against one fixed schema while retaining only a bounded prefix of structured, value-free problem records. | row-validation |

[Back to topics](README.md#snippets)

### Dates and times

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Convert Aware Datetimes to Exact Unix Microseconds](convert-aware-datetimes-to-exact-unix-microseconds.md) | recipe | Store a timezone-aware date and time as an exact signed count of microseconds since the Unix epoch. | unix-time |
| [Count Working Dates in a Half-Open Range with Explicit Closures](count-working-dates-in-a-half-open-range-with-explicit-closures.md) | algorithm | Count the dates on a recurring weekly schedule inside a reporting range, subtracting explicitly closed dates without visiting every date. | working-days |
| [Find the Nth Weekday in a Calendar Month](find-the-nth-weekday-in-a-calendar-month.md) | recipe | Compute one occurrence of a weekday in a calendar month without accidentally continuing into the next month. | calendar |
| [Label Quarters by the Fiscal Year End](label-quarters-by-the-fiscal-year-end.md) | recipe | Group civil dates into three-month reporting quarters using the calendar year in which the fiscal year ends. | fiscal-year |
| [Measure Elapsed Time Across a Repeated Local Hour](measure-elapsed-time-across-a-repeated-local-hour.md) | recipe | Measure elapsed time between aware timestamps even when both display the same local clock reading. | zoneinfo |
| [Reconstruct UTC Dates Across Midnight in Time-Only Logs](reconstruct-utc-dates-across-midnight-in-time-only-logs.md) | recipe | Recover calendar dates for an ordered sequence of UTC clock readings when only the first date is known. | midnight |
| [Shift an Exact Date by Whole Calendar Months with Explicit Day Overflow](shift-an-exact-date-by-whole-calendar-months-with-explicit-day-overflow.md) | algorithm | Shift a calendar date by an exact number of whole months while making an invalid target day an explicit policy decision. | calendar |
| [Split a Half-Open Date Range into Clipped ISO Weeks](split-a-half-open-date-range-into-clipped-iso-weeks.md) | algorithm | Turn a date range into adjacent ISO-week slices with exact clipped edges for weekly reporting or batch queries. | iso-week |

[Back to topics](README.md#snippets)

### Grouping and ranking

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Aggregate Consecutive Values into Weighted Runs](aggregate-consecutive-values-into-weighted-runs.md) | algorithm | Combine adjacent equal keys in an ordered stream while preserving run order, item count, and a finite non-negative total weight. | run-length-encoding |
| [Compute a Matrix of Named Counts with One Shared Filter](compute-a-matrix-of-named-counts-with-one-shared-filter.md) | recipe | Build one report row per group and count several named conditions after a single shared eligibility check per item. | aggregation |
| [Count Directed Transitions Without Crossing Session Boundaries](count-directed-transitions-without-crossing-session-boundaries.md) | recipe | Count adjacent state pairs across sessions without inventing a transition from the end of one session to the start of the next. | transitions, itertools |
| [Count Unordered Label Pairs Once per Record](count-unordered-label-pairs-once-per-record.md) | recipe | Count how many records contain each pair of distinct labels without inflating the result when a label repeats in a record. | co-occurrence, itertools |
| [Group Items by an Exact Compatibility Signature and Report Unmatched Inputs](group-items-by-an-exact-compatibility-signature-and-report-unmatched-inputs.md) | algorithm | Assign finite immutable items to uniquely keyed canonical groups while preserving order and returning every unmatched input explicitly. | matching, itertools |
| [Report Competition Ranks for Tied Scores](report-competition-ranks-for-tied-scores.md) | recipe | Give equal scores a shared place while leaving a gap before the next lower score. | ties |
| [Select One Record per Key with an Explicit Ranking Rule](select-one-record-per-key-with-an-explicit-ranking-rule.md) | algorithm | Choose one record per logical key with a stable documented ranking rule and an audit of every group decision. | ranking |
| [Select the Fewest Contributors to Reach a Target Share](select-the-fewest-contributors-to-reach-a-target-share.md) | recipe | Find the smallest number of contributors that together account for at least a specified fraction of a total. | cumulative-share, fractions |
| [Select Top Rows per Group with All Cutoff Ties](select-top-rows-per-group-with-all-cutoff-ties.md) | recipe | Select the highest scoring rows in each group without discarding any row tied at its cutoff. | top-k |
| [Sort by Integer Score with Missing Values Last in Both Directions](sort-by-integer-score-with-missing-values-last-in-both-directions.md) | recipe | Keep missing scores at the end whether numeric scores are sorted up or down. | sorting |
| [Stream the Last Record of Each Consecutive Key Run](stream-the-last-record-of-each-consecutive-key-run.md) | recipe | Reduce contiguous equal-key records to their final record without keeping a dictionary of all keys. | run-length-encoding, itertools |
| [Sum Sorted Streams by Key and Count Contributing Sources](sum-sorted-streams-by-key-and-count-contributing-sources.md) | recipe | Combine sorted streams into per-key totals while counting each contributing stream only once, even if it supplies many rows for a key. | merge-join, heapq |

[Back to topics](README.md#snippets)

### Intervals and windows

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Audit Keyed Half-Open Intervals with Gap and Overlap Evidence](audit-bounded-keyed-half-open-intervals-with-gap-and-overlap-evidence.md) | algorithm | Audit complete keyed interval coverage without hiding where data is missing or which original records overlap. | gap-detection |
| [Build Digest Summaries Across Explicit Lookback Horizons](build-bounded-digest-summaries-across-explicit-lookback-horizons.md) | algorithm | Reduce a finite event snapshot into grouped digests for several explicitly anchored lookback horizons. | lookback-windows |
| [Build Per-Key Validity Histories from Versioned Change Records](build-bounded-per-key-validity-histories-from-versioned-change-records.md) | algorithm | Turn an unordered bounded set of logical-version changes into canonical non-overlapping validity intervals for each key. | validity-intervals |
| [Count Distinct Active Keys in a Trailing Event Window](count-distinct-active-keys-in-a-trailing-event-window.md) | algorithm | Count unique keys active in a fixed trailing window without retaining every event in the window. | distinct-count, itertools |
| [Fan Out Events into Lookback Windows](fan-out-events-into-bounded-lookback-windows.md) | algorithm | Expand bounded timestamped events into explicit memberships for several lookback windows anchored at one timestamp. | lookback-windows, itertools |
| [Find a Half-Open Time Slice in Sorted Records with bisect](find-a-half-open-time-slice-in-sorted-records-with-bisect.md) | recipe | Find the original record slice for a half-open time interval without building a separate time array. | binary-search, bisect |
| [Flag Keys Seen in the Previous N Records](flag-keys-seen-in-the-previous-n-records.md) | recipe | Flag each record whose key appeared among the previous N input records, even when the previous occurrence was itself flagged. | sliding-window |
| [Resolve Overlapping Integer Intervals by Priority into Canonical Winner Spans](resolve-bounded-overlapping-integer-intervals-by-priority-into-canonical-winner-spans.md) | algorithm | Resolve competing half-open integer intervals over one bounded domain by selecting exactly one winner at every covered position. | sweep-line, heapq |
| [Split a Tick Interval Across Fixed-Width Buckets](split-a-tick-interval-across-fixed-width-buckets.md) | recipe | Allocate the duration of a half-open interval to aligned time buckets without visiting every tick. | bucketing |
| [Yield Only Complete Trailing Windows from a One-Shot Iterable](yield-only-complete-trailing-windows-from-a-one-shot-iterable.md) | recipe | Yield each full trailing window of a one-shot input without retaining every preceding item. | sliding-window |
| [Yield Stream Items with Bounded Neighbor Context](yield-stream-items-with-bounded-neighbor-context.md) | recipe | Yield each stream item with bounded chronological history and one explicit lookahead without materializing the complete source. | lookahead |

[Back to topics](README.md#snippets)

### Joins and diffs

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Co-Group Sorted Integer Keys with Full-Outer Coverage](co-group-bounded-sorted-integer-keys-with-full-outer-coverage.md) | algorithm | Co-group two validated sorted integer-key collections into one compact record per key in their union, including keys present on only one side. | outer-join |
| [Count Changed Positions Between Two Run-Length Encoded Sequences](count-changed-positions-between-two-run-length-encoded-sequences.md) | algorithm | Count where two aligned sequences differ directly from their run lengths, even when they change values at different positions. | run-length-encoding |
| [Diff Flat Records Without Confusing Null and Absence](diff-flat-records-without-confusing-null-and-absence.md) | recipe | Compare two complete flat records and separate added, removed and changed fields while preserving explicit nulls and scalar types. | missing-values |
| [Join Non-Overlapping Half-Open Validity Intervals by Exact Overlap](join-non-overlapping-half-open-validity-intervals-by-exact-overlap.md) | algorithm | Join two ordered effective-dated snapshots by emitting every positive-length intersection together with the labels from both sides. | interval-join |
| [Join Strictly Increasing Sequences by the Latest Prior Timestamp](join-bounded-strictly-increasing-sequences-by-the-latest-prior-timestamp.md) | algorithm | Join each left record to the latest right record whose timestamp is no greater, after completely validating both bounded input sequences. | asof-join |
| [Join Two Strictly Increasing Streams by Exact Timestamp](join-two-strictly-increasing-streams-by-exact-timestamp.md) | pattern | Incrementally join two streams whose timestamps are strictly increasing within each side, while bounding the number of records waiting for an exact counterpart. | merge-join |
| [Match Increasing Timestamps to the Nearest Right Timestamp Within a Tolerance](match-increasing-timestamps-to-the-nearest-right-timestamp-within-a-tolerance.md) | algorithm | Match every increasing left timestamp to its nearest increasing right timestamp when the exact distance stays inside one inclusive tolerance. | nearest-neighbors |
| [Match Two Increasing Integer Sequences One-to-One Within a Tolerance](match-two-increasing-integer-sequences-one-to-one-within-a-tolerance.md) | algorithm | Pair increasing integer observations without reusing an item or crossing the order of the selected pairs. | tolerance |
| [Merge-Join Sorted Records with Duplicate-Key Cartesian Matches](merge-join-bounded-sorted-records-with-duplicate-key-cartesian-matches.md) | algorithm | Join two validated sorted record collections without losing the many-to-many matches created by duplicate keys. | merge-join |
| [Pair Repeated Keys by Occurrence Across Two Extracts](pair-repeated-keys-by-occurrence-across-two-extracts.md) | recipe | Match the first occurrence of each key to its first counterpart, the second to its second, and so on without producing a Cartesian product. | duplicate-keys |
| [Predict Join Row Counts Before Materializing Matches](predict-join-row-counts-before-materializing-matches.md) | recipe | Count the exact output rows of inner, left and full outer joins from two streams of nullable string keys. | join-cardinality |
| [Stream Count Deltas Between Two Sorted Inventories](stream-count-deltas-between-two-sorted-inventories.md) | algorithm | Compare two sorted sequences of item codes and emit only the keys whose occurrence counts changed. | merge-join, heapq |
| [Three-Way Merge Flat String Mappings with Conflict Evidence](merge-three-way-bounded-flat-string-mappings-with-conflict-evidence.md) | algorithm | Merge two independently edited flat string mappings against a shared base, returning either one deterministic result or complete per-key conflict evidence. | three-way-merge |

[Back to topics](README.md#snippets)

### pandas

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Aggregate pandas Groups into Explicit Flat Columns](aggregate-pandas-groups-into-explicit-flat-columns.md) | integration | Produce one row per observed pandas group with caller-chosen flat output names and a deliberately small aggregation vocabulary. | groupby, numpy |
| [Audit Candidate pandas Downcasts Before Applying Them](audit-candidate-pandas-downcasts-before-applying-them.md) | integration | Measure a small set of lossless pandas downcast candidates and apply one only when its observed deep column memory is strictly smaller. | downcasting, numpy |
| [Audit pandas Missing-Value Shares Against Column Policies](audit-pandas-missing-value-shares-against-column-policies.md) | integration | Measure pandas missing-value shares for explicitly governed columns and compare each share with an immutable policy without changing the frame. | missing-values, itertools |
| [Build a Bounded Structural Profile of a pandas DataFrame](build-a-bounded-structural-profile-of-a-pandas-dataframe.md) | integration | Summarize the shape, uniqueness, missingness, and cardinality of a bounded pandas DataFrame without retaining row samples or cell values in the report. | data-profiling, numpy |
| [Clean a pandas Series with First-Match Rules and Audit Counts](clean-a-pandas-series-with-first-match-rules-and-audit-counts.md) | integration | Apply ordered scalar replacements to a pandas Series while making overlapping rule matches and first-match ownership visible. | data-cleaning |
| [Derive an Other Bucket from Exact pandas Totals](derive-an-other-bucket-from-exact-pandas-totals.md) | integration | Replace each declared total row with the exact non-negative amount not accounted for by that group's detail rows. | other-bucket, numpy |
| [Enforce a Many-to-One pandas Left-Merge Contract](enforce-a-many-to-one-pandas-left-merge-contract.md) | integration | Join bounded pandas frames only after making key uniqueness, null handling, column ownership, row preservation, and unmatched-row tolerance explicit. | merge, itertools |
| [Map Exact pandas Dtypes to a Neutral Storage Schema](map-exact-pandas-dtypes-to-a-neutral-storage-schema.md) | integration | Map a deliberately small set of exact pandas dtypes to immutable, provider-neutral storage descriptors without reading any cell values. | dtypes, numpy |
| [Read CSV Text into pandas Under an Explicit Schema](read-bounded-csv-text-into-pandas-under-an-explicit-schema.md) | integration | Parse size-limited in-memory CSV text, validate its complete rectangular shape, and construct a pandas DataFrame from one immutable closed schema. | csv, numpy |
| [Reshape Repeated pandas Column Families with Wide-to-Long](reshape-repeated-pandas-column-families-with-wide-to-long.md) | integration | Turn repeated period-suffixed pandas column families into one row per identifier and numeric period. | wide-to-long, numpy |

[Back to topics](README.md#snippets)

### Parsing

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Count Static Imports Across Python Notebook Cells](count-static-imports-across-bounded-python-notebook-cells.md) | algorithm | Summarize static top-level module imports from bounded notebook-shaped data without executing or rewriting any cell source. | notebooks, ast |
| [Extract a Finite 2D Bounding Box from WKB](extract-a-finite-2d-bounding-box-from-bounded-wkb.md) | integration | Decode one size-capped WKB byte string and return an immutable finite two-dimensional bounding box, or no box for an empty geometry. | wkb, shapely |
| [Extract Bounded Anchor Targets from HTML with HTMLParser](extract-bounded-anchor-targets-from-html-with-htmlparser.md) | recipe | Extract decoded href values and source positions from a bounded HTML fragment without building a DOM or fetching anything. | html |
| [Extract Flat XML Records and Detach Processed Elements](extract-flat-xml-records-and-detach-processed-elements.md) | recipe | Read complete XML records incrementally without keeping a tree of processed siblings. | xml |
| [Parse Fixed-Width ASCII Records Across Chunk Boundaries](decode-bounded-fixed-width-ascii-records-across-arbitrary-byte-chunks.md) | pattern | Decode a complete bounded fixed-width ASCII document into immutable rows without making record boundaries depend on the supplied byte chunks. | fixed-width |
| [Parse JSON Lines Across Text Chunks with Size Limits](decode-bounded-json-lines-across-arbitrary-text-chunks.md) | pattern | Decode a complete bounded JSON Lines document independently of where trusted text decoding divided its chunks. | json-lines |
| [Parse Page Selections into Merged Half-Open Spans](parse-page-selections-into-merged-half-open-spans.md) | recipe | Translate one-based page numbers and inclusive ranges into sorted, disjoint slices without expanding every selected page. | page-ranges |
| [Parse Pipe-Delimited Tables with Continuation Rows](parse-pipe-delimited-tables-with-continuation-rows.md) | algorithm | Parse one deliberately small pipe-delimited table while preserving non-table text and malformed post-header rows for inspection. | continuation-lines |
| [Select Preferred Inline Text from a MIME Message](select-preferred-inline-text-from-a-mime-message.md) | recipe | Select an inline text body from a complete MIME message without treating a text attachment as the body. | mime |
| [Split Byte Chunks on an Exact Multibyte Separator](split-byte-chunks-on-an-exact-multibyte-separator.md) | recipe | Split a stream of byte chunks on a literal separator while preserving empty fields and partial matches across reads. | byte-stream |
| [Split Quoted and Bracketed Log Fields](split-quoted-and-bracketed-log-fields.md) | algorithm | Split a log line whose fields may be plain tokens, double-quoted text, or bracketed text without losing embedded spaces. | tokenization |
| [Try an Optional Text Header Without Consuming a Mismatch](try-an-optional-text-header-without-consuming-a-mismatch.md) | recipe | Consume an optional marker line from a seekable text stream while preserving the first data line when the marker is absent. | lookahead |

[Back to topics](README.md#snippets)

### Precision and rounding

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Build Quantized Decimal Views with Deltas at Explicit Scales](build-quantized-decimal-views-with-deltas-at-explicit-scales.md) | recipe | Round two decimal values at each display precision before subtracting them so the change matches the displayed numbers. | decimal |
| [Check a Value Against an Asymmetric Tolerance Band](check-a-value-against-an-asymmetric-tolerance-band.md) | algorithm | Validate one finite observation against independently sized lower and upper margins around a finite reference value. | tolerance |
| [Convert Integer Deltas While Rounding Every Running Total](convert-integer-deltas-while-rounding-every-running-total.md) | recipe | Convert signed increments to coarser units so that every running total agrees with rounding the exact cumulative amount once. | running-totals, fractions |
| [Derive Reciprocal Bid-Ask Quotes with Explicit Decimal Rounding](derive-reciprocal-bid-ask-quotes-with-explicit-decimal-rounding.md) | recipe | Compute reciprocal bid and ask prices with explicit decimal rounding and reject conflicting output identifiers before returning the batch. | decimal |
| [Divide Decimals under an Explicit Context and Report Signals](divide-bounded-decimals-under-an-explicit-context-and-report-signals.md) | pattern | Perform bounded Decimal division in a fresh explicit context and return the arithmetic signals with the result. | decimal |
| [Guard Decimal Conversion Against Implicit Binary Floats](guard-decimal-conversion-against-implicit-binary-floats.md) | recipe | Reject accidental conversions from binary floats without changing the caller's Decimal settings. | decimal |
| [Normalize a Finite Binary64 Value into a Canonical Half-Open Period](normalize-a-finite-binary64-value-into-a-canonical-half-open-period.md) | algorithm | Map one finite floating-point value to a unique representative in the symmetric half-open interval around zero. | floating-point |
| [Price a FIFO Withdrawal from Integer-Cost Inventory Lots](price-a-fifo-withdrawal-from-integer-cost-inventory-lots.md) | recipe | Calculate the exact cost of drawing units from the oldest inventory lots and return the ordered lots that remain. | fifo |
| [Round Signed Integer Quantities to a Step with Ties to Even](round-signed-integer-quantities-to-a-step-with-ties-to-even.md) | recipe | Round an integer quantity to its nearest multiple of an arbitrary positive step without converting to floating point. | rounding |

[Back to topics](README.md#snippets)

### Records and schemas

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Expand and Merge Structured Key Pairs with Stable Deduplication](expand-and-merge-bounded-structured-key-pairs-with-stable-deduplication.md) | algorithm | Expand first-seen unique structured left keys against ordered structured right records, then merge those generated pairs after optional existing rows with stable deduplication. | deduplication, numpy |
| [Expand Dotted Text Fields Without Overwriting Parent Values](expand-dotted-text-fields-without-overwriting-parent-values.md) | recipe | Turn dotted field names into a nested dictionary without letting a value silently replace a subtree or vice versa. | dotted-paths |
| [Extract a Complete Feature Vector or Return a Reason for Skipping the Record](extract-bounded-features-with-an-explicit-abstention-outcome.md) | algorithm | Extract a complete, versioned feature tuple from one immutable ceramic-tile fact record, or return a value-free reason for expected abstention. | feature-extraction |
| [Profile Absent, Null and Populated Fields in Sparse Records](profile-absent-null-and-populated-fields-in-sparse-records.md) | recipe | Distinguish omitted fields from explicit nulls and real values in one pass over sparse records. | missing-values |
| [Project a Document Snapshot into Collision-Audited Secondary Index Rows](project-a-bounded-document-snapshot-into-collision-audited-secondary-index-rows.md) | recipe | Validate and freeze an ordered document snapshot while projecting each alias into a separate immutable secondary-index row. | secondary-index |
| [Project Nested Records with Explicit Field Paths](project-nested-records-with-explicit-field-paths.md) | recipe | Project heterogeneous nested mappings through one declared field list while auditing required paths that are absent. | nested-fields |
| [Project Records into Multiple Closed Output Schemas](project-bounded-records-into-multiple-closed-output-schemas.md) | recipe | Validate a bounded record batch once, then project every record into several ordered schemas without exposing a partial result. | projection |
| [Reconcile a Partial Record Under Explicit Field Policies](reconcile-a-bounded-partial-record-under-explicit-field-policies.md) | pattern | Validate an absent or present record and its same-key partial update completely, then return an immutable create, update, unchanged, or revision-conflict plan. | reconciliation |
| [Rename Record Keys Simultaneously Without Collisions](rename-record-keys-simultaneously-without-collisions.md) | recipe | Apply field renames using the original names so that swaps and longer cycles preserve every value. | key-renaming |
| [Resolve Conflicting Editorial Rules Before Applying an Edit](resolve-overlapping-editorial-checks-with-a-decision-and-reason.md) | pattern | Decide whether an edit can proceed automatically when more than one editorial rule applies. | conflict-resolution |
| [Validate and Expand an Image Variant Specification](validate-and-expand-a-bounded-image-variant-specification.md) | algorithm | Plan smaller image variants with the original aspect ratio and reject duplicate names or output dimensions before rendering. | image-variants, fractions |

[Back to topics](README.md#snippets)

### Streams and batching

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Batch Adjacent Key Runs Without Splitting a Run](batch-adjacent-key-runs-without-splitting-a-run.md) | recipe | Pack adjacent rows with equal keys into the fewest ordered batches that respect a row limit and never split a run. | groupby, itertools |
| [Batch Items by Estimated Byte Size](batch-items-by-estimated-byte-size.md) | algorithm | Group a stream lazily into tuples whose positive estimated sizes never exceed a strict per-batch byte limit. | byte-budget |
| [Branch SHA-256 Digests After One Shared Prefix](branch-sha-256-digests-after-one-shared-prefix.md) | recipe | Calculate digests for several byte strings without hashing their shared prefix for each variant. | sha256 |
| [Collect Expected Parse Failures Without Stopping a Batch](collect-expected-parse-failures-without-stopping-a-batch.md) | pattern | Represent expected input failures as typed values so one malformed item does not discard successful results from the same batch. | error-collection |
| [Find Deterministic Content-Defined Boundaries in Bytes with a Rolling Fingerprint](find-deterministic-content-defined-boundaries-in-bounded-bytes-with-a-rolling-fingerprint.md) | algorithm | Divide bounded bytes at repeatable content-selected positions so a local insertion does not necessarily shift every later boundary. | rolling-hash, itertools |
| [Interleave Finite Tuple Sources Round-Robin Until Exhausted](interleave-bounded-finite-tuple-sources-round-robin-until-exhausted.md) | algorithm | Interleave several finite tuple sources by taking one item from each active source per round until every source is exhausted. | round-robin |
| [Isolate Independently Failing Items by Bisecting a Bounded Batch](isolate-independently-failing-items-by-bisecting-a-bounded-batch.md) | algorithm | Find item-specific failures behind an all-or-error batch operation by recursively probing two smaller halves. | error-isolation, itertools |
| [Preview a Finite Stream with Disjoint Head and Tail Samples](preview-a-finite-stream-with-disjoint-head-and-tail-samples.md) | recipe | Keep the first and last items of a finite stream with an exact count of the items omitted between them. | sampling, itertools |
| [Route Estimated Work by Ordered Source and Size Rules](route-estimated-work-by-ordered-source-and-size-rules.md) | recipe | Choose a destination from a bounded ordered rule table using a canonical source identifier and a non-negative work estimate. | routing, itertools |
| [Run a Pipeline with Lazy Conversion Between Two Views](run-a-pipeline-with-lazy-conversion-between-two-views.md) | pattern | Execute an ordered transformation pipeline while converting only when the next step requires the other of two representations. | lazy-evaluation |
| [Sample a Stream with a Fixed-Size Reservoir](sample-a-stream-with-a-fixed-size-reservoir.md) | algorithm | Choose up to a fixed number of positions uniformly from a single-pass stream without knowing its length in advance. | reservoir-sampling |
| [Sample a Weighted Stream with a Fixed-Size Reservoir](sample-a-weighted-stream-with-a-fixed-size-reservoir.md) | algorithm | Draw a fixed-size weighted sample without replacement from a finite one-pass stream while retaining only the current reservoir. | reservoir-sampling, heapq |
| [Sample Stream Items Independently with a Fixed Probability](sample-stream-items-independently-with-a-fixed-probability.md) | algorithm | Select each stream item independently with a known probability without storing the unsampled input. | bernoulli-sampling |

[Back to topics](README.md#snippets)

### Tables and columns

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Align Uneven Nullable Columns Without Losing the Presence Bit](align-uneven-nullable-columns-without-losing-the-presence-bit.md) | recipe | Compare uneven columns while distinguishing a missing row from a present null value. | missing-values, itertools |
| [Assemble Fixed-Width Feature Slots from Named Sources](assemble-fixed-width-feature-slots-from-bounded-named-sources.md) | algorithm | Assemble one immutable numeric vector from named, fixed-width slots without letting arrival order define the output layout. | feature-vectors |
| [Build Canonical CSR Arrays from Integer Coordinate Entries](build-canonical-csr-arrays-from-bounded-integer-coordinate-entries.md) | algorithm | Convert bounded integer coordinate entries into one canonical compressed sparse row representation without allocating a dense matrix. | sparse-matrix |
| [Build Named Rows from Columns with Strict Zip](build-named-rows-from-columns-with-strict-zip.md) | recipe | Combine independent feature columns into named rows without silently discarding the tail of a longer column. | strict-zip |
| [Disambiguate Repeated Headers Without Stealing Original Names](disambiguate-repeated-headers-without-stealing-original-names.md) | recipe | Give duplicate column names distinct suffixes without taking a literal name that occurs later in the header. | headers |
| [Encode Nullable Labels with Stable First-Seen Codes](encode-nullable-labels-with-stable-first-seen-codes.md) | recipe | Encode repeated text labels as dense integer codes while keeping missing values separate from the vocabulary. | categorical-encoding |
| [Infer Metric Column Types Across Sparse Rows](infer-metric-column-types-across-sparse-rows.md) | recipe | Infer each metric's exact scalar type and whether it can be missing by examining the entire batch, not just its first row. | type-inference |
| [Map Flat Offsets Back to Ragged Row Coordinates](map-flat-offsets-back-to-ragged-row-coordinates.md) | recipe | Recover the row and column of a flattened element without padding uneven rows or enumerating their cells. | ragged-rows, bisect |
| [Merge Row Batches with a First-Seen Schema Union](merge-bounded-row-batches-with-a-first-seen-schema-union.md) | algorithm | Merge immutable in-memory row batches into one typed table while preserving each payload column's first appearance as the union order. | schema-union |
| [Pivot Coordinates into a Table and Report Cell Collisions](pivot-bounded-coordinate-records-into-a-closed-rectangular-table-with-collision-evidence.md) | algorithm | Place coordinate records into an explicitly declared rectangular domain without hiding duplicate cells or confusing missing data with None. | pivot |
| [Reorder Positional Rows to Match an Exact Header](reorder-positional-rows-to-match-an-exact-header.md) | recipe | Reorder cells in a stream of positional rows using one checked permutation of the input header. | headers |
| [Transpose Ragged Exact-String Rows with None for Missing Cells](transpose-bounded-ragged-exact-string-rows-with-none-for-missing-cells.md) | recipe | Transpose bounded ragged string rows while preserving the difference between an empty string and a structurally missing cell. | ragged-rows, itertools |
| [Turn XLSX Review Rows into Keep, Remap and Delete Decisions](build-a-conflict-checked-remap-from-synthetic-xlsx-review-rows.md) | integration | Turn a bounded worksheet of marked item pairs into immutable keep, remap, and delete decisions while rejecting ambiguous spreadsheet state. | xlsx, openpyxl |

[Back to topics](README.md#snippets)

### Text and Unicode

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Count Mixed Line Endings Before Normalizing Text](count-mixed-line-endings-before-normalizing-text.md) | recipe | Count the physical line endings in a text export without merging distinct formats during decoding. | newlines |
| [Limit Text Lines Across Arbitrary Chunks](limit-text-lines-across-arbitrary-chunks.md) | recipe | Reassemble separator-delimited text arriving in arbitrary chunks while retaining only a bounded prefix of each logical line. | line-splitting |
| [Map String Offsets to Line and Column Across Mixed Newlines](map-string-offsets-to-line-and-column-across-mixed-newlines.md) | recipe | Translate between absolute Python string offsets and line-relative coordinates while preserving mixed newline spellings. | offsets, bisect |
| [Map Unicode Decimal Digits to ASCII Without Changing Other Characters](map-unicode-decimal-digits-to-ascii-without-changing-other-characters.md) | recipe | Convert decimal digits from different writing systems to ASCII without changing letters, punctuation, or other numeric symbols. | digit-normalization |
| [Map UTF-16 Code-Unit Offsets to Python String Boundaries](map-utf-16-code-unit-offsets-to-python-string-boundaries.md) | recipe | Translate a UTF-16 offset to a Python slicing index while rejecting offsets that split a surrogate pair. | utf-16, bisect |
| [Replace Literal Strings in One Leftmost-Longest Pass](replace-literal-strings-in-one-leftmost-longest-pass.md) | recipe | Replace a set of literal substrings in one scan without feeding replacement text back into the matcher. | replacement |
| [Report Unicode NFC Collisions Before Importing Keys](report-unicode-nfc-collisions-before-importing-keys.md) | recipe | Report distinct original keys that would become the same key after Unicode NFC normalization. | normalization |
| [Route Items by Ordered Text Prefixes](route-items-by-ordered-text-prefixes.md) | recipe | Partition items by the first matching text prefix while preserving priority, input order, and otherwise-unmatched data. | prefix-matching |
| [Wrap Prose Lines Without Collapsing Explicit Line Breaks](wrap-prose-lines-without-collapsing-explicit-line-breaks.md) | recipe | Add wrapping inside existing prose lines without merging separate paragraphs or breaking long tokens. | word-wrap |

[Back to topics](README.md#snippets)

### Time series

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Bound Forward Counter Deltas from Two Modular Readings](bound-forward-counter-deltas-from-two-modular-readings.md) | recipe | Summarize every possible forward increment consistent with two readings of a wrapping counter and a known upper bound. | wraparound |
| [Compare Ordered Integer Time-Series Snapshots with Explicit Tolerance](compare-ordered-integer-time-series-snapshots-with-explicit-tolerance.md) | algorithm | Compare two bounded integer time-series snapshots in one linear pass while preserving missing, new, and materially changed points as distinct outcomes. | tolerance |
| [Compute Linearly Weighted Moving Averages in One Pass](compute-linearly-weighted-moving-averages-in-one-pass.md) | recipe | Compute an exact trailing average that gives the newest observation the largest weight without recomputing every product. | moving-average, fractions |
| [Downsample Fixed-Width Integer Tick Buckets by First, Minimum, Maximum, and Last](downsample-fixed-width-integer-tick-buckets-by-first-minimum-maximum-and-last.md) | algorithm | Reduce ordered integer samples while retaining each fixed-width bucket's boundary observations and value extremes in their original order. | downsampling |
| [Extract Active Spans from a Boolean Mask with a Gap Budget](extract-active-spans-from-a-boolean-mask-with-a-gap-budget.md) | recipe | Combine active runs across short inactive gaps while excluding any inactive samples at the outer edges of each span. | gap-detection |
| [Extract State Transitions with Two-Threshold Hysteresis](extract-state-transitions-with-two-threshold-hysteresis.md) | recipe | Report only state changes when a fluctuating signal uses different thresholds for switching on and off. | hysteresis |
| [Find the Largest Drop and Its First Recovery](find-the-largest-drop-and-its-first-recovery.md) | algorithm | Locate the largest decline from a previous high and the first subsequent reading that reaches that high again. | drawdown |
| [Forward Fill Only Short Missing Runs](forward-fill-only-short-missing-runs.md) | recipe | Carry a reading forward only when a whole gap is short enough and ends at another observed reading. | forward-fill |
| [Integrate Regular Rate Samples Across Explicit Time Buckets](integrate-regular-rate-samples-across-explicit-time-buckets.md) | algorithm | Integrate regular piecewise-constant rates into explicit half-open time buckets without treating missing intervals as zero. | integration |
| [Interpolate Increasing Integer Time-Series Points Exactly](interpolate-increasing-integer-time-series-points-exactly.md) | algorithm | Evaluate a bounded piecewise-linear integer time series at increasing query ticks without introducing floating-point rounding. | interpolation, fractions |
| [Locate Flat and Single-Sample Peaks in an Integer Series](locate-flat-and-single-sample-peaks-in-an-integer-series.md) | recipe | Report each local maximum once as a half-open span, even when several consecutive readings share the peak value. | peak-detection |
| [Measure Time Above a Threshold Between Linear Samples](measure-time-above-a-threshold-between-linear-samples.md) | algorithm | Compute the exact time an interpolated signal spends strictly above a threshold between its first and last samples. | interpolation, fractions |
| [Measure Time in a State Within a Half-Open Window](measure-time-in-a-state-within-a-half-open-window.md) | algorithm | Measure how long an append-only state history occupies one target state inside an exact half-open reporting window. | state-duration |
| [Measure Time Since the Previous Event for Each Key](measure-time-since-the-previous-event-for-each-key.md) | recipe | Measure the gap between successive events for each key without sorting an interleaved stream or losing its original order. | event-time |
| [Overlay Aligned Time Series at the Finest Step](overlay-aligned-time-series-at-the-finest-step.md) | algorithm | Overlay two regular in-memory series on their finest shared grid while using the coarser series only to fill missing or uncovered fine buckets. | resampling |
| [Partition Strictly Increasing Integer Timestamps into Idle-Gap Sessions](partition-strictly-increasing-integer-timestamps-into-idle-gap-sessions.md) | algorithm | Partition a bounded strictly increasing timestamp tuple whenever one adjacent idle gap exceeds an explicit threshold. | sessionization |
| [Reorder Timestamped Records Within a Lateness Limit](reorder-bounded-out-of-order-timestamped-records-under-a-declared-lateness-bound.md) | pattern | Reorder a finite sequence by timestamp while separating arrivals that violate an explicit maximum-disorder assumption. | event-time, heapq |
| [Report Missing Grid-Tick Runs Without Enumerating the Grid](report-missing-grid-tick-runs-without-enumerating-the-grid.md) | algorithm | Report maximal runs of missing scheduled ticks from a sparse stream of observed ticks. | gap-detection |
| [Snap Jittered Samples to a Grid Without Duplicate Slots](snap-jittered-samples-to-a-grid-without-duplicate-slots.md) | recipe | Keep at most one observation per scheduled tick when samples arrive out of order or compete for the same grid slot. | resampling |
| [Summarize an Irregular Integer Gauge with Expiry](summarize-an-irregular-integer-gauge-with-expiry.md) | algorithm | Compute how much of a reporting window has a usable gauge value and its exact time-weighted average over that coverage. | expiry, fractions |

[Back to topics](README.md#snippets)
<!-- catalog:category:end -->
