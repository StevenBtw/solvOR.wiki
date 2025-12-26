# floyd_warshall

**All-pairs shortest paths, O(V³) but gets everything at once.**

## Summary

- **Category:** [Pathfinding](Pathfinding)
- **Problem Type:** All-pairs shortest paths
- **Complexity:** O(V³) time, O(V²) space
- **Guarantees:** Exact shortest paths for all pairs
- **Status:** Returns `OPTIMAL` or `UNBOUNDED` (negative cycle)

## When to Use This

Use `floyd_warshall` when you need **all** pairwise distances at once:
- Network diameter (max distance between any two nodes)
- Reachability matrices (which nodes can reach which)
- Precomputing route tables for repeated queries
- Transitive closure of a graph

**Handles negative edges** (unlike Dijkstra), but detects negative cycles.

## When NOT to Use This

- **Single-source shortest path** → Use [`dijkstra`](dijkstra) (faster)
- **Single-source with negative edges** → Use [`bellman_ford`](bellman_ford)
- **Large sparse graph (>200 nodes)** → Run Dijkstra from each source instead
- **Unweighted BFS distances** → Use [`bfs`](bfs) from each source

## Quick Example

```python
from solvor import floyd_warshall

edges = [(0, 1, 4), (1, 2, 3), (0, 2, 10)]
result = floyd_warshall(n_nodes=3, edges=edges)
distances = result.solution  # dist[i][j] = shortest path from i to j
print(distances[0][2])  # 7 (via node 1)
```

## Signature

```python
def floyd_warshall(
    n_nodes: int,
    edges: list[tuple[int, int, float]],
    *,
    directed: bool = True,
) -> Result
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `n_nodes` | `int` | required | Number of vertices (0 to n_nodes-1) |
| `edges` | `list[tuple[int, int, float]]` | required | Edge list as (from, to, weight) tuples |
| `directed` | `bool` | `True` | If False, treat edges as bidirectional |

## Return Value

Returns a `Result` with:
- **solution**: 2D list `dist[i][j]` = shortest path from i to j (or `inf` if unreachable)
- **objective**: Always 0
- **iterations**: Number of relaxation operations (V³)
- **status**: `OPTIMAL` or `UNBOUNDED` (negative cycle detected)

## Detecting Negative Cycles

If a negative cycle exists, the algorithm returns `Status.UNBOUNDED`:

```python
from solvor import floyd_warshall
from solvor.types import Status

edges = [(0, 1, 1), (1, 2, -3), (2, 0, 1)]  # Cycle with total weight -1
result = floyd_warshall(3, edges)

if result.status == Status.UNBOUNDED:
    print("Negative cycle detected!")
```

## Undirected Graphs

```python
# Undirected: each edge works both ways
edges = [(0, 1, 5), (1, 2, 3)]
result = floyd_warshall(3, edges, directed=False)

dist = result.solution
print(dist[0][1])  # 5
print(dist[1][0])  # 5 (same, since undirected)
```

## Complexity

- **Time**: O(V³) - cubic in number of vertices
- **Space**: O(V²) - for the distance matrix

Works well for graphs up to a few hundred nodes. For larger graphs, consider running Dijkstra from each source (parallelizable).

## Comparison with Other Pathfinding

| Algorithm | Use Case | Negative Edges | Complexity |
|-----------|----------|----------------|------------|
| `floyd_warshall` | All-pairs | Yes | O(V³) |
| `dijkstra` | Single-source | No | O((V+E) log V) |
| `bellman_ford` | Single-source | Yes | O(VE) |
| `bfs` | Unweighted single-source | N/A | O(V+E) |

## See Also

- [dijkstra](dijkstra) - Single-source shortest paths
- [bellman_ford](bellman_ford) - Single-source with negative edges
- [Pathfinding](Pathfinding) - Category overview
