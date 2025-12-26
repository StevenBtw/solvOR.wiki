# kruskal & prim

**Minimum Spanning Tree - connect all nodes at minimum total cost.**

## Summary

- **Category:** [Network Flow & MST](Network-Flow-&-MST)
- **Problem Type:** Minimum Spanning Tree
- **Complexity:** Kruskal O(E log E), Prim O((V+E) log V)
- **Guarantees:** Optimal MST
- **Status:** Returns `OPTIMAL` or `INFEASIBLE` (disconnected)

## When to Use This

Use MST algorithms when:
- **Connect all nodes** with minimum total edge weight
- **Network design** - cables, pipes, roads
- **Clustering** - stop early to get k clusters
- **Approximation** - basis for TSP, Steiner tree

## When NOT to Use This

- **Directed graphs** → Use min-cost arborescence
- **Shortest paths** → Use Dijkstra/Bellman-Ford
- **Multiple components OK** → Use `allow_forest=True`

## Quick Examples

### Kruskal (edge list)

```python
from solvor import kruskal

edges = [
    (0, 1, 4), (0, 2, 3), (1, 2, 2),
    (1, 3, 5), (2, 3, 6)
]

result = kruskal(n_nodes=4, edges=edges)
print(result.solution)   # [(1, 2, 2), (0, 2, 3), (1, 3, 5)]
print(result.objective)  # 10
```

### Prim (adjacency dict)

```python
from solvor import prim

graph = {
    0: [(1, 4), (2, 3)],
    1: [(0, 4), (2, 2), (3, 5)],
    2: [(0, 3), (1, 2), (3, 6)],
    3: [(1, 5), (2, 6)]
}

result = prim(graph, start=0)
print(result.solution)   # MST edges
print(result.objective)  # Total weight
```

## Signatures

### kruskal

```python
def kruskal(
    n_nodes: int,
    edges: list[tuple[int, int, float]],
    *,
    allow_forest: bool = False,
) -> Result
```

### prim

```python
def prim[Node](
    graph: dict[Node, Iterable[tuple[Node, float]]],
    *,
    start: Node | None = None,
) -> Result
```

## Parameters

### kruskal

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `n_nodes` | `int` | required | Number of nodes (0 to n_nodes-1) |
| `edges` | `list[tuple]` | required | Edge list as (u, v, weight) |
| `allow_forest` | `bool` | `False` | If True, return forest for disconnected graph |

### prim

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `graph` | `dict` | required | Adjacency dict: node -> [(neighbor, weight), ...] |
| `start` | `Node \| None` | `None` | Starting node (defaults to first) |

## Return Value

Returns a `Result` with:
- **solution**: List of MST edges as (u, v, weight) tuples
- **objective**: Total weight of MST
- **status**: `OPTIMAL` or `INFEASIBLE` (disconnected without allow_forest)

## Disconnected Graphs

By default, returns `INFEASIBLE` if graph is disconnected:

```python
edges = [(0, 1, 1), (2, 3, 1)]  # Two components
result = kruskal(4, edges)
print(result.status)  # INFEASIBLE
```

Use `allow_forest=True` to get minimum spanning forest:

```python
result = kruskal(4, edges, allow_forest=True)
print(result.status)     # FEASIBLE
print(result.solution)   # [(0, 1, 1), (2, 3, 1)]
print(result.objective)  # 2
```

## Kruskal vs Prim

| Algorithm | Input Format | Best For |
|-----------|-------------|----------|
| `kruskal` | Edge list | Sparse graphs, simple setup |
| `prim` | Adjacency dict | Dense graphs, existing adj structure |

Both produce the same MST (or one of equal weight if ties exist).

## How They Work

**Kruskal**: Sort edges by weight, greedily add smallest edge that doesn't create a cycle. Uses Union-Find for O(1) cycle detection.

**Prim**: Start from a node, greedily add the cheapest edge connecting the tree to a new node. Uses priority queue.

## Applications

- **Network design**: Minimize cable/pipe length
- **Clustering**: Remove k-1 heaviest edges → k clusters
- **Approximation**: MST gives 2-approximation for metric TSP
- **Circuit design**: Minimum wire length

## See Also

- [dijkstra](dijkstra) - Shortest paths (different problem)
- [Network Flow & MST](Network-Flow-&-MST) - Category overview
