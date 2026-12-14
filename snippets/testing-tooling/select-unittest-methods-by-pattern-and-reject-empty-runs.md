---
title: "Select unittest Methods by Pattern and Reject Empty Runs"
snippet_type: testing-technique
use_cases:
  - testing
tags: [fixtures, unittest]
tested_python:
  - "3.14"
dependencies: []
related:
  - report-independent-table-cases-with-unittest-subtest.md
  - clean-up-unittest-fixtures-when-setup-fails-with-entercontext.md
---

# Select unittest Methods by Pattern and Reject Empty Runs

## Idea and Problem

Reject a mistyped test selector before it produces a successful run with zero tests.

Give a fresh unittest loader a case-sensitive glob for the full method
name. Check the discovered names before constructing the suite so a
fallback `runTest` method cannot hide an empty selection.

## When to Use

Filter ordinary test methods on one trusted `TestCase` class by their full
names. The full name includes the module and qualified class name. To match a
method prefix across modules, include a leading wildcard and an explicit
trailing wildcard.

## Implementation

```python
from unittest import TestCase, TestLoader, TestResult, TestSuite


def select_tests(case: type[TestCase], pattern: str) -> TestSuite:
    loader = TestLoader()
    loader.testNamePatterns = [pattern]
    names = loader.getTestCaseNames(case)
    if not names:
        raise ValueError(f"no test methods matched {pattern!r}")
    return TestSuite(case(name) for name in names)
```

## Example

```python
visited: list[str] = []


class Records(TestCase):
    def test_read_empty(self) -> None:
        visited.append("empty")

    def test_read_full(self) -> None:
        visited.append("full")

    def test_write(self) -> None:
        visited.append("write")


result = TestResult()
select_tests(Records, "*.Records.test_read_*").run(result)
try:
    select_tests(Records, "*.Records.test_Read_*")
except ValueError as error:
    rejected = str(error)
else:
    raise AssertionError("case mismatch accepted")

assert (
    result.wasSuccessful()
    and result.testsRun == 2
    and visited == ["empty", "full"]
    and "no test methods matched" in rejected
)
```

## Trade-offs and Limitations

This selects discoverable test methods, including inherited ones, not
subtests or module-level discovery hooks. A nonempty suite may still be
skipped or fail during setup, so inspect the result as well. Construct a
new suite for each run because executed tests may be released.

## Related Snippets

<!-- catalog:related:start -->
- [Report Independent Table Cases with unittest subTest](report-independent-table-cases-with-unittest-subtest.md)
- [Clean Up unittest Fixtures When setUp Fails with enterContext](clean-up-unittest-fixtures-when-setup-fails-with-entercontext.md)

[Catalog](../../README.md) / [Testing and Tooling](README.md) / [Fixtures](README.md#fixtures)
<!-- catalog:related:end -->
