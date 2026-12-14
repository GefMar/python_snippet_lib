# Python Language

[All categories](../../README.md)

Work with iterators, descriptors, type hints, exceptions and object lifetimes.

## Snippets

<!-- catalog:category:start -->
[Caching and weak references](README.md#caching-and-weak-references) (8) · [Data model](README.md#data-model) (14) · [Dataclasses and copying](README.md#dataclasses-and-copying) (6) · [Exceptions and warnings](README.md#exceptions-and-warnings) (7) · [Function dispatch](README.md#function-dispatch) (10) · [Imports and packages](README.md#imports-and-packages) (4) · [Iterators](README.md#iterators) (6) · [Paths and buffers](README.md#paths-and-buffers) (4) · [Typing and introspection](README.md#typing-and-introspection) (6)

### Caching and weak references

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Attach Best-Effort Cleanup with weakref.finalize Without Retaining the Owner](attach-best-effort-cleanup-with-weakref-finalize-without-retaining-the-owner.md) | pattern | Attach one at-most-once best-effort cleanup callback without letting the finalizer's callback or arguments retain its weakly referenced owner. | finalizers, weakref |
| [Bypass an LRU Cache with a Per-Call Predicate](bypass-an-lru-cache-with-a-per-call-predicate.md) | pattern | Wrap a bounded LRU cache with a predicate that can send one call directly to the underlying function without reading or updating cached state. | lru-cache, functools |
| [Cache One Zero-Argument Method Result per Weakly Referenced Instance](cache-one-zero-argument-method-result-per-weakly-referenced-instance.md) | pattern | Cache one successful zero-argument method result per object without letting the cache's key keep that object alive. | memoization, weakref |
| [Invalidate a Cached Property When Replacing Its Source Data](invalidate-a-cached-property-when-replacing-its-source-data.md) | recipe | Clear a cached property when its source data changes so the next read recomputes it. | cached-property, functools |
| [Keep Bound-Method Registrations without Retaining Their Owners](keep-bound-method-registrations-without-retaining-their-owners.md) | pattern | Keep a bounded, ordered registry of bound methods without making their owners live as long as the registry. | weak-method, weakref |
| [Normalize Call Shapes Before an LRU Cache Lookup](normalize-call-shapes-before-an-lru-cache-lookup.md) | idiom | Give equivalent calls one cache entry even when callers reorder keywords or omit default values. | lru-cache, functools |
| [Reuse Live Objects by Exact String Key with WeakValueDictionary](reuse-live-objects-by-exact-string-key-with-weakvaluedictionary.md) | pattern | Reuse one live object for each exact bounded string key without making the registry keep that object alive. | interning, weakref |
| [Store Bounded Values by Weak Object Identity Without Equality or Hashing](store-bounded-values-by-weak-object-identity-without-equality-or-hashing.md) | pattern | Associate a bounded number of strong values with live weak-referenceable objects by exact identity, even when the objects are unhashable or define surprising equality. | identity, weakref |

[Back to topics](README.md#snippets)

### Data model

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Accept Legacy String Values While Emitting Canonical Enum Values](accept-legacy-string-values-while-emitting-canonical-enum-values.md) | idiom | Accept a small set of legacy input spellings while writing only current values back to configuration. | enum |
| [Build a Read-Only Mapping with Canonical Text Keys](build-a-read-only-mapping-with-canonical-text-keys.md) | recipe | Build a read-only mapping once so construction, lookup, membership, get, and iteration all share one Unicode caseless key invariant. | mappings |
| [Build an Immutable Slice-Aware Sequence](build-an-immutable-slice-aware-sequence.md) | recipe | Back a custom sequence with a tuple and return the same documented sequence type for slices instead of exposing the storage tuple. | slicing |
| [Collect Decorated Methods in Class Definition Order](collect-decorated-methods-in-class-definition-order.md) | pattern | Build an immutable per-class registry from explicitly decorated instance methods without inspecting caller frames or maintaining global mutable state. | decorators |
| [Compute C3 Linearizations for an Indexed Class Hierarchy](compute-c3-linearizations-for-a-bounded-indexed-class-hierarchy.md) | algorithm | Compute the Python-style C3 linearization of one class in a closed indexed hierarchy without creating runtime classes. | method-resolution-order |
| [Enforce Unique Contiguous Ordered Codes with IntEnum](enforce-unique-contiguous-ordered-codes-with-intenum.md) | idiom | Reject accidental aliases and gaps when integer codes represent ordered stages in a closed workflow. | enum |
| [Initialize a Closed Cooperative super() Diamond by Consuming Keyword Arguments](initialize-a-closed-cooperative-super-diamond-by-consuming-keyword-arguments.md) | pattern | Initialize one closed multiple-inheritance diamond by letting each class consume only the keyword argument it owns. | inheritance |
| [Model a Quantity with One Canonical Unit](model-a-quantity-with-one-canonical-unit.md) | pattern | Represent a small quantity with one immutable canonical value while exposing named factories and read-only properties for alternate units. | units |
| [Preserve Span Invariants with a Custom Replace Protocol](preserve-span-invariants-with-a-custom-replace-protocol.md) | pattern | Opt a custom immutable value into copy.replace without letting partial updates bypass its cross-field invariants. | copy-replace |
| [Read a Fixed-Width Byte Record with the Index Protocol](read-a-fixed-width-byte-record-with-the-index-protocol.md) | recipe | Read one fixed-width record by an integer index without coercing a float to an integer. | index-protocol |
| [Recompute Abstract Methods After Installing Implementations with a Class Decorator](recompute-abstract-methods-after-installing-implementations-with-a-class-decorator.md) | recipe | Make an abstract subclass instantiable when a class decorator supplies the missing implementation after class creation. | abstract-methods |
| [Render Cyclic Objects Without Recursive Repr Failures](render-cyclic-objects-without-recursive-repr-failures.md) | idiom | Show a cycle marker when a custom object representation follows a link back to an object it is already rendering. | repr |
| [Return NotImplemented for Unsupported Rich Comparisons](return-notimplemented-for-unsupported-rich-comparisons.md) | idiom | Implement equality and ordering for one immutable value type without claiming that unrelated operands or subclasses are comparable. | rich-comparisons |
| [Validate Reused Fields with a Data Descriptor](validate-reused-fields-with-a-data-descriptor.md) | pattern | Centralize a repeated attribute rule in a data descriptor that validates every assignment and stores each field independently. | descriptors |

[Back to topics](README.md#snippets)

### Dataclasses and copying

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Apply Partial Dataclass Updates with an Omitted-Value Sentinel](apply-partial-dataclass-updates-with-an-omitted-value-sentinel.md) | recipe | Use a unique sentinel to distinguish an omitted dataclass patch field from an explicit None, false, or zero value. | sentinel |
| [Deep Copy Related Roots with One Shared Object Graph](deep-copy-related-roots-with-one-shared-object-graph.md) | idiom | Copy related roots together so references shared between them stay shared in the copied graph. | deepcopy |
| [Keep a Dataclass Positional Match Interface Stable with Keyword-Only Fields](keep-a-dataclass-positional-match-interface-stable-with-keyword-only-fields.md) | idiom | Extend a dataclass with optional settings while preserving its existing positional constructor and class-pattern fields. | pattern-matching |
| [Make a Defensive Copy at a Mutable Input Boundary](make-a-defensive-copy-at-a-mutable-input-boundary.md) | idiom | Copy a caller-owned mapping before retaining it so later top-level mutations cannot silently change the stored state. | defensive-copy |
| [Pass Constructor-Only Context with dataclasses.InitVar](pass-constructor-only-context-with-initvar.md) | idiom | Use an InitVar when dataclass construction needs a temporary input that should not become part of the stored field model. | initvar |
| [Patch Nested Dataclasses with Field-Level Write Rules](patch-nested-dataclasses-with-field-level-write-rules.md) | pattern | Fill missing values in nested frozen dataclasses while rejecting unauthorized replacements with the full field path. | nested-updates |

[Back to topics](README.md#snippets)

### Exceptions and warnings

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Add Bounded Stage Context Without Replacing an Exception](add-bounded-stage-context-without-replacing-an-exception.md) | idiom | Add one bounded diagnostic note at a synchronous stage boundary, then re-raise the same exception without replacing its type or traceback chain. | exception-notes |
| [Attribute a Warning to the Caller Outside a Package](attribute-a-warning-to-the-caller-outside-a-package.md) | recipe | Point a warning at the code calling a package even when internal wrapper depth varies between entry points. | warnings |
| [Keep a Compatibility Wrapper with warnings.deprecated](keep-a-compatibility-wrapper-with-warnings-deprecated.md) | pattern | Retain one old callable name temporarily while directing both runtime and static callers to its replacement. | deprecation |
| [Keep Exception Handlers Narrow with try/else](keep-exception-handlers-narrow-with-try-else.md) | idiom | Put success-only work in a try statement's else clause so the preceding handler covers only the operation expected to fail. | try-else |
| [Report Multiple Invalid Options in One ExceptionGroup](report-multiple-invalid-options-in-one-exceptiongroup.md) | recipe | Return all independent option failures in one exception so a caller can fix several values at once. | exception-groups |
| [Split an ExceptionGroup by Exception Type After Checking Its Structure](split-a-bounded-exceptiongroup-by-closed-exception-types.md) | pattern | Preflight a built-in exception-group tree against explicit structural limits, then delegate partitioning to the standard-library split operation with a closed tuple of exception classes. | exception-groups |
| [Suppress Only Expected Leaves of a Nested Exception Group](suppress-only-expected-leaves-of-a-nested-exception-group.md) | idiom | Ignore missing files during batch cleanup while still propagating nested failures such as denied access. | exception-groups |

[Back to topics](README.md#snippets)

### Function dispatch

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Await a Hook Result Only When It Is Awaitable](await-a-hook-result-only-when-it-is-awaitable.md) | idiom | Call a label provider once whether it returns text immediately or produces an awaitable for the text. | awaitables, asyncio |
| [Bind Call Arguments and Materialize Defaults from a Signature](bind-call-arguments-and-materialize-defaults-from-a-signature.md) | recipe | Turn supplied call arguments into named parameter values that include any omitted defaults. | signature, inspect |
| [Bind Non-Leading Positional Arguments with functools.Placeholder](bind-non-leading-positional-arguments-with-functools-placeholder.md) | idiom | Bind a non-leading positional argument directly while leaving earlier positions to be supplied when the resulting callable is invoked. | partial, functools |
| [Bind Positional Method Options with partialmethod](bind-positional-method-options-with-partialmethod.md) | idiom | Expose named operations that fix one method argument while still binding each call to the correct instance. | partialmethod, functools |
| [Check an Abstract Call Shape Against a Signature Without Invocation](check-a-bounded-abstract-call-shape-against-a-signature-without-invocation.md) | recipe | Check whether a positional-argument count and a tuple of keyword names can bind to one explicit, bounded inspect.Signature without inspecting or invoking a callable. | signature, inspect |
| [Dispatch Instance Methods on the First Payload Argument](dispatch-instance-methods-on-the-first-payload-argument.md) | idiom | Choose a handler by the type of the first payload argument while keeping formatting settings on the receiver. | singledispatchmethod, functools |
| [Dispatch Named Strategies with an Explicit Function Mapping](dispatch-named-strategies-with-an-explicit-function-mapping.md) | pattern | Select stateless behavior by name with an explicit read-only mapping instead of a class hierarchy or hidden global registry. | strategy-pattern |
| [Dispatch on an Exact Tuple of Argument Types](dispatch-on-an-exact-tuple-of-argument-types.md) | pattern | Select one handler from the exact ordered runtime types of several positional arguments, using a bounded registry assembled at an explicit composition point. | multiple-dispatch, itertools |
| [Dispatch on First-Argument Type with functools.singledispatch](dispatch-on-first-argument-type-with-functools-singledispatch.md) | idiom | Extend one operation by the runtime type of its first argument while delegating inheritance-aware resolution to the standard library. | singledispatch, functools |
| [Load a Command Registry on First Explicit Dispatch](load-a-command-registry-on-first-explicit-dispatch.md) | pattern | Defer command discovery until someone actually requests a command, without triggering a load during attribute inspection. | lazy-loading |

[Back to topics](README.md#snippets)

### Imports and packages

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Distinguish a Missing Optional Module from a Broken Import](distinguish-a-missing-optional-module-from-a-broken-import.md) | recipe | Select a fallback only for a missing optional module, not for a missing dependency inside it. | optional-imports |
| [Load a Named Factory from Each Trusted Module](load-bounded-trusted-extension-factories-by-one-entry-point.md) | recipe | Load one consistently named factory from each explicitly trusted module after validating the complete bounded request. | importlib |
| [Load Text Templates from Package Resources](load-text-templates-from-package-resources.md) | recipe | Load a text template from ordered package-resource roots without assuming that packaged data has a persistent filesystem path. | package-resources |
| [Materialize a Package Resource Directory for a Path-Only Reader](materialize-a-package-resource-directory-for-a-path-only-reader.md) | recipe | Give a path-only reader a real directory for packaged assets while preserving the relative layout of its files. | package-resources |

[Back to topics](README.md#snippets)

### Iterators

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Batch Any Iterable Lazily with itertools.batched](batch-any-iterable-lazily-with-itertools-batched.md) | idiom | Batch a one-pass iterable into tuples of up to the requested size without loading the input into memory. | batching, itertools |
| [Handle Search Exhaustion with for/else](handle-search-exhaustion-with-for-else.md) | idiom | Use a loop else clause to handle search failure only after an iterable ends without a matching break. | for-else |
| [Preview a Bounded Prefix and Replay a One-Shot Iterable](preview-a-bounded-prefix-and-replay-a-one-shot-iterable.md) | recipe | Inspect the first few items of a stream without making the next consumer skip them. | lookahead, itertools |
| [Read Fixed-Size Blocks with iter() and a Sentinel](read-fixed-size-blocks-with-iter-sentinel.md) | idiom | Use the callable-and-sentinel form of iter to read a binary stream lazily until the end-of-file marker appears. | sentinel, functools |
| [Split a One-Shot Iterable Before a Matching Item](split-a-one-shot-iterable-before-a-matching-item.md) | recipe | Separate a bounded preamble from a one-shot input without dropping the item that begins the remainder. | splitting, itertools |
| [Walk a Tree Recursively with yield from](walk-a-tree-recursively-with-yield-from.md) | idiom | Delegate each recursive subtree to another generator to produce a lazy preorder traversal with little coordination code. | yield-from |

[Back to topics](README.md#snippets)

### Paths and buffers

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Compute a Relative Path Between Absolute POSIX Paths Without I/O](compute-a-relative-path-between-absolute-posix-paths-without-io.md) | recipe | Compute a relative reference between absolute POSIX paths even when the target is outside the starting directory. | posix-paths |
| [Keep Stream Ownership When Accepting a Path or an Open Text Stream](keep-stream-ownership-when-accepting-a-path-or-an-open-text-stream.md) | recipe | Use one reading scope for a path or an existing text stream while leaving closure with the appropriate owner. | context-managers |
| [Overwrite a BytesIO Range Without Moving Its Cursor](overwrite-a-bytesio-range-without-moving-its-cursor.md) | recipe | Replace a fixed number of bytes inside a live BytesIO stream without reading, seeking, or copying the full stream. | bytesio |
| [Update Native Unsigned Integers In Place Through a Cast memoryview](update-native-unsigned-integers-in-place-through-a-cast-memoryview.md) | recipe | Update selected native unsigned-integer lanes in one mutable byte buffer without copying the complete payload. | memoryview, struct |

[Back to topics](README.md#snippets)

### Typing and introspection

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Inspect Declared Overload Signatures Without Calling the Implementation](inspect-declared-overload-signatures-without-calling-the-implementation.md) | recipe | Show the distinct call forms declared by overloads instead of only the broader implementation signature. | overload, inspect |
| [Inspect Trusted Runtime Annotations while Preserving Unresolved Names](inspect-trusted-runtime-annotations-while-preserving-unresolved-names.md) | recipe | Inspect one trusted Python function's runtime annotations while preserving simple unresolved dotted names and never returning arbitrary annotation objects. | annotations |
| [Normalize Raw Docstring Indentation with inspect.cleandoc](normalize-raw-docstring-indentation-with-inspect-cleandoc.md) | idiom | Turn a raw docstring into readable help text without letting an inline first line prevent dedentation of the rest. | docstrings, inspect |
| [Preserve Top-Level Annotated Metadata When Resolving Schema Hints](preserve-top-level-annotated-metadata-when-resolving-schema-hints.md) | recipe | Keep each field's resolved type and metadata when reading a trusted schema. | annotated |
| [Read Direct Generic Base Arguments at Runtime](read-direct-generic-base-arguments-at-runtime.md) | recipe | Recover the type arguments written on a class's direct generic base. | generics |
| [Type a Narrow Structural Interface with Protocol](type-a-narrow-structural-interface-with-protocol.md) | pattern | Describe one consumer-owned capability structurally so compatible adapters do not need to inherit from a shared base class. | protocol |

[Back to topics](README.md#snippets)
<!-- catalog:category:end -->
