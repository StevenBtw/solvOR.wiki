# dijkstra

**Dijkstra's algorithm, weighted shortest paths.**

## Summary

- **Category:** [Pathfinding](Pathfinding)
- **Problem Type:** Weighted shortest path (non-negative)
- **Complexity:** O((V + E) log V)
- **Guarantees:** Optimal for non-negative weights
- **Status:** Returns `OPTIMAL`, `INFEASIBLE`, or `MAX_ITER`

Dijkstra's negativity was legendary, just not in his algorithm.

## Signature

```python
def dijkstra(
    start: S,
    goal: S | Callable[[S], bool],
    neighbors: Callable[[S], Iterable[tuple[S, float]]],
    *,
    max_iter: int = 1_000_000,
    max_cost: float | None = None,
) -> Result
```

## Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `start` | `S` | Starting node |
| `goal` | `S` or `Callable` | Target node or predicate |
| `neighbors` | `Callable` | Returns `(neighbor, cost)` pairs |
| `max_iter` | `int` | Maximum iterations |
| `max_cost` | `float` | Prune nodes exceeding this cost |

## Quick Example

```python
from solvor import dijkstra

graph = {
    'A': [('B', 1), ('C', 4)],
    'B': [('C', 2), ('D', 5)],
    'C': [('D', 1)],
    'D': []
}

result = dijkstra('A', 'D', lambda n: graph[n])
print(result.solution)  # ['A', 'B', 'C', 'D']
print(result.objective)  # 4
```

## Callable Goals

Find any node matching a condition:

```python
# Find first node with value >= 100
result = dijkstra(0, lambda n: n >= 100, get_neighbors)
```

## Cost Pruning

Use `max_cost` to limit search to paths within budget:

```python
# Only find paths costing <= 10
result = dijkstra(start, goal, neighbors, max_cost=10)
```

## When to Use

- **Weighted graphs with non-negative edges**
- **Road networks, routing, any graph with costs**

For negative edges, use `bellman_ford`. For unweighted graphs, use `bfs` (simpler). With a good heuristic, use `astar` for faster goal-directed search.

## See Also

- [Pathfinding](Pathfinding) - Parent category
- [astar](astar-&-astar_grid) - With heuristic for faster search
- [bellman_ford](bellman_ford) - For negative edges
- [bfs](bfs) - For unweighted graphs
