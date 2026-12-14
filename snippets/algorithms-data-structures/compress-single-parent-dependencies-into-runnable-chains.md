---
title: "Compress Single-Parent Dependencies into Runnable Chains"
snippet_type: algorithm
use_cases:
  - resource-management
  - performance-optimization
tags: [scheduling, dependency-graph, graphlib]
tested_python:
  - "3.14"
dependencies: []
related:
  - plan-unblocked-dependency-waves-with-graphlib-topologicalsorter.md
  - traverse-a-parent-graph-with-breadth-first-search.md
---

# Compress Single-Parent Dependencies into Runnable Chains

## Idea and Problem

Combine consecutive tasks into one scheduling unit when each intermediate result feeds exactly one dependent task.

Count the direct children of each task. In topological order, a task
can extend its parent's chain if it is the only child. Otherwise start
a new chain and record the parent task whose output it needs. A branch
point belongs to the end of one chain, not the beginning of each branch.

## When to Use

Use this to reduce scheduling calls in a forest of transformations.
Supply a dictionary from task names to one parent name or `None` for
a root. Each output pair contains a prerequisite name or `None` and
the names to execute in order. Parent chains precede their dependents.
Independent chains have no required relative order.

## Implementation

```python
import graphlib
from collections import Counter


def plan_chains(parents: dict[str, str | None]) -> list[tuple[str | None, tuple[str, ...]]]:
    graph = graphlib.TopologicalSorter()
    fanout: Counter[str] = Counter()
    for task, parent in parents.items():
        if type(task) is not str or (parent is not None and type(parent) is not str):
            raise TypeError("expected text task names")
        if parent is None:
            graph.add(task)
        else:
            if parent not in parents:
                raise ValueError("unlisted parent")
            graph.add(task, parent)
            fanout[parent] += 1

    chains: list[list[str]] = []
    owner: dict[str, list[str]] = {}
    for task in graph.static_order():
        parent = parents[task]
        if parent is not None and fanout[parent] == 1:
            chain = owner[parent]
        else:
            chain = []
            chains.append(chain)
        chain.append(task)
        owner[task] = chain
    return [(parents[path[0]], tuple(path)) for path in chains]
```

## Example

```python
parents = {"save": "parse", "load": None, "parse": "load", "check": "parse", "report": "check"}
chains = plan_chains(parents)
assert chains[0] == (None, ("load", "parse"))
assert set(chains[1:]) == {("parse", ("save",)), ("parse", ("check", "report"))}

try:
    plan_chains({"start": None, "left": "right", "right": "left"})
except graphlib.CycleError:
    cycle_rejected = True
else:
    cycle_rejected = False
assert cycle_rejected
```

## Trade-offs and Limitations

The graph, ownership table and chains take linear space and expected
linear work for ordinary identifiers. The sorter raises `CycleError` on
a cycle even in a disconnected component. The function only plans work.
Keep separate tasks when individual steps need independent retries or
when a task has multiple prerequisites.

## Related Snippets

<!-- catalog:related:start -->
- [Plan Unblocked Dependency Waves with graphlib TopologicalSorter](plan-unblocked-dependency-waves-with-graphlib-topologicalsorter.md)
- [Traverse a Parent Graph with Breadth-First Search](traverse-a-parent-graph-with-breadth-first-search.md)

[Catalog](../../README.md) / [Algorithms and Data Structures](README.md) / [Scheduling](README.md#scheduling)
<!-- catalog:related:end -->
