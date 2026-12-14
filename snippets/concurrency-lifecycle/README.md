# Concurrency and Lifecycle

[All categories](../../README.md)

Coordinate tasks and threads, bound work in flight and release resources on failure.

## Snippets

<!-- catalog:category:start -->
[Async tasks](README.md#async-tasks) (13) · [Context and ordering](README.md#context-and-ordering) (4) · [Processes](README.md#processes) (6) · [Queues and scheduling](README.md#queues-and-scheduling) (9) · [Resource lifetimes](README.md#resource-lifetimes) (9) · [Thread synchronization](README.md#thread-synchronization) (8) · [Worker pools](README.md#worker-pools) (9)

### Async tasks

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Complete One asyncio Future from a Worker-Thread Callback](complete-one-asyncio-future-from-a-worker-thread-callback.md) | pattern | Turn a callback from a worker thread into one awaitable result on the event loop that owns the future. | futures, asyncio |
| [Correlate Async Results by Original Task as They Complete](correlate-bounded-async-results-by-original-task-as-they-complete.md) | pattern | Match tasks to labels as they finish and clean up outstanding tasks if collection stops early. | as-completed, asyncio |
| [Gather Async Results with Bounded Concurrency](gather-async-results-with-bounded-concurrency.md) | recipe | Apply an asynchronous worker to a finite iterable while limiting active calls and preserving input order in the returned results. | taskgroup, asyncio |
| [Hand a Bounded Upload Snapshot to an Application Task Group](hand-a-bounded-upload-snapshot-to-an-application-task-group.md) | pattern | Start a background upload that can finish after the request closes its stream and clears its context. | taskgroup, asyncio |
| [Keep Expected Item Failures Local in an asyncio TaskGroup](keep-expected-item-failures-local-in-an-asyncio-taskgroup.md) | pattern | Let an expected missing item become a result while keeping fail-fast behavior for unexpected errors in an asynchronous batch. | taskgroup, asyncio |
| [Race a Preferred Async Read Against Alternatives](race-a-preferred-async-read-against-bounded-alternatives.md) | pattern | Give the preferred async read a head start, then keep it in the race when alternatives start. | hedged-requests, asyncio |
| [Read an Async Generator Prefix and Close the Generator on Exit](collect-a-bounded-async-generator-prefix-with-deterministic-closure.md) | pattern | Collect a prefix from a native async generator and close it even on cancellation or early exit. | async-generators, asyncio |
| [Request an Event Loop Result from a Worker Thread](request-an-event-loop-result-from-a-worker-thread.md) | recipe | Let a synchronous worker wait for an asyncio queue item without blocking the loop that owns the queue. | event-loop, asyncio |
| [Run Several Synchronous Entry Calls on One asyncio Runner](run-several-synchronous-entry-calls-on-one-asyncio-runner.md) | recipe | Call several asynchronous stages from synchronous code while keeping one event loop. | event-loop, asyncio |
| [Send NDJSON in Waves with Per-Batch Outcomes](send-ndjson-in-bounded-waves-with-per-batch-outcomes.md) | recipe | Send a one-pass sequence of records as newline-delimited JSON without encoding the entire input or creating a task for every batch at once. | ndjson, asyncio |
| [Share One In-Flight asyncio Task per Key Without Caching Results](share-one-in-flight-asyncio-task-per-key-without-caching-results.md) | pattern | Let overlapping callers share one asynchronous read while each caller remains free to stop waiting. | singleflight, asyncio |
| [Tighten One asyncio Deadline After Reading a Work Budget](tighten-one-asyncio-deadline-after-reading-a-work-budget.md) | pattern | Start one asyncio timeout before reading a budget, then tighten its deadline before starting work. | deadlines, asyncio |
| [Wait for a Newer Snapshot with an asyncio Condition](wait-for-a-newer-snapshot-with-an-asyncio-condition.md) | recipe | Let several consumers wait for a newer snapshot without losing an update that arrived before they started waiting. | conditions, asyncio |

[Back to topics](README.md#snippets)

### Context and ordering

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Isolate asyncio Completion Callbacks from Request Context](isolate-asyncio-completion-callbacks-from-request-context.md) | recipe | Stop a background completion callback from inheriting the request label active when it was registered. | contextvars, asyncio |
| [Start One Thread with an Explicit ContextVar Inheritance Policy](start-one-thread-with-an-explicit-contextvar-inheritance-policy.md) | recipe | Choose whether a new thread inherits the caller's context variables or starts with an empty context. | contextvars, threading |
| [Submit a Callable with a Snapshot of the Current Context](submit-a-callable-with-a-snapshot-of-the-current-context.md) | recipe | Copy the caller's context at submission time so each thread-pool job sees the right context variables. | contextvars |
| [Track Causal Order with Immutable Vector Clocks](track-bounded-causal-order-with-immutable-vector-clocks.md) | algorithm | Represent causal knowledge for a fixed participant set as one immutable counter per participant. | vector-clocks |

[Back to topics](README.md#snippets)

### Processes

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Exchange a Framed RPC Request and Response over a Duplex Pipe Using JSON](exchange-one-framed-json-rpc-over-a-duplex-pipe.md) | integration | Send one request and one reply over a duplex pipe using bounded UTF-8 JSON messages instead of serialized Python objects. | rpc, json |
| [Plan a Keyed Worker-Set Reload from a Coalesced SIGHUP Request](plan-a-keyed-worker-set-reload-from-a-coalesced-sighup-request.md) | pattern | Compare worker names before and after a reload request to plan membership changes without stopping any workers. | sighup |
| [Plan Worker Replacements from Generation and Restart State](plan-bounded-worker-replacements-from-generation-and-restart-state.md) | algorithm | Decide which workers need replacement by comparing their desired and observed generations and restart state. | supervision |
| [Prevent Overlapping POSIX Jobs with a Nonblocking File Lock](prevent-overlapping-posix-jobs-with-a-nonblocking-file-lock.md) | recipe | Hold a nonblocking advisory lock for one job run so a concurrent local invocation can fail immediately instead of overlapping it. | file-locking |
| [Run a Trusted Command in a Fresh Directory and Collect Required Files](run-a-trusted-command-in-a-fresh-directory-and-collect-required-files.md) | integration | Run a trusted POSIX tool in a temporary working directory and return its required files only after both the exit status and the files pass validation. | temporary-directory |
| [Stream Bounded stdout and stderr Lines from a POSIX Process](stream-bounded-stdout-and-stderr-lines-from-a-posix-process.md) | integration | Drain stdout and stderr from one shell-free POSIX child without pipe deadlock while bounding runtime, raw bytes, line length, and emitted records. | subprocess |

[Back to topics](README.md#snippets)

### Queues and scheduling

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Drain an asyncio Queue with Graceful Shutdown](drain-bounded-asyncio-queue-work-with-graceful-shutdown.md) | pattern | Drain an asyncio queue with a fixed worker pool and shut it down without sentinel values. | queue-shutdown, asyncio |
| [Drain Deferred Writes Outside the Queue Lock](drain-bounded-deferred-writes-outside-the-queue-lock.md) | pattern | Queue response bytes under a short lock, then perform potentially blocking writes without holding that queue lock. | deferred-writes, threading |
| [Fan Out Periodic Keyed Jobs Without Overlapping In-Flight Work](fan-out-periodic-keyed-jobs-without-overlapping-in-flight-work.md) | pattern | Skip a periodic job if its previous run is still queued or running in the thread pool. | periodic-jobs, threading |
| [Plan Priority Batches with an Age-Gated Tail](plan-priority-batches-with-an-age-gated-tail.md) | algorithm | Split a queue into ready batches ordered by priority and a remainder to reconsider later. | priority-queues, itertools |
| [Poll an Owned Source Until a Monotonic Idle Deadline](poll-an-owned-source-until-a-monotonic-idle-deadline.md) | pattern | Reset an idle deadline when an item arrives, but not when the source reports another empty poll. | idle-timeout |
| [Refresh an Async Value Within a Bounded Stale Window](refresh-an-async-value-within-a-bounded-stale-window.md) | pattern | Serve a stale snapshot during one background refresh, but stop serving it at the age limit. | stale-while-revalidate, asyncio |
| [Refresh Named Targets at Their Nearest Monotonic Deadline](refresh-bounded-named-targets-at-their-nearest-monotonic-deadline.md) | pattern | Schedule several refresh callbacks on one thread that sleeps until the next deadline and releases its lock before each call. | deadlines, threading |
| [Run an Async Worker on Clock-Aligned Ticks Without Catch-Up](run-an-async-worker-on-clock-aligned-ticks-without-catch-up.md) | pattern | Align an async worker to wall-clock boundaries and skip missed ticks after a slow run. | periodic-jobs, asyncio |
| [Supervise Heartbeats Against a Changing Monotonic Deadline](supervise-heartbeats-against-a-changing-monotonic-deadline.md) | pattern | Publish activity while an asynchronous operation runs, and stop accepting heartbeats once its current deadline expires. | heartbeats, asyncio |

[Back to topics](README.md#snippets)

### Resource lifetimes

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Elect One Final Releaser from Named Leases](elect-one-final-releaser-from-bounded-named-leases.md) | pattern | Choose one thread to run cleanup when the last named lease is released. | leases, threading |
| [Guard an Async Resource with Explicit Lifecycle States](guard-an-async-resource-with-explicit-lifecycle-states.md) | pattern | Serialize async starts and stops so two callers cannot initialize or close the same resource at once. | state-machine, asyncio |
| [Own One External Mount Lease with Exception-Safe Cleanup](own-one-external-mount-lease-with-exception-safe-cleanup.md) | pattern | Release a mount lease when its context exits, using an adapter for the actual mount operations. | leases |
| [Report Equal-Share Lease Ownership Excess from a Queue Snapshot](report-equal-share-lease-ownership-excess-from-a-bounded-queue-snapshot.md) | algorithm | Check whether a participant holds more than its equal share of queues, rounded up. | leases |
| [Run One Async Operation with a Resource Stack](run-one-async-operation-with-a-bounded-resource-stack.md) | pattern | Acquire async resources for one operation and release them in reverse order, even if a later acquisition fails. | async-exit-stack, asyncio |
| [Scope a Current Directory Change to One Synchronous Operation](scope-a-current-directory-change-to-one-synchronous-operation.md) | recipe | Run a legacy operation from a temporary working directory and restore the previous directory on exit. | working-directory |
| [Select a Reusable Lease for an Explicit Remaining Horizon](select-a-reusable-lease-for-an-explicit-remaining-horizon.md) | algorithm | Choose a lease whose capabilities match exactly and whose expiry reaches the end of the required interval. | leases |
| [Select an Immediate Predecessor from a Contender Snapshot](select-an-immediate-predecessor-from-a-bounded-contender-snapshot.md) | algorithm | Find the active contender immediately ahead of a participant in a revisioned queue snapshot. | leader-election |
| [Transfer Cleanup Callbacks to a New ExitStack](transfer-bounded-synchronous-cleanup-ownership-with-exitstack-pop-all.md) | pattern | Acquire several resources now and transfer cleanup to the caller without closing them on return. | exit-stack |

[Back to topics](README.md#snippets)

### Thread synchronization

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Abort a Threading Barrier When One Participant Fails Preparation](abort-a-threading-barrier-when-one-participant-fails-preparation.md) | pattern | Release the rest of a fixed group of threads when one participant cannot reach their shared barrier. | barrier, threading |
| [Acquire a Fixed Set of Keyed Thread Locks in Canonical Order](acquire-a-fixed-set-of-keyed-thread-locks-in-canonical-order.md) | pattern | Acquire keyed locks in the same order in every thread to avoid lock-order deadlocks. | lock-ordering, threading |
| [Coalesce Concurrent Thread Calls by Exact Key with One Shared Result Cell](coalesce-concurrent-thread-calls-by-exact-key-with-one-shared-result-cell.md) | pattern | Share one expensive call among threads requesting the same key, then discard its result when the call finishes. | singleflight, threading |
| [Coordinate Versioned Bytes with Compare-and-Set and Waiting](coordinate-versioned-bytes-with-compare-and-set-and-waiting.md) | pattern | Reject stale writes to a shared snapshot and let readers wait for a newer revision without missing a notification. | compare-and-set, threading |
| [Guard Readers with a Writer-Priority Read-Write Lock](guard-readers-with-a-writer-priority-read-write-lock.md) | pattern | Allow concurrent readers but make new readers wait behind a queued writer. | read-write-lock, threading |
| [Initialize One Shared Resource Lazily with Serialized Retries](initialize-one-shared-resource-lazily-with-serialized-retries.md) | pattern | Let the first thread initialize a shared resource and retry only selected construction failures. | lazy-initialization, threading |
| [Stop a Polling Worker Cooperatively with an Event](stop-a-polling-worker-cooperatively-with-an-event.md) | pattern | Use the same event to stop a polling worker and wake it from an idle wait. | cooperative-cancellation, threading |
| [Track Current and Peak Scoped Work with a Synchronized Counter](track-current-and-peak-scoped-work-with-a-synchronized-counter.md) | pattern | Track the current and peak number of operations in progress, decrementing the active count even if work raises. | counters, threading |

[Back to topics](README.md#snippets)

### Worker pools

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Collect a Bounded Thread-Pool Batch Under One Deadline](collect-a-bounded-thread-pool-batch-under-one-deadline.md) | pattern | Report successes, failures and unfinished thread-pool jobs in input order when a shared deadline expires. | deadlines |
| [Collect Thread-Pool Results and Errors as Futures Complete](collect-thread-pool-results-and-errors-as-futures-complete.md) | recipe | Run independent blocking calls in a thread pool while retaining both successful values and item-specific failures as each future finishes. | futures |
| [Limit Weighted Jobs by Available Process Capacity](run-bounded-weighted-jobs-under-shared-process-capacity.md) | pattern | Run a finite process batch while keeping the sum of declared costs for live children within one fixed capacity. | capacity-planning, multiprocessing |
| [Map a Large Iterable with a Bounded Thread-Pool Submission Buffer](map-a-large-iterable-with-a-bounded-thread-pool-submission-buffer.md) | recipe | Use the Python 3.14 thread-pool map buffer to limit lookahead while keeping results and errors in input order. | backpressure |
| [Restore Thread-Local State Between Jobs on a Reused Worker](restore-thread-local-state-between-jobs-on-a-reused-worker.md) | recipe | Keep one job's temporary thread-local value from leaking into the next job on the same worker. | thread-local, threading |
| [Reuse One Pending Future Across Non-Cancelling Poll Timeouts](reuse-one-pending-future-across-non-cancelling-poll-timeouts.md) | pattern | Keep polling the same future after a wait times out instead of submitting duplicate work. | futures, threading |
| [Reuse One Scratch Buffer per Thread Pool Worker](reuse-one-scratch-buffer-per-thread-pool-worker.md) | recipe | Give each pool thread a reusable byte buffer without letting old bytes contaminate the next checksum. | thread-local, threading |
| [Run One Trusted Stateless Function in a Short-Lived Subinterpreter](run-one-trusted-stateless-function-in-a-short-lived-subinterpreter.md) | pattern | Run a trusted function in a fresh Python interpreter and destroy the interpreter afterward. | subinterpreters |
| [Run Thread Work by Priority and Submission Order](run-bounded-thread-work-by-priority-and-submission-order.md) | pattern | Order pending jobs by priority and break ties by submission order in a thread pool with a bounded queue. | priority-queues, threading |

[Back to topics](README.md#snippets)
<!-- catalog:category:end -->
