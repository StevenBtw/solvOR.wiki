# bfs & dfs

**Breadth-first and depth-first search for unweighted graphs.**

## Summary

- **Category:** [Pathfinding](Pathfinding)
- **Problem Type:** Unweighted shortest path / reachability
- **Complexity:** O(V + E)
- **Guarantees:** BFS = optimal for unweighted, DFS = any path

## Signatures

```python
def bfs(
    start: S,
    goal: S | Callable[[S], bool] | None,
    neighbors: Callable[[S], Iterable[S]],
    *,
    max_iter: int = 1_000_000,
) -> Result

def dfs(
    start: S,
    goal: S | Callable[[S], bool] | None,
    neighbors: Callable[[S], Iterable[S]],
    *,
    max_iter: int = 1_000_000,
) -> Result
```

## Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `start` | `S` | Starting node |
| `goal` | `S`, `Callable`, or `None` | Target node, predicate, or None to explore all |
| `neighbors` | `Callable` | Returns iterable of neighbor nodes |
| `max_iter` | `int` | Maximum iterations |

## BFS vs DFS

| Variant | Returns | Best For |
| ------- | ------- | -------- |
| `bfs` | `OPTIMAL` | Shortest path (by edge count) |
| `dfs` | `FEASIBLE` | Any path, connectivity check |

When `goal=None`, both return all reachable nodes in `solution`.

## Quick Example

```python
from solvor import bfs, dfs

graph = {
    'A': ['B', 'C'],
    'B': ['D'],
    'C': ['D'],
    'D': []
}

# BFS: shortest path (by edge count)
result = bfs('A', 'D', lambda n: graph[n])
print(result.solution)  # ['A', 'B', 'D'] or ['A', 'C', 'D']

# DFS: finds a path (not necessarily shortest)
result = dfs('A', 'D', lambda n: graph[n])
print(result.solution)  # Some path from A to D

# Explore all reachable nodes
result = bfs('A', None, lambda n: graph[n])
print(result.solution)  # {'A', 'B', 'C', 'D'}
```

## Callable Goals

Find any node matching a condition:

```python
# Find first node with value > 10
result = bfs(0, lambda n: n > 10, get_neighbors)
```

## When to Use

- **BFS**: Shortest unweighted path, flood fill, level-order traversal
- **DFS**: Connectivity, cycle detection, topological sort (just need any path)

For weighted graphs, use `dijkstra`. For heuristic search, use `astar`.

## See Also

- [Pathfinding](Pathfinding) - Parent category
- [dijkstra](dijkstra) - For weighted graphs
- [astar](astar-&-astar_grid) - For goal-directed with heuristic
