---
title: "Tokenize Simple Expressions Without Skipping Invalid Characters"
snippet_type: recipe
use_cases:
  - parsing
  - validation
tags: [expressions-and-templates, tokenizer]
tested_python:
  - "3.14"
dependencies: []
related:
  - tokenize-a-bounded-posix-style-argument-string-without-expansion.md
  - ../algorithms-data-structures/find-a-canonical-cyk-parse-witness-for-bounded-tokens-under-a-strict-cnf-grammar.md
---

# Tokenize Simple Expressions Without Skipping Invalid Characters

## Idea and Problem

Identify the first unrecognized character in an expression instead of silently resuming at the next valid token.

Match a named alternative at the current position. Only a successful
match advances the cursor, and every alternative consumes at least one
character. Put compound operators before their shorter prefixes because
alternatives are tried in order.

## When to Use

Tokenize short comparisons made up of ASCII identifiers, unsigned decimal
integers, parentheses and comparison operators. Only spaces and tabs are
ignored. Each output token carries its starting character offset for a later
parser.

## Implementation

```python
import re

TOKEN = re.compile(
    r"(?P<space>[ \t]+)"
    r"|(?P<name>[A-Za-z_][A-Za-z_0-9]*)"
    r"|(?P<number>[0-9]+)"
    r"|(?P<operator>==|!=|<=|>=|[<>])"
    r"|(?P<paren>[()])"
)


def tokenize(text: str) -> list[tuple[str, str, int]]:
    result = []
    pos = 0
    while pos < len(text):
        match = TOKEN.match(text, pos)
        if match is None:
            raise ValueError(f"unknown character at offset {pos}")
        kind = match.lastgroup
        if kind is not None and kind != "space":
            result.append((kind, match[0], pos))
        pos = match.end()
    return result
```

## Example

```python
for invalid, offset in [("?a", 0), ("a = 1", 2), ("a<1!", 3)]:
    try:
        tokenize(invalid)
    except ValueError as error:
        assert str(error) == f"unknown character at offset {offset}"
    else:
        raise AssertionError("invalid input accepted")

assert tokenize("(n2 <= 10)") == [
    ("paren", "(", 0),
    ("name", "n2", 1),
    ("operator", "<=", 4),
    ("number", "10", 7),
    ("paren", ")", 9),
]
```

## Trade-offs and Limitations

This does not validate token order or balance parentheses. Empty input
produces no tokens, and adjacent digits and letters can form separate
tokens. For richer grammars use a dedicated lexer. Never add an alternative
that can match the empty string without changing the cursor logic.

## Related Snippets

<!-- catalog:related:start -->
- [Tokenize a POSIX-Style Argument String Without Expansion](tokenize-a-bounded-posix-style-argument-string-without-expansion.md)
- [Find a Canonical CYK Parse Witness for Tokens under a Strict CNF Grammar](../algorithms-data-structures/find-a-canonical-cyk-parse-witness-for-bounded-tokens-under-a-strict-cnf-grammar.md)

[Catalog](../../README.md) / [Configuration and Serialization](README.md) / [Expressions and templates](README.md#expressions-and-templates)
<!-- catalog:related:end -->
