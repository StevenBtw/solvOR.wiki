# prim

**Prim's algorithm - grow a minimum spanning tree from a starting node.**

## Summary

- **Category:** [Network Flow & MST](Network-Flow-&-MST)
- **Problem Type:** Minimum Spanning Tree
- **Complexity:** O((V + E) log V) with binary heap
- **Guarantees:** Optimal MST
- **Status:** Returns `OPTIMAL` or `INFEASIBLE` (disconnected graph)

## When to Use This

Use Prim's when:
- You have an **adjacency dict** representation of your graph
- Your graph is **dense** (many edges per node)
- You want to **grow from a specific starting node**
- You're building the MST **incrementally** (can stop early)

## When NOT to Use This

- **Edge list input** → Use `kruskal` (simpler setup)
- **Sparse graphs** → `kruskal` may be faster
- **Shortest paths** → Use `dijkstra` (different problem!)
- **Directed graphs** → MST is for undirected graphs

## Quick Example

```python
from solvor import prim

graph = {
    0: [(1, 4), (2, 3)],
    1: [(0, 4), (2, 2), (3, 5)],
    2: [(0, 3), (1, 2), (3, 6)],
    3: [(1, 5), (2, 6)]
}

result = prim(graph, start=0)
print(result.solution)   # [(0, 2, 3), (2, 1, 2), (1, 3, 5)]
print(result.objective)  # 10 (total weight)
```

## Signature

```python
def prim[Node](
    graph: dict[Node, Iterable[tuple[Node, float]]],
    *,
    start: Node | None = None,
) -> Result
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `graph` | `dict` | required | Adjacency dict: `node -> [(neighbor, weight), ...]` |
| `start` | `Node \| None` | `None` | Starting node (defaults to first key in dict) |

## Return Value

Returns a `Result` with:
- **solution**: List of MST edges as `(u, v, weight)` tuples
- **objective**: Total weight of the MST
- **iterations**: Number of heap operations
- **evaluations**: Number of edges examined
- **status**: `OPTIMAL` or `INFEASIBLE` (if graph is disconnected)

## How Prim's Works

Prim's grows the MST like Dijkstra grows shortest path trees:

1. Start with a single node in the tree
2. Find the minimum-weight edge connecting tree to non-tree
3. Add that edge and the new node to the tree
4. Repeat until all nodes are in the tree

```
Graph:          Step 1: Start at 0        Step 2: Add edge 0-2
0 --4-- 1       Tree: {0}                 Tree: {0, 2}
|     / |       Candidate: 0-1(4), 0-2(3) Add: 0-2 (weight 3)
3   2   5
| /     |       Step 3: Add edge 2-1      Step 4: Add edge 1-3
2 --6-- 3       Tree: {0, 2, 1}           Tree: {0, 2, 1, 3}
                Add: 2-1 (weight 2)       Add: 1-3 (weight 5)

MST: [(0,2,3), (2,1,2), (1,3,5)] = 10
```

## Prim vs Kruskal

| Feature | Prim | Kruskal |
|---------|------|---------|
| Input format | Adjacency dict | Edge list |
| Approach | Grow tree from node | Union edges globally |
| Best for | Dense graphs | Sparse graphs |
| Data structure | Priority queue | Union-Find |
| Can start from specific node | Yes | No |
| Early termination | Natural | Harder |

**Choose Prim when:**
- Graph is already in adjacency dict form
- Graph is dense (E close to V²)
- You want control over starting node
- You might want partial MST

**Choose Kruskal when:**
- Graph is given as edge list
- Graph is sparse
- You just want the MST, don't care about starting point

## Working with Different Node Types

Prim is generic - nodes can be any hashable type:

```python
from solvor import prim

# String nodes
graph = {
    'A': [('B', 1), ('C', 4)],
    'B': [('A', 1), ('C', 2)],
    'C': [('A', 4), ('B', 2)]
}
result = prim(graph, start='A')

# Tuple nodes (coordinates)
graph = {
    (0, 0): [((1, 0), 1), ((0, 1), 1)],
    (1, 0): [((0, 0), 1), ((1, 1), 1)],
    (0, 1): [((0, 0), 1), ((1, 1), 1)],
    (1, 1): [((1, 0), 1), ((0, 1), 1)]
}
result = prim(graph)
```

## Handling Disconnected Graphs

If the graph is disconnected, Prim returns `INFEASIBLE`:

```python
from solvor import prim

# Two disconnected components
graph = {
    0: [(1, 1)],
    1: [(0, 1)],
    2: [(3, 1)],  # Separate component
    3: [(2, 1)]
}

result = prim(graph, start=0)
print(result.status)  # INFEASIBLE
print(result.ok)      # False
```

For disconnected graphs where you want a forest, use `kruskal` with `allow_forest=True`.

## Applications

- **Network design**: Lay cables/pipes with minimum total length
- **Clustering**: Stop Prim early to get connected clusters
- **Approximation algorithms**: MST is basis for 2-approximation to TSP
- **Image segmentation**: Connect similar pixels at minimum cost

## See Also

- [kruskal](kruskal) - Full documentation for both MST algorithms
- [dijkstra](dijkstra) - Shortest paths (different problem)
- [Network Flow & MST](Network-Flow-&-MST) - Category overview
