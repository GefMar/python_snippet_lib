# Observability and Operations

[All categories](../../README.md)

Trace failures, measure latency and memory, and turn counters into useful signals.

## Snippets

<!-- catalog:category:start -->
[Exceptions](README.md#exceptions) (3) · [Health checks](README.md#health-checks) (6) · [Log files](README.md#log-files) (4) · [Logging](README.md#logging) (12) · [Metrics](README.md#metrics) (11) · [Profiling](README.md#profiling) (8) · [Timing](README.md#timing) (4)

### Exceptions

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Capture a Bounded Pickle-Friendly Exception Report](capture-a-bounded-pickle-friendly-exception-report.md) | recipe | Capture an exception chain as diagnostic text for another process without retaining live tracebacks. | traceback |
| [Release Traceback Frame Locals While Retaining an Exception](release-traceback-frame-locals-while-retaining-an-exception.md) | recipe | Release temporary objects held by finished stack frames when a failure queue must keep the original exception. | traceback, weakref |
| [Summarize the Visible Exception Chain Without Message Text](summarize-the-visible-exception-chain-without-message-text.md) | recipe | Collect exception type names from newest to oldest without formatting messages or following hidden context. | exception-chaining |

[Back to topics](README.md#snippets)

### Health checks

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Classify a Finite Value with Warning and Critical Limits](classify-a-finite-value-with-warning-and-critical-limits.md) | recipe | Classify a measurement against inclusive warning and critical thresholds in either direction. | thresholds |
| [Classify Paired Error-Budget Burn Windows from Cumulative Counter Snapshots](classify-paired-error-budget-burn-windows-from-cumulative-counter-snapshots.md) | algorithm | Compare error-budget burn across nested windows without rounding threshold ties or treating missing traffic as success. | error-budget, fractions |
| [Classify Progress from Complete Bounded Counter Snapshots](classify-progress-from-complete-bounded-counter-snapshots.md) | recipe | Check whether cumulative counters meet a target value or have advanced enough between two observations. | counters |
| [Classify Required Health Stamps by Freshness](classify-required-health-stamps-by-freshness.md) | recipe | Classify each source as fresh, stale or missing from its last successful check without rerunning the check. | freshness |
| [Find and Translate the Latest Status in Unordered Events](resolve-the-latest-status-with-an-explicit-mapping.md) | pattern | Recover the latest status from unordered events and translate it to the application's status vocabulary. | status-mapping |
| [Report Partition Offsets Behind a Fixed Checkpoint](report-partition-offsets-behind-a-fixed-checkpoint.md) | algorithm | Report which partitions are still behind a checkpoint and how far each has to go. | consumer-lag |

[Back to topics](README.md#snippets)

### Log files

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Parse a Size-Capped systemd Journal Export Stream into Immutable Entries](parse-a-size-capped-systemd-journal-export-stream-into-immutable-entries.md) | recipe | Read systemd Journal Export records without losing repeated fields, binary values or field order. | systemd |
| [Parse One RFC 5424 Syslog Message under a Closed Version-One Profile](parse-one-bounded-rfc-5424-syslog-message-under-a-closed-version-one-profile.md) | recipe | Parse an RFC 5424 message without collapsing significant spaces or confusing missing fields with empty values. | syslog |
| [Read a Bounded Log Delta Across One Rename-Based Rotation](read-a-bounded-log-delta-across-one-rename-based-rotation.md) | recipe | Resume a binary log from a device, inode, and offset checkpoint while recovering unread bytes across at most one rename-based rotation. | log-rotation |
| [Reopen a POSIX Log Writer After External Rotation](reopen-a-posix-log-writer-after-external-rotation.md) | recipe | Send subsequent log records to the current path after an external rotator replaces the file. | log-rotation |

[Back to topics](README.md#snippets)

### Logging

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Buffer Context Log Records Until Severity or Capacity Flushes](buffer-context-log-records-until-severity-or-capacity-flushes.md) | recipe | Collect recent log records and send them to a handler when an error arrives or the buffer fills. | buffering |
| [Capture a Scoped Tail of Log Messages for a Failing Test](capture-a-scoped-tail-of-log-messages-for-a-failing-test.md) | testing-technique | Keep the latest log messages from one test operation available for diagnosis without replacing its existing handlers. | test-diagnostics |
| [Compile a T-String into a Deferred Log Message](compile-a-bounded-t-string-into-a-deferred-log-message.md) | pattern | Convert a trusted t-string into a logging format string and arguments so rendering can wait until the record is emitted. | t-strings |
| [Find Repeated Handlers on a Logger Propagation Path](find-repeated-handlers-on-a-logger-propagation-path.md) | recipe | Locate the same handler attached at multiple points on the path taken by one log record. | propagation |
| [Format Log Records as JSON with Explicit Extra Fields](format-log-records-as-json-with-explicit-extra-fields.md) | recipe | Serialize each log record to one strict JSON object while keeping caller-supplied extra fields separate from standard logging metadata. | json |
| [Isolate Cached Exception Text Between Log Formatters](isolate-cached-exception-text-between-log-formatters.md) | recipe | Let one log handler print only an exception type while another prints a traceback for the same record. | formatters |
| [Merge LoggerAdapter Defaults with Per-Call Logging Fields](merge-loggeradapter-defaults-with-per-call-logging-fields.md) | recipe | Keep shared logging fields on an adapter while adding or overriding fields for one event. | logger-adapter |
| [Preserve the Application Caller Across Logging Wrappers](preserve-the-application-caller-across-logging-wrappers.md) | recipe | Keep log records pointed at the line that requested an event instead of the helper that formatted it. | stacklevel, unittest |
| [Process Log Records in a Background Thread with QueueListener](process-log-records-in-a-background-thread-with-queuelistener.md) | recipe | Move slow log handling to a QueueListener thread and shut it down when the logging scope ends. | queue-listener |
| [Redact One LogRecord Field for One Handler Without Mutating Sibling Handlers](redact-one-logrecord-field-for-one-handler-without-mutating-sibling-handlers.md) | pattern | Redact a field for one log handler without changing what the other handlers see. | redaction |
| [Scope Structured Log Fields with Context Variables](scope-structured-log-fields-with-context-variables.md) | pattern | Attach nested structured fields to log events without passing the same identifiers through every function call. | contextvars |
| [Truncate Valid UTF-8 Text to a Byte Budget with an Explicit Marker](truncate-valid-utf-8-text-to-a-byte-budget-with-an-explicit-marker.md) | recipe | Shorten text to a UTF-8 byte budget, leaving room for a marker and never splitting a code point. | utf-8 |

[Back to topics](README.md#snippets)

### Metrics

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Collect Validated Metric Specifications from Explicit Classes](collect-validated-metric-specifications-from-explicit-classes.md) | pattern | Validate metric declarations together before using them to build a registry. | metric-schema |
| [Compute a Validated Delta Between Cumulative Histogram Snapshots](compute-a-validated-delta-between-cumulative-histogram-snapshots.md) | algorithm | Recover the counts for a single interval from two snapshots of the same cumulative histogram. | histogram, itertools |
| [Compute an Exact Apdex Score from Already Classified Counts](compute-an-exact-apdex-score-from-already-classified-counts.md) | algorithm | Compute an exact Apdex score from counts of satisfied, tolerating and frustrated observations. | apdex, fractions |
| [Count Values in Fixed Upper-Bound Bins](count-values-in-fixed-upper-bound-bins.md) | algorithm | Count finite observations in stable right-closed bins defined by a strictly increasing sequence of upper bounds. | histogram, bisect |
| [Group Metric Samples by Their Exact Label-Key Shape](group-metric-samples-by-their-exact-label-key-shape.md) | algorithm | Group metric samples into tables by their label names, regardless of the order of those labels. | labels |
| [Locate a Quantile Rank in a Fixed-Bucket Histogram](locate-an-exact-quantile-rank-in-bounded-fixed-bucket-counts.md) | algorithm | Find the histogram bucket containing a nearest-rank quantile without inventing a value inside that bucket. | quantiles, fractions |
| [Measure Cache Hit Ratios from Monotonic Counter Snapshots](measure-cache-hit-ratios-from-monotonic-counter-snapshots.md) | algorithm | Calculate the cache hit ratio for one interval from two snapshots of cumulative counters. | cache-hit-rate, fractions |
| [Merge Fixed-Bound Histograms at Their Shared Boundaries](merge-fixed-bound-histograms-at-their-shared-boundaries.md) | algorithm | Combine two fixed-bound histograms without guessing how observations were distributed inside their original buckets. | histogram, itertools |
| [Render a Prometheus Text Exposition for Integer Counter and Gauge Snapshots](render-a-bounded-prometheus-text-exposition-for-integer-counter-and-gauge-snapshots.md) | recipe | Render integer samples as Prometheus text and reject duplicate series before emitting any bytes. | prometheus |
| [Route Metric Label Values Through a Stable Overflow Bucket Under a Cardinality Cap](route-metric-label-values-through-a-stable-overflow-bucket-under-a-cardinality-cap.md) | pattern | Keep the first distinct values of a metric label and route additional values to an overflow bucket. | cardinality |
| [Share Bounded Counters and Duration Histograms Across Spawned Processes](share-bounded-counters-and-duration-histograms-across-spawned-processes.md) | pattern | Keep small host-local counters and fixed duration buckets coherent when several related Python processes update them. | multiprocessing, bisect |

[Back to topics](README.md#snippets)

### Profiling

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Aggregate Sampled Stacks into Deterministic Collapsed Counts](aggregate-bounded-sampled-stacks-into-deterministic-collapsed-counts.md) | algorithm | Count identical stack samples without folding shorter call paths into their descendants. | stack-sampling |
| [Capture One CPython Thread-Stack Snapshot to a File Descriptor](capture-one-cpython-thread-stack-snapshot-to-a-file-descriptor.md) | recipe | Capture where Python threads are executing at one diagnostic checkpoint using a temporary file and the standard-library fault handler. | faulthandler |
| [Compute a Process CPU Rate from Two Linux procfs Samples](compute-a-process-cpu-rate-from-two-linux-procfs-samples.md) | algorithm | Compute CPU usage from two Linux process stat samples and detect a reused process ID. | procfs |
| [Compute Linux cgroup v2 CPU Deltas from Two cpu.stat Snapshots](compute-linux-cgroup-v2-cpu-deltas-from-two-bounded-cpu-stat-snapshots.md) | algorithm | Measure changes in Linux cgroup v2 CPU counters between two recorded samples. | cgroups, fractions |
| [Compute Linux PSI Stall Deltas from Two System Snapshots](compute-linux-psi-stall-deltas-from-two-bounded-system-snapshots.md) | algorithm | Measure how much Linux pressure stall counters advanced between two readings. | linux-psi, fractions |
| [Measure Peak Python Allocations in an Owned Tracing Scope](measure-peak-python-allocations-in-a-owned-tracing-scope.md) | testing-technique | Measure how many traced Python allocation bytes remain after a call and how high usage rose while it ran. | tracemalloc |
| [Project an asyncio Call Graph Without Retaining Live Frames](project-a-bounded-asyncio-call-graph-without-retaining-live-frames.md) | recipe | Capture which asyncio tasks are waiting on a task without keeping stack frames or local variables alive. | asyncio |
| [Report a Bounded Positive Allocation Delta from Filtered tracemalloc Snapshots](report-a-bounded-positive-allocation-delta-from-filtered-tracemalloc-snapshots.md) | recipe | Find the largest increases in traced Python allocations among selected source lines. | tracemalloc, inspect |

[Back to topics](README.md#snippets)

### Timing

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Compute Inclusive and Exclusive Durations for a Nested Span Forest](compute-inclusive-and-exclusive-durations-for-a-bounded-nested-span-forest.md) | algorithm | Calculate the duration of a span with and without time attributed to its children. | spans, itertools |
| [Detect Wall Clock Divergence from Bracketed Monotonic Readings](detect-wall-clock-divergence-from-bracketed-monotonic-readings.md) | recipe | Compare elapsed wall time against the range allowed by two bracketed monotonic readings. | monotonic-clock |
| [Measure and Freeze Elapsed Time in a Context](measure-and-freeze-elapsed-time-in-a-context.md) | idiom | Read elapsed time at intermediate checkpoints and keep the final duration available after the context exits. | elapsed-time |
| [Measure Wall and Thread CPU Time for One Synchronous Operation](measure-wall-and-thread-cpu-time-for-one-synchronous-operation.md) | recipe | Measure both the elapsed duration of a synchronous call and the CPU time used by its calling thread. | cpu-time |

[Back to topics](README.md#snippets)
<!-- catalog:category:end -->
