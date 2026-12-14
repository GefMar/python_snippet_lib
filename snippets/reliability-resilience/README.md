# Reliability and Resilience

[All categories](../../README.md)

Set deadlines, retry safely and resume work after a partial failure.

## Snippets

<!-- catalog:category:start -->
[Caching and fallbacks](README.md#caching-and-fallbacks) (5) · [Checkpointing](README.md#checkpointing) (6) · [Deadlines and scheduling](README.md#deadlines-and-scheduling) (7) · [Flow control](README.md#flow-control) (9) · [Ordering and recovery](README.md#ordering-and-recovery) (4) · [Retry and backoff](README.md#retry-and-backoff) (9)

### Caching and fallbacks

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Build a Send Context Only When the Snapshot Is Missing or Stale](build-a-send-context-only-when-the-snapshot-is-missing-or-stale.md) | recipe | Build a send context on first use or when its input revision changes, and reuse even an empty context on a cache hit. | freshness |
| [Cache Exact String Keys and Byte Values Under Entry and Content-Byte LRU Caps](cache-exact-string-keys-and-byte-values-under-entry-and-content-byte-lru-caps.md) | pattern | Evict the least recently used byte values until both the entry count and retained byte count fit their limits. | lru-cache |
| [Cache Values with a Monotonic TTL and Early Jitter](cache-values-with-a-monotonic-ttl-and-early-jitter.md) | recipe | Stagger cache expirations with early jitter and distinguish cached None values from misses. | ttl |
| [Replay a Frozen Read Outcome for an Exact Access Budget](replay-a-frozen-read-outcome-for-an-exact-access-budget.md) | pattern | Refresh a cached result after a fixed number of accesses without serializing calls for unrelated keys. | replay, threading |
| [Resolve Incoming Configuration with Last-Known-Good Values](resolve-incoming-configuration-with-last-known-good-values.md) | pattern | Keep valid configuration entries when another entry fails, and report which values fell back or were rejected. | last-known-good |

[Back to topics](README.md#snippets)

### Checkpointing

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Commit a Source Checkpoint Only After the Sink Accepts a Batch](commit-a-source-checkpoint-only-after-the-sink-accepts-a-batch.md) | pattern | Advance a checkpoint only after the sink confirms durable storage of the whole batch. | checkpoints |
| [Compensate Completed Workflow Steps in Reverse Order](compensate-completed-workflow-steps-in-reverse-order.md) | pattern | Undo completed steps after a later failure while preserving the original exception. | compensation, inspect |
| [Plan a Versioned Transition for the Current Workflow Attempt](plan-a-versioned-transition-for-the-current-workflow-attempt.md) | pattern | Reject workflow changes based on a different attempt or an outdated revision. | state-machine, threading |
| [Plan Recovery Across Object and Metadata Publication States](plan-recovery-across-object-and-metadata-publication-states.md) | algorithm | Choose the next recovery step after an interruption between writing an object and publishing its metadata. | reconciliation |
| [Plan Remaining Stages from a Validated Completed Prefix](plan-remaining-stages-from-a-validated-completed-prefix.md) | algorithm | Resume a workflow only if completed stages exactly match the beginning of the current plan. | resumption |
| [Reduce Acknowledgements into Exactly-Once Completions](reduce-bounded-acknowledgements-into-exactly-once-completions.md) | algorithm | Reconcile acknowledgements by item and source to find which items are complete and which confirmations are missing. | acknowledgements |

[Back to topics](README.md#snippets)

### Deadlines and scheduling

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Assign Stable Schedule Slots with a Digest](assign-stable-schedule-slots-with-a-digest.md) | algorithm | Assign a key to the same schedule slot across processes without relying on Python's randomized string hash. | jitter |
| [Classify an Owner-Scoped Heartbeat Lease Snapshot](classify-an-owner-scoped-heartbeat-lease-snapshot.md) | algorithm | Check whether a requested lease operation fits the observed owner and heartbeat without granting the lease. | leases |
| [Plan Once-only Cancellation for Expired Tasks](plan-once-only-cancellation-for-expired-tasks.md) | pattern | Claim each expired task atomically before sending one idempotent cancellation request. | cancellation |
| [Plan One Periodic-Service Step from an Explicit Monotonic Snapshot](plan-one-periodic-service-step-from-an-explicit-monotonic-snapshot.md) | algorithm | Decide whether a periodic service should wait, start, stop or expire at a given monotonic time. | periodic-jobs |
| [Propagate a Monotonic Deadline with ContextVar](propagate-a-monotonic-deadline-with-contextvar.md) | pattern | Share a monotonic deadline across nested calls instead of restarting the timeout at each layer. | contextvars |
| [Schedule the Next Review by Outcome and Scan Coverage](schedule-the-next-review-from-outcome-and-bounded-coverage.md) | algorithm | Schedule the next review using both the outcome and the fraction of the scan that finished. | scheduling |
| [Wait for a Predicate Until a Monotonic Deadline](wait-for-a-predicate-until-a-monotonic-deadline.md) | recipe | Poll a predicate until it succeeds or the shared monotonic deadline expires. | polling |

[Back to topics](README.md#snippets)

### Flow control

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Adjust a Bounded Batch Size from Processing Time](adjust-a-bounded-batch-size-from-processing-time.md) | algorithm | Adjust the next batch size only when a full batch runs faster or slower than the target time range. | adaptive-batching |
| [Classify Weighted Threshold Reachability from One Snapshot](classify-weighted-threshold-reachability-from-one-snapshot.md) | algorithm | Check whether a weighted threshold is met, still reachable or impossible even if all unknown outcomes count in favor. | quorum |
| [Flush Fixed-Size Batches Through a Scoped Sink](flush-fixed-size-batches-through-a-scoped-sink.md) | pattern | Batch pushed items by count and flush the last partial batch only on a successful exit. | batching |
| [Hold a Switch Active Through a Monotonic Cooldown](hold-a-switch-active-through-a-monotonic-cooldown.md) | pattern | Keep a switch active until a full cooldown has passed since the last high reading. | cooldown |
| [Model Independent Blocking Reasons as an Immutable Set](model-independent-blocking-reasons-as-an-immutable-set.md) | pattern | Track each reason for blocking an operation so clearing one reason does not clear unrelated blockers. | blockers |
| [Plan One Discrete Token-Bucket Admission from an Explicit Tick Snapshot](plan-one-discrete-token-bucket-admission-from-an-explicit-tick-snapshot.md) | algorithm | Refill an integer token bucket, decide whether to admit a request and return the new revision to store. | token-bucket |
| [Plan Readiness Recovery Through a Monotonic Reset Cooldown](plan-readiness-recovery-through-a-monotonic-reset-cooldown.md) | pattern | Plan a reset after a readiness failure without repeatedly resetting a service that is still recovering. | cooldown |
| [Reduce a Serialized Circuit Breaker Through Explicit Events](reduce-a-serialized-circuit-breaker-through-explicit-events.md) | pattern | Model a circuit breaker that admits one operation at a time and allows a recovery probe after the cooldown. | circuit-breaker |
| [Require Every Sample to Pass During a Monotonic Window](require-every-sample-to-pass-during-a-monotonic-window.md) | recipe | Check that a condition holds at every observation, stopping as soon as one sample fails. | health-checks |

[Back to topics](README.md#snippets)

### Ordering and recovery

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Classify Non-Negative Sequence Numbers with a Sliding Bitmap Window](classify-non-negative-sequence-numbers-with-a-sliding-bitmap-window.md) | algorithm | Detect duplicates and stale sequence numbers with a sliding bitmap instead of storing every accepted number. | sliding-window |
| [Encode and Decode Bounded Bytes with a Fixed Extended Hamming(8,4) SECDED Profile](encode-and-decode-bounded-bytes-with-a-fixed-extended-hamming-8-4-secded-profile.md) | algorithm | Protect every four-bit nibble with one byte-sized codeword that can correct one unknown flipped bit or detect exactly two flipped bits. | hamming-code, itertools |
| [Recover One Missing Equal-Length Byte Shard with XOR Parity](recover-one-missing-equal-length-byte-shard-with-xor-parity.md) | algorithm | Add one bytewise parity shard that can reconstruct exactly one known missing position among equal-length data shards. | xor-parity, itertools |
| [Suppress Stale Keyed Events with Strictly Increasing Sequence Numbers](suppress-stale-keyed-events-with-strictly-increasing-sequence-numbers.md) | algorithm | Classify each event as new or stale by comparing its sequence number with the latest accepted number for that key. | deduplication |

[Back to topics](README.md#snippets)

### Retry and backoff

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Decide Whether a Work Snapshot Permits a New Attempt](decide-whether-a-bounded-work-snapshot-permits-a-new-attempt.md) | algorithm | Check whether a new attempt would overlap existing work in the same scope. | admission-control |
| [Plan an Idempotent Retry from an Allowlisted Target Hint](plan-an-idempotent-retry-from-an-allowlisted-target-hint.md) | algorithm | Plan one retry of an idempotent operation without letting an untrusted target hint escape a closed allowlist. | idempotency |
| [Plan Full-Jitter Exponential Retry Delays Under a Cumulative Wait Budget](plan-full-jitter-exponential-retry-delays-under-a-cumulative-wait-budget.md) | algorithm | Plan randomized retry delays that cannot add up to more than the total waiting budget. | exponential-backoff |
| [Plan One Retry Admission from a Success-Coupled Budget Snapshot](plan-one-retry-admission-from-a-success-coupled-budget-snapshot.md) | algorithm | Limit retries to a budget earned by successful first attempts during the same accounting period. | retry-budget |
| [Poll a Remote Operation Within Deadline and Failure Budgets](poll-a-remote-operation-within-deadline-and-failure-budgets.md) | integration | Poll a remote operation with separate limits on elapsed time, total reads and consecutive transient failures. | polling |
| [Poll with Deterministic Capped Backoff Under One Monotonic Deadline](poll-with-deterministic-capped-backoff-under-one-monotonic-deadline.md) | recipe | Probe immediately and then reduce polling pressure with a deterministic capped delay while preserving one absolute monotonic deadline. | polling |
| [Resolve a Guarded Retry Decision from Operation and Worker Policies](resolve-a-guarded-retry-decision-from-operation-and-worker-policies.md) | algorithm | Consult a worker's retry policy only when the operation explicitly defers the decision. | retry-policy |
| [Retry a Safe Operation on Selected Exceptions Before a Deadline](retry-a-safe-operation-on-selected-exceptions-before-a-deadline.md) | recipe | Retry a repeatable operation only on selected exceptions while limiting both attempts and the time available to start another call. | deadlines |
| [Retry Only Eligible Items in a Bounded Batch](retry-only-eligible-items-in-a-bounded-batch.md) | pattern | Retry only idempotent items with explicitly retryable responses while retaining every item that has already reached a final outcome. | partial-failures, itertools |

[Back to topics](README.md#snippets)
<!-- catalog:category:end -->
