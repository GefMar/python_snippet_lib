---
title: "Keep Exception Handlers Narrow with try/else"
snippet_type: idiom
use_cases:
  - parsing
  - validation
tested_python:
  - "3.14"
dependencies: []
related: []
---

# Keep Exception Handlers Narrow with try/else

## Idea and Problem

Put success-only work in a try statement's else clause so the preceding handler covers only the operation expected to fail.

A broad `try` block can accidentally classify a later validation or processing
error as a parsing failure. The `else` clause runs only when the `try` suite
finishes normally, and an exception raised inside `else` is not handled by the
preceding `except` clauses.

## When to Use

Use `try/else` when one small operation has a known failure that should be
translated or recovered from, while subsequent work has a different error
contract. Keep both the `try` suite and the caught exception type narrow. Plain
straight-line code after `except` may be clearer when the success path is very
short or the team is unfamiliar with this form.

When a synchronous operation has an acceptable fallback, keep the same
boundary: catch only selected failures from the call itself. Notify a
required error handler before returning the fallback. If the handler
fails, its caller needs to know.

## Implementation

```python
from collections.abc import Callable


class InvalidProbability(ValueError):
    pass


def parse_probability(text: str) -> float:
    try:
        probability = float(text)
    except ValueError as error:
        raise InvalidProbability("probability must be numeric") from error
    else:
        if not 0.0 <= probability <= 1.0:
            raise InvalidProbability("probability must be between zero and one")
        return probability


def with_fallback[T, E: Exception](
    operation: Callable[[], T],
    *,
    expected: tuple[type[E], ...],
    fallback: T,
    on_error: Callable[[E], None],
) -> T:
    if not isinstance(expected, tuple) or not expected:
        raise ValueError("specify at least one exception type")
    for kind in expected:
        if not isinstance(kind, type) or not issubclass(kind, Exception) or kind is Exception:
            raise TypeError("select specific Exception subclasses")
    try:
        return operation()
    except expected as error:
        on_error(error)
        return fallback
```

## Example

```python
valid_probability = parse_probability("0.25")

try:
    parse_probability("likely")
except InvalidProbability as error:
    parse_error_has_cause = type(error.__cause__) is ValueError
else:
    parse_error_has_cause = False

try:
    parse_probability("nan")
except InvalidProbability as error:
    validation_error_has_no_cause = error.__cause__ is None
else:
    validation_error_has_no_cause = False

assert (
    valid_probability,
    parse_error_has_cause,
    validation_error_has_no_cause,
) == (
    0.25,
    True,
    True,
)

reported: list[InvalidProbability] = []
for raw, wanted in (("0", 0.0), ("bad", 0.5)):
    value = with_fallback(
        lambda raw=raw: parse_probability(raw),
        expected=(InvalidProbability,),
        fallback=0.5,
        on_error=reported.append,
    )
    assert value == wanted
assert len(reported) == 1 and type(reported[0].__cause__) is ValueError

try:
    with_fallback(
        lambda: float("bad"),
        expected=(InvalidProbability,),
        fallback=0.5,
        on_error=reported.append,
    )
except ValueError as unexpected:
    assert type(unexpected) is ValueError and len(reported) == 1
else:
    raise AssertionError("an unrelated failure must propagate")


def reject_report(error: InvalidProbability) -> None:
    raise InvalidProbability("report refused") from error


try:
    with_fallback(
        lambda: parse_probability("2"),
        expected=(InvalidProbability,),
        fallback=0.5,
        on_error=reject_report,
    )
except InvalidProbability as failure:
    assert str(failure) == "report refused"
    original = failure.__cause__
else:
    raise AssertionError("a failed handler must not produce the fallback")

assert isinstance(original, InvalidProbability)
```

## Trade-offs and Limitations

The construct can be unfamiliar, and it does not replace careful exception
design. Catching `Exception` or wrapping a large parsing operation still hides
unrelated defects. An `else` clause also does not run after `return`, `break`,
or `continue` leaves the `try` suite. If the success-only work does not benefit
from a visually explicit branch, placing it after the complete `try/except`
statement provides the same narrow-handler boundary.

`with_fallback` accepts specific exception classes and also matches
their subclasses. Unlisted failures propagate without notifying the
handler. An exception raised by the handler escapes even if it matches
the same tuple. The fallback is a precomputed value, not a factory;
it cannot distinguish recovery from a genuine result of equal value.
The helper does not await coroutines or catch errors deferred until
iteration.

## Related Snippets

<!-- catalog:related:start -->
No related snippets.
<!-- catalog:related:end -->
