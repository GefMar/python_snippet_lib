---
title: "Label Quarters by the Fiscal Year End"
snippet_type: recipe
use_cases:
  - data-transformation
  - validation
tags: [dates-and-times, fiscal-year]
tested_python:
  - "3.14"
dependencies: []
related:
  - split-a-half-open-date-range-into-clipped-iso-weeks.md
  - shift-an-exact-date-by-whole-calendar-months-with-explicit-day-overflow.md
---

# Label Quarters by the Fiscal Year End

## Idea and Problem

Group civil dates into three-month reporting quarters using the calendar year in which the fiscal year ends.

For a July start, June and July of the same calendar year belong to different fiscal years. Subtract the starting month and use floor division to find the start year and a nonnegative month offset in a single step.

## When to Use

Use this for reports where the fiscal year always begins on the first day of a fixed month. Convert timestamps to dates in the reporting time zone before grouping.

## Implementation

```python
from datetime import date


def fiscal_quarter(day: date, start_month: int) -> tuple[int, int]:
    if type(day) is not date:
        raise TypeError("expected a civil date")
    if type(start_month) is not int or not 1 <= start_month <= 12:
        raise ValueError("expected a month number from 1 to 12")
    year_shift, offset = divmod(day.month - start_month, 12)
    start_year = day.year + year_shift
    end_year = start_year if start_month == 1 else start_year + 1
    return end_year, offset // 3 + 1
```

## Example

```python
assert fiscal_quarter(date(2024, 6, 30), 7) == (2024, 4)
assert fiscal_quarter(date(2024, 7, 1), 7) == (2025, 1)
assert fiscal_quarter(date(2024, 2, 29), 7) == (2024, 3)
assert fiscal_quarter(date(2024, 12, 31), 1) == (2024, 4)
```

## Trade-offs and Limitations

The result is a pair of integer labels, not a date range. Near the upper limit of `date`, the year label can be 10000. Calendars built from reporting weeks, short transition years and organizations that name years by their start date need different rules.

## Related Snippets

<!-- catalog:related:start -->
- [Split a Half-Open Date Range into Clipped ISO Weeks](split-a-half-open-date-range-into-clipped-iso-weeks.md)
- [Shift an Exact Date by Whole Calendar Months with Explicit Day Overflow](shift-an-exact-date-by-whole-calendar-months-with-explicit-day-overflow.md)

[Catalog](../../README.md) / [Data Processing](README.md) / [Dates and times](README.md#dates-and-times)
<!-- catalog:related:end -->
