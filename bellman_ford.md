# bellman_ford

**Shortest paths with negative edges, the true edgelord.**

## Summary

- **Category:** [Pathfinding](Pathfinding)
- **Problem Type:** Shortest path with negative weights
- **Complexity:** O(VE)
- **Guarantees:** Optimal, detects negative cycles
- **Status:** Returns `OPTIMAL`, `INFEASIBLE`, or `UNBOUNDED`

## Signature

```python
def bellman_ford(
    start: int,
    edges: list[tuple[int, int, float]],
    n_nodes: int,
    *,
    target: int | None = None,
) -> Result
```

## Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `start` | `int` | Starting node index |
| `edges` | `list[tuple[int, int, float]]` | List of (u, v, weight) edges |
| `n_nodes` | `int` | Total number of nodes |
| `target` | `int` | Optional target node (returns path if set) |

## Return Values

- **With `target`**: `solution` is the path (list of node indices), `objective` is the path cost
- **Without `target`**: `solution` is a dict `{node: distance}` for all reachable nodes

## Status Codes

| Status | Meaning |
| ------ | ------- |
| `OPTIMAL` | Path found |
| `INFEASIBLE` | Target unreachable |
| `UNBOUNDED` | Negative cycle detected |

## Quick Example

```python
from solvor import bellman_ford

edges = [
    (0, 1, 4),   # u, v, weight
    (0, 2, 5),
    (1, 2, -3),  # Negative edge!
    (2, 3, 4),
]

# All distances from node 0
result = bellman_ford(0, edges, n_nodes=4)
print(result.solution)  # {0: 0, 1: 4, 2: 1, 3: 5}

# Specific path to node 3
result = bellman_ford(0, edges, n_nodes=4, target=3)
print(result.solution)  # [0, 1, 2, 3]
print(result.objective)  # 5.0
```

## When to Use

Use only when you have negative edge weights. Otherwise, Dijkstra is much faster.

**Real examples:**
- Currency arbitrage detection
- Trading routes with profit legs
- Any graph where edges can "give back"

## See Also

- [Pathfinding](Pathfinding) - Parent category
- [dijkstra](dijkstra) - Faster for non-negative edges
- [floyd_warshall](floyd_warshall) - All-pairs with negative edges
