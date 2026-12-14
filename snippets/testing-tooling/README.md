# Testing and Tooling

[All categories](../../README.md)

Build repeatable tests, isolate failures and inspect Python code without running it.

## Snippets

<!-- catalog:category:start -->
[Behavioral checks](README.md#behavioral-checks) (12) · [Build artifacts](README.md#build-artifacts) (6) · [Command line](README.md#command-line) (3) · [Concurrency tests](README.md#concurrency-tests) (8) · [Debugging and profiling](README.md#debugging-and-profiling) (6) · [Fixtures](README.md#fixtures) (14) · [Mocking](README.md#mocking) (12) · [Runtime introspection](README.md#runtime-introspection) (8) · [Source analysis](README.md#source-analysis) (13) · [Test data](README.md#test-data) (13) · [Text and diffs](README.md#text-and-diffs) (5)

### Behavioral checks

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Assert an Exact Iterator Pull Budget with a Fail-Closed Probe](assert-an-exact-iterator-pull-budget-with-a-fail-closed-probe.md) | testing-technique | Wrap a bounded tuple in a test iterator that counts source pulls and raises an assertion before a consumer can exceed the declared budget. | iterators |
| [Assert Structured LogRecord Fields Without Matching Rendered Text](assert-structured-logrecord-fields-without-matching-rendered-text.md) | testing-technique | Assert the fields on captured log records without depending on message wording or formatting. | logging |
| [Audit a Bytes Codec Against Canonical Round-Trip Cases](audit-a-bounded-bytes-codec-against-canonical-round-trip-cases.md) | testing-technique | Audit a bytes codec against explicit canonical cases, detecting exceptions, unstable results, oversized outputs, non-canonical encodings, and round-trip mismatches. | round-trip |
| [Audit a Less-Than Relation for Strict Weak Ordering](audit-a-bounded-less-than-relation-for-strict-weak-ordering.md) | testing-technique | Audit a custom less-than callback on a bounded sample before using it with an algorithm that expects a strict weak ordering. | ordering |
| [Audit an Equality and Hash Profile for Trusted Values](audit-a-bounded-equality-and-hash-profile-for-trusted-values.md) | testing-technique | Exercise equality and hashing on a small fixture before relying on its values as dictionary keys or set members. | hashing |
| [Capture Unraisable Exception Types in a Scoped Test](capture-unraisable-exception-types-in-a-scoped-test.md) | testing-technique | Assert which exception types Python reports from an operation whose error cannot propagate to the caller. | unraisable-exceptions |
| [Check a Complete History for Linearizability Against a Deterministic Model](check-a-bounded-complete-history-for-linearizability-against-a-deterministic-model.md) | testing-technique | Decide whether one small completed concurrent history can be explained by a legal sequential execution that respects real-time precedence. | linearizability |
| [Check a Decorated Call Against Both Public and Wrapper Signatures](check-a-decorated-call-against-both-public-and-wrapper-signatures.md) | testing-technique | Find a wrapper that advertises a keyword it cannot accept without running the decorated operation. | signature, functools |
| [Count Representable Steps Between Finite Binary64 Values](count-representable-steps-between-finite-binary64-values.md) | recipe | Measure how many adjacent floating-point steps separate two finite results, counting both signed zeros as one value. | floating-point, struct |
| [Find a Shortest Invariant Violation in a Deterministic State Model](find-a-shortest-invariant-violation-in-a-bounded-deterministic-state-model.md) | testing-technique | Explore a small deterministic state model in breadth-first order and return a shortest action trace whose resulting state violates an invariant. | model-checking |
| [Find the Lexicographically First Shortest Word Distinguishing Two States of a Complete DFA](find-the-lexicographically-first-shortest-word-distinguishing-two-states-of-a-bounded-complete-dfa.md) | testing-technique | Produce the smallest reproducible input word that proves two states of one complete DFA accept different suffix languages. | automata, breadth-first-search |
| [Verify Synchronous Generator Cleanup Before and After First Next](verify-synchronous-generator-cleanup-before-and-after-first-next.md) | testing-technique | Test whether closing a synchronous generator runs cleanup after iteration begins and skips it before the body starts. | generator-cleanup |

[Back to topics](README.md#snippets)

### Build artifacts

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Attach a Validated Internal Size Breakdown to One Artifact Report](attach-a-validated-internal-size-breakdown-to-one-artifact-report.md) | recipe | Attach a validated deep copy of an inclusive size hierarchy without replacing the artifact's authoritative total size. | artifact-size |
| [Build a Collision-Audited Artifact Copy Plan](build-a-collision-audited-artifact-copy-plan.md) | algorithm | Turn ordered successful task results and already-resolved artifact candidates into one deterministic, immutable copy manifest. | path-collisions |
| [Build a Release DAG Around a Manual Barrier](build-a-bounded-release-dag-around-a-manual-barrier.md) | pattern | Build a deterministic prepare-barrier-release graph in which one explicit manual decision separates all preparation work from every release step. | dependency-graph |
| [Group Text Artifacts by Normalized Body for Review](group-generated-text-artifacts-by-exact-body-for-review.md) | testing-technique | Group already-rendered text artifacts by complete normalized UTF-8 bytes so reviewers inspect each distinct body once without losing its intended output names. | deduplication |
| [Prune Named Generated Subtrees with Top-Down Path.walk](prune-named-generated-subtrees-with-top-down-path-walk.md) | recipe | List source files in a scratch tree without visiting directories designated as generated output. | directory-traversal |
| [Refresh a Cached Path.info Classification After Replacing an Entry](refresh-a-cached-path-info-classification-after-replacing-an-entry.md) | testing-technique | Recheck a path after changing its directory entry so a cached file type does not hide the replacement. | pathlib |

[Back to topics](README.md#snippets)

### Command line

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Apply a Reusable Click Option Bundle to Subcommands](apply-a-reusable-click-option-bundle-to-subcommands.md) | integration | Apply the same Click option declarations to several subcommands while creating independent option objects for every command. | click |
| [Build Configuration Help from Dataclass Field Docs](build-configuration-help-from-dataclass-field-docs.md) | recipe | Collect ordered help text for documented configuration fields without constructing a configuration instance. | dataclasses |
| [Check POSIX Command Discovery with an Explicit Search Path](check-posix-command-discovery-with-an-explicit-search-path.md) | testing-technique | Test command lookup order in temporary directories without running a program or modifying the process search path. | path-lookup |

[Back to topics](README.md#snippets)

### Concurrency tests

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Capture One Failing asyncio Callback by Handle](capture-one-failing-asyncio-callback-by-handle.md) | testing-technique | Check the failure of one scheduled callback without mistaking another callback's exception for the expected one. | asyncio |
| [Capture Uncaught Worker Errors with a Scoped Thread Hook](capture-uncaught-worker-errors-with-a-scoped-thread-hook.md) | testing-technique | Verify which exception escaped a worker thread without parsing its traceback or retaining the exception object. | threading, unittest |
| [Check Async Fixture Order and Context with IsolatedAsyncioTestCase](check-async-fixture-order-and-context-with-isolated-asyncio-test-case.md) | testing-technique | Check which async cleanup steps still run after setup fails and which context each step observes. | asyncio, unittest |
| [Drive sched Events Deterministically with a Manually Advanced Clock](drive-sched-events-deterministically-with-a-manually-advanced-clock.md) | testing-technique | Exercise a finite Python scheduler scenario without sleeping by injecting an integer clock whose delay function advances virtual time immediately. | fake-clock |
| [Find Newly Pending Tasks at an asyncio Test Boundary](find-newly-pending-tasks-at-an-asyncio-test-boundary.md) | testing-technique | Report tasks that appeared during an async test operation and are still unfinished at its checkpoint. | asyncio |
| [Wait for a Test Child to Announce Its Endpoint and Reap It on Exit](wait-for-a-test-child-to-announce-its-endpoint-and-reap-it-on-exit.md) | testing-technique | Use the address and assigned port reported by the child you started, and take responsibility for stopping it before waiting for readiness. | subprocess |
| [Wait for Every Named Connector Under One Shared Deadline](wait-for-every-named-connector-under-one-shared-deadline.md) | testing-technique | Wait concurrently for one predicate match from every owned connector while all participants share the same absolute monotonic deadline. | deadlines, threading |
| [Wait for Named Queue Conditions Under One Monotonic Deadline](wait-for-named-queue-conditions-under-one-monotonic-deadline.md) | testing-technique | Wait for several order-independent message conditions while sharing one monotonic timeout and a finite consumption budget. | queues |

[Back to topics](README.md#snippets)

### Debugging and profiling

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Capture Executed Lines for One Code Object with sys.monitoring](capture-executed-lines-for-one-code-object-with-sys-monitoring.md) | testing-technique | Capture the source lines reached in one Python code object during a scoped diagnostic run. | sys-monitoring |
| [Extract Native-Test Failure Highlights](extract-bounded-native-test-failure-highlights.md) | recipe | Extract a small, attributed set of diagnostic lines from already bounded native-test stdout and stderr without treating the result as a complete report. | failure-reports |
| [Locate the Innermost Failing Expression as UTF-8 Byte Columns](locate-the-innermost-failing-expression-as-utf-8-byte-columns.md) | testing-technique | Retrieve the source coordinates for the innermost runtime failure in a Python traceback. | traceback |
| [Measure Repeated Call Batches with an Injected timeit Clock](measure-repeated-call-batches-with-an-injected-timeit-clock.md) | testing-technique | Verify the number of timed calls and the per-call calculation without depending on machine speed. | timeit |
| [Parse a Debugger Function Listing into Canonical Source Locations](parse-a-bounded-debugger-function-listing-into-canonical-source-locations.md) | testing-technique | Parse a narrow, size-bounded GNU GDB function-listing snapshot into deterministic source locations without reading binaries or source files. | source-locations |
| [Profile One Synchronous Workload and Read Call Counts](profile-one-synchronous-workload-and-read-call-counts.md) | testing-technique | Measure how often a function ran during one diagnostic workload without adding counters to the function. | cprofile |

[Back to topics](README.md#snippets)

### Fixtures

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Clean Up unittest Fixtures When setUp Fails with enterContext](clean-up-unittest-fixtures-when-setup-fails-with-entercontext.md) | testing-technique | Keep a context-managed fixture alive throughout a unittest case and release it even when later setup work raises. | cleanup, unittest |
| [Compare a Text Capture Against a Golden Fixture](compare-a-bounded-text-capture-against-a-golden-fixture.md) | testing-technique | Compare an already captured exit status and text streams with an exact golden record while keeping mismatch diagnostics deterministic and bounded. | golden-files, difflib |
| [Copy a Test Fixture Tree with an Explicit Symlink Policy](copy-a-test-fixture-tree-with-an-explicit-symlink-policy.md) | testing-technique | Give a test its own writable fixture directory and choose whether source symlinks stay links in the copy. | symlinks |
| [Identify a Corrupted Member in an Owned In-Memory ZIP Fixture](identify-a-corrupted-member-in-an-owned-in-memory-zip-fixture.md) | testing-technique | Check member data in a small test-owned ZIP and identify the first damaged member without extracting files. | zip |
| [Preview a Small Stored ZIP Site on an Ephemeral Loopback Port](preview-a-small-stored-zip-site-on-an-ephemeral-loopback-port.md) | testing-technique | Preview a tiny static site over real HTTP without extracting its files or reserving a fixed port. | zip, http |
| [Render Request Snapshots into a Length-Framed Replay Payload](render-bounded-request-snapshots-into-a-length-framed-replay-payload.md) | recipe | Render a finite immutable tuple of already-sanitized request snapshots into deterministic length-framed bytes without parsing logs or performing replay. | replay, framing |
| [Report Independent Table Cases with unittest subTest](report-independent-table-cases-with-unittest-subtest.md) | testing-technique | Run a table of small checks in one unittest method and report each failing row under its own label. | unittest |
| [Report Surplus and Shortage in a Fixture Using Signed Counts](report-surplus-and-shortage-in-a-fixture-using-signed-counts.md) | testing-technique | Report extra and missing occurrences separately when the same item can appear more than once. | counters |
| [Run Trusted Doctest Examples with an Explicit Namespace](run-trusted-doctest-examples-with-an-explicit-namespace.md) | testing-technique | Verify a trusted in-memory Python transcript against named dependencies and capture any mismatch for a test report. | doctest |
| [Select unittest Methods by Pattern and Reject Empty Runs](select-unittest-methods-by-pattern-and-reject-empty-runs.md) | testing-technique | Reject a mistyped test selector before it produces a successful run with zero tests. | unittest |
| [Test Fixed-Width Header Changes in a Private File Mapping](test-fixed-width-header-changes-in-a-private-file-mapping.md) | testing-technique | Give a binary parser a modified fixed-width header while preserving the original bytes of a shared test fixture. | mmap |
| [Test Repeated File Opens with Independent In-Memory Cursors](test-repeated-file-opens-with-independent-in-memory-cursors.md) | testing-technique | Give each test reader its own cursor so reopening a name does not inherit the previous reader's position or closed state. | file-io |
| [Test Short Reads with a Fragmented In-Memory Stream](test-short-reads-with-a-fragmented-in-memory-stream.md) | testing-technique | Force short positive reads in a blocking stream fixture so a record reader cannot mistake partial progress for EOF. | fragmented-reads |
| [Trace Transaction Boundaries in a SQLite Test Fixture](trace-transaction-boundaries-in-a-sqlite-test-fixture.md) | testing-technique | Observe the transaction statements a SQLite connection executes and verify the resulting rows in the same test. | sqlite |

[Back to topics](README.md#snippets)

### Mocking

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Capture Mutable Mock Arguments at Call Time](capture-mutable-mock-arguments-at-call-time.md) | testing-technique | Record the observable values of a reused mutable argument before the caller changes it between mock calls. | mutable-arguments, unittest |
| [Inject a Selected Failure While Delegating Other Calls to a Real Function](inject-a-selected-failure-while-delegating-other-calls-to-a-real-function.md) | testing-technique | Make one input fail in a test while the other inputs still exercise a real operation. | fault-injection, unittest |
| [Inject One Failure at Every Ordered Checkpoint](inject-one-failure-at-every-ordered-checkpoint.md) | pattern | Exercise one deterministic scenario repeatedly so a dedicated exception escapes from each declared checkpoint in turn. | fault-injection |
| [Patch a Real Property with PropertyMock and Restore It on Error](patch-a-real-property-with-propertymock-and-restore-it-on-error.md) | testing-technique | Control what code reads from a real property without changing the instance or leaving the class patched. | property-mock, unittest |
| [Restore a Shared Mapping After a Failing Test with patch.dict](restore-a-shared-mapping-after-a-failing-test-with-patch-dict.md) | testing-technique | Install an exact test configuration in a shared dictionary and restore its original entries even if the operation raises. | patch-dict, unittest |
| [Seal Test Mocks Against Unconfigured Collaborator Calls](seal-test-mocks-against-unconfigured-collaborator-calls.md) | testing-technique | Reject unexpected collaborator calls even when the method exists on the real interface. | seal, unittest |
| [Verify Call Order Across Attached Mocks](verify-call-order-across-multiple-mocks-with-attach-mock.md) | testing-technique | Verify that calls to separate dependencies happen in one expected order, such as recording a message before acknowledging it. | call-order, unittest |
| [Verify Calls to a Standalone Function with Autospec](verify-calls-to-a-standalone-function-with-create-autospec.md) | testing-technique | Test that a small unit calls one injected standalone function with the exact supported arguments, order, and call count. | autospec, unittest |
| [Verify Instance Receivers When Patching a Method with Autospec](verify-instance-receivers-when-patching-a-method-with-autospec.md) | testing-technique | Verify which instance received each method call while replacing the method for an entire class. | autospec, unittest |
| [Verify Ordered HTTP Client Expectations with Bounded Mismatch Reports](verify-ordered-http-client-expectations-with-bounded-mismatch-reports.md) | testing-technique | Test an HTTP client through a finite in-memory transport that consumes only exact ordered expectations and reports mismatches without echoing request values. | http |
| [Verify the Exact Call and Await Sequences of an AsyncMock](verify-that-an-async-collaborator-is-called-and-awaited-exactly.md) | testing-technique | Verify that a local unit both calls and awaits one asynchronous collaborator with one exact bounded interaction sequence. | async-mock, unittest |
| [Wait for a Cross-Thread Callback with ThreadingMock Instead of Sleeping](wait-for-a-cross-thread-callback-with-threadingmock-instead-of-sleeping.md) | testing-technique | Test one finite worker thread by waiting for an exact mock call and its completion under one monotonic deadline instead of guessing a sleep duration. | threading-mock, unittest |

[Back to topics](README.md#snippets)

### Runtime introspection

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Find a Top-Level Module Candidate Without Importing It](find-a-top-level-module-candidate-without-importing-it.md) | testing-technique | Identify the candidate that Python's path-based finder selects for a top-level module name in an explicit directory order. | importlib |
| [Inspect Named Class Attributes Without Invoking Descriptors](inspect-bounded-named-class-attributes-without-invoking-descriptors.md) | testing-technique | Classify selected raw class attributes without binding methods, evaluating properties, invoking custom descriptor hooks, or retaining the inspected objects. | descriptors, inspect |
| [Invalidate Cached ABC Eligibility After Virtual Subclass Registration](invalidate-cached-abc-eligibility-after-virtual-subclass-registration.md) | testing-technique | Discard stale application cache entries when a virtual subclass is registered. | abstract-methods, functools |
| [Inventory Live Function Dependencies by Binding Scope](inventory-live-function-dependencies-by-binding-scope.md) | testing-technique | List the external names a live Python function resolves from its closure, module globals, or builtins. | closures, inspect |
| [Map Top-Level Imports to Their Distribution Providers](map-top-level-imports-to-their-distribution-providers.md) | recipe | Find all distribution names associated with a top-level import without importing the target module. | importlib, unittest |
| [Report Duplicate Entry Point Names Without Loading Plugins](report-duplicate-entry-point-names-without-loading-plugins.md) | testing-technique | Identify colliding plugin names within one entry point group and report the distribution and target behind each claim. | entry-points |
| [Report Missing and Unknown Keys from a TypedDict Declaration](report-missing-and-unknown-keys-from-a-typeddict-declaration.md) | testing-technique | Report missing required keys and unexpected key names in one pass. | typeddict |
| [Report Missing Declared Protocol Members Without Binding Descriptors](report-missing-declared-protocol-members-without-binding-descriptors.md) | testing-technique | List the protocol member names a candidate lacks under static attribute lookup. | protocol, inspect |

[Back to topics](README.md#snippets)

### Source analysis

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Audit Python Source for Tab-Width-Independent Indentation](audit-bounded-python-source-for-tab-width-independent-indentation.md) | testing-technique | Detect Python indentation whose block structure changes with the assumed tab width, while keeping ambiguity separate from tokenization failures and never executing the bounded source. | indentation |
| [Capture Syntax Warnings Without Executing Python Source](capture-syntax-warnings-without-executing-python-source.md) | testing-technique | Collect compiler warnings with their line numbers before running generated Python code. | syntax-warnings |
| [Classify Interactive Python Source as Complete, Incomplete, or Invalid](classify-bounded-interactive-python-source-as-complete-incomplete-or-invalid.md) | testing-technique | Classify bounded interactive Python source as complete, incomplete, or invalid with the single-input compiler grammar while discarding bytecode and never executing it. | interactive-input |
| [Compare Python Expressions Structurally without Execution](compare-bounded-python-expressions-structurally-without-execution.md) | testing-technique | Compare the syntax trees of two bounded Python expressions while ignoring source locations and never executing either expression. | ast |
| [Decode Python Source Bytes with Python Encoding Detection](decode-bounded-python-source-bytes-with-tokenize-detect-encoding.md) | testing-technique | Decode bounded Python source bytes under Python's own BOM and encoding-cookie rules without losing the prefix consumed during detection. | encoding |
| [Extract a Static Python Annotation Index without Evaluation](extract-a-bounded-static-python-annotation-index-without-evaluation.md) | testing-technique | Index selected Python annotations from source text while preserving their exact spelling and never evaluating the expressions they contain. | annotations, ast |
| [Extract Doctest Examples Without Executing Them](extract-bounded-doctest-examples-without-executing-them.md) | testing-technique | Extract source, expected output, exception text, location, indentation, and option overrides from a bounded doctest transcript without compiling or executing any example. | doctest |
| [Extract Function Default Expressions from Python Source](extract-function-default-expressions-from-python-source.md) | testing-technique | Inspect the written defaults of a function without importing its module or evaluating any of the expressions. | ast |
| [Find Repeated Literal Dictionary Keys Without Executing Python](find-repeated-literal-dictionary-keys-without-executing-python.md) | testing-technique | Report repeated direct scalar keys inside each Python dictionary display without importing the module. | duplicate-keys, ast |
| [Find Top-Level Definitions with Missing Docstrings Without Importing Source](find-top-level-definitions-with-missing-docstrings-without-importing-source.md) | testing-technique | List public functions and classes that lack a meaningful first string statement without importing the module. | docstrings, ast |
| [Index Python Scope Bindings with symtable without Execution](index-bounded-python-scope-bindings-with-symtable-without-execution.md) | testing-technique | Inspect how the Python compiler classifies bounded source bindings and closure relationships without executing the source. | symtable |
| [Inventory Python Type Ignore Comments Without Matching String Literals](inventory-python-type-ignore-comments-without-matching-string-literals.md) | recipe | List type suppression comments by line number and tag without counting examples inside string literals. | type-comments, ast |
| [Replace Selected Python NAME Tokens without Touching Strings or Comments](replace-selected-python-name-tokens-without-touching-strings-or-comments.md) | recipe | Replace selected lexical Python NAME tokens while preserving every code point outside their spans. | tokenization |

[Back to topics](README.md#snippets)

### Test data

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Audit a Test Matrix for Complete Pairwise Coverage](audit-a-bounded-test-matrix-for-complete-pairwise-coverage.md) | testing-technique | Verify that every value of each parameter appears with every value of every other parameter in at least one declared test row. | pairwise-testing |
| [Audit Boolean Test Rows for Unique-Cause MC/DC Coverage](audit-bounded-boolean-test-rows-for-unique-cause-mc-dc-coverage.md) | testing-technique | Show whether observed Boolean test rows demonstrate that each condition can independently change one decision. | mcdc |
| [Enumerate Binary Gray-Code Test Cases with the Changed Bit](enumerate-binary-gray-code-test-cases-with-the-changed-bit.md) | testing-technique | Enumerate every assignment of a small set of switches while changing one switch between consecutive test cases. | gray-code |
| [Enumerate Every Contiguous Chunking of Bounded Bytes for Stream Tests](enumerate-every-contiguous-chunking-of-bounded-bytes-for-stream-tests.md) | testing-technique | Enumerate every way to divide a short byte payload into non-empty contiguous chunks so stream behavior can be checked independently of fragmentation. | chunking, itertools |
| [Enumerate Every Topological Order of a Tiny DAG for Schedule Tests](enumerate-every-topological-order-of-a-tiny-dag-for-schedule-tests.md) | testing-technique | Enumerate every valid execution order of a tiny dependency graph so schedule tests can expose hidden ordering assumptions. | topological-sort |
| [Generate a Deterministic Pairwise-Covering Matrix from Closed String Parameters](generate-a-deterministic-pairwise-covering-matrix-from-closed-string-parameters.md) | testing-technique | Generate test rows that cover every cross-parameter pair without expanding the complete Cartesian product. | pairwise-testing |
| [Generate a Minimal Cyclic Test Sequence Covering Every Fixed-Length Symbol Word](generate-a-minimal-cyclic-test-sequence-covering-every-fixed-length-symbol-word.md) | testing-technique | Generate the lexicographically smallest shortest cycle whose fixed-length windows cover every word over one bounded ordered alphabet. | de-bruijn-sequence |
| [Generate a One-Edit Byte Mutation Corpus](generate-a-bounded-one-edit-byte-mutation-corpus.md) | testing-technique | Generate a deterministic, globally deduplicated corpus containing every admitted one-byte deletion, substitution, and insertion around a short seed. | mutation-testing, itertools |
| [Generate a Seeded Metric with Bounded Flapping Runs](generate-a-seeded-metric-with-bounded-flapping-runs.md) | testing-technique | Produce deterministic test metric values whose flapped state persists for a bounded randomly chosen run. | synthetic-data |
| [Generate Binary64 Boundary Probes with math.nextafter](generate-binary64-boundary-probes-with-math-nextafter.md) | testing-technique | Generate exact representable floating-point neighbors on both sides of bounded finite centers instead of guessing decimal epsilon values. | floating-point, struct |
| [Generate Integer Boundary Probes Around Closed Cut Points](generate-integer-boundary-probes-around-closed-cut-points.md) | testing-technique | Generate a small deterministic set of signed-integer test inputs at, immediately below, and immediately above declared cut points. | boundary-values |
| [Replay a Randomized Test Case from a Generator Checkpoint](replay-a-randomized-test-case-from-a-generator-checkpoint.md) | testing-technique | Replay one randomized test case from the point where it started, without running the earlier draws again. | random-state |
| [Shrink a Failing Sequence to a One-Deletion-Minimal Subsequence](shrink-a-bounded-failing-sequence-to-a-one-deletion-minimal-subsequence.md) | testing-technique | Remove steps from a reproducibly failing sequence until no single retained step can be removed without making the failure disappear. | shrinking |

[Back to topics](README.md#snippets)

### Text and diffs

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Audit a Directive Tree with Isolated Inherited Context](audit-a-bounded-directive-tree-with-isolated-inherited-context.md) | pattern | Audit an immutable directive tree in source order while isolating context changes at each nested scope. | inheritance |
| [Keep Repeated Tokens in Matching Blocks with SequenceMatcher](keep-repeated-tokens-in-matching-blocks-with-sequence-matcher.md) | testing-technique | Find matching spans in two token sequences when frequently repeated tokens carry meaning in the comparison. | difflib |
| [Parse a Space-Indented Test Outline into Leaf Paths](parse-a-bounded-space-indented-test-outline-into-leaf-paths.md) | algorithm | Turn one strict space-indented test listing into immutable leaf paths without silently repairing malformed hierarchy. | outline |
| [Render a Unified Diff for Byte Lines with Unknown Encoding](render-a-unified-diff-for-byte-lines-with-unknown-encoding.md) | testing-technique | Produce a line-based diff for raw byte records without guessing either input's text encoding. | difflib |
| [Scan Macro Declarations into a Canonical Event Index](scan-bounded-macro-declarations-into-a-canonical-event-index.md) | algorithm | Scan a small tuple of named text units for two exact macro-shaped declarations and return one immutable event index independent of unit order. | macros |

[Back to topics](README.md#snippets)
<!-- catalog:category:end -->
