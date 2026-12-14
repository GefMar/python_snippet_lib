---
title: "Check Async Fixture Order and Context with IsolatedAsyncioTestCase"
snippet_type: testing-technique
use_cases:
  - lifecycle-management
  - testing
tags: [concurrency-tests, asyncio, unittest]
tested_python:
  - "3.14"
dependencies: []
related:
  - clean-up-unittest-fixtures-when-setup-fails-with-entercontext.md
  - find-newly-pending-tasks-at-an-asyncio-test-boundary.md
---

# Check Async Fixture Order and Context with IsolatedAsyncioTestCase

## Idea and Problem

Check which async cleanup steps still run after setup fails and which context each step observes.

Register cleanup as soon as the fixture acquires a resource. The test
and asynchronous teardown require successful setup, but registered
cleanup runs even if a later setup step raises. Track the active context
in a per-test history so a leaked caller binding is visible.

## When to Use

Verify how the standard `unittest` runner orders async setup, the test body
and cleanup, including what each phase sees in context variables. Run the
example from synchronous code, outside a running event loop. The fixture owns
a text buffer and records lifecycle events alongside its closure.

## Implementation

```python
from contextvars import ContextVar
from io import StringIO
from unittest import IsolatedAsyncioTestCase, TestResult

phase = ContextVar("phase", default="outside")


class FixtureCase(IsolatedAsyncioTestCase):
    fail_setup = False

    async def asyncSetUp(self) -> None:
        self.events = [("setup", phase.get())]
        phase.set("fixture")
        self.buffer = StringIO()
        self.addAsyncCleanup(self.release)
        if self.fail_setup:
            raise RuntimeError("setup interrupted")

    async def test_work(self) -> None:
        self.buffer.write("record")
        self.events.append(("test", phase.get()))
        phase.set("used")

    async def asyncTearDown(self) -> None:
        self.assertEqual(self.buffer.getvalue(), "record")
        self.events.append(("teardown", phase.get()))

    async def release(self) -> None:
        self.buffer.close()
        self.events.append(("release", phase.get()))
```

## Example

```python
success = FixtureCase("test_work")
normal = success.run(TestResult())
assert normal.wasSuccessful() and success.buffer.closed
assert success.events == [
    ("setup", "outside"),
    ("test", "fixture"),
    ("teardown", "used"),
    ("release", "used"),
]

broken = FixtureCase("test_work")
broken.fail_setup = True
failed = broken.run(TestResult())
assert (
    len(failed.errors) == 1
    and broken.buffer.closed
    and "setup interrupted" in failed.errors[0][1]
    and broken.events == [("setup", "outside"), ("release", "fixture")]
    and phase.get() == "outside"
)
```

## Trade-offs and Limitations

This checks context bindings, not isolation of mutable objects stored in
a context variable. The runner owns its event loop. Use an asynchronous
context manager for a resource with a normal scoped lifetime, and register
separate cleanups only when their lifetime must span test phases.

## Related Snippets

<!-- catalog:related:start -->
- [Clean Up unittest Fixtures When setUp Fails with enterContext](clean-up-unittest-fixtures-when-setup-fails-with-entercontext.md)
- [Find Newly Pending Tasks at an asyncio Test Boundary](find-newly-pending-tasks-at-an-asyncio-test-boundary.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Concurrency tests](README.md#concurrency-tests)
<!-- catalog:related:end -->
