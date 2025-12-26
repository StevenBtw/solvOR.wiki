# dfs

**Depth-first search - explore deeply before backtracking, finds *a* path (not necessarily shortest).**

## Summary

- **Category:** [Pathfinding](Pathfinding)
- **Problem Type:** Reachability, connectivity, traversal
- **Complexity:** O(V + E)
- **Guarantees:** Finds a path if one exists (not necessarily shortest)
- **Status:** Returns `FEASIBLE`, `INFEASIBLE`, or `MAX_ITER`

## When to Use This

Use DFS when:
- You just need **any path**, not necessarily the shortest
- You're checking **connectivity** or **reachability**
- You want to **explore all reachable nodes** from a start
- Memory is tight (DFS uses O(depth) stack vs BFS's O(width) queue)
- You're implementing **topological sort**, **cycle detection**, or **connected components**

## When NOT to Use This

- **Shortest path needed** → Use `bfs` (unweighted) or `dijkstra` (weighted)
- **Goal-directed with heuristic** → Use `astar`
- **Negative edge weights** → Use `bellman_ford`
- **Need all shortest paths** → Use `floyd_warshall`

## Quick Examples

### Find a Path

```python
from solvor import dfs

graph = {'A': ['B', 'C'], 'B': ['D'], 'C': ['D'], 'D': []}

result = dfs('A', 'D', lambda n: graph[n])
print(result.solution)  # Some path: ['A', 'B', 'D'] or ['A', 'C', 'D']
print(result.objective)  # Path length (edges)
```

### Explore All Reachable Nodes

```python
from solvor import dfs

graph = {'A': ['B', 'C'], 'B': ['D'], 'C': [], 'D': []}

result = dfs('A', None, lambda n: graph.get(n, []))
print(result.solution)  # {'A', 'B', 'C', 'D'}
```

### Callable Goal (find first match)

```python
from solvor import dfs

# Find first node with value > 10
result = dfs(0, lambda n: n > 10, get_neighbors)
```

### Grid Navigation

```python
from solvor import dfs

def grid_neighbors(pos):
    x, y = pos
    for dx, dy in [(0, 1), (1, 0), (0, -1), (-1, 0)]:
        nx, ny = x + dx, y + dy
        if 0 <= nx < width and 0 <= ny < height and grid[ny][nx] != '#':
            yield (nx, ny)

result = dfs((0, 0), (width-1, height-1), grid_neighbors)
```

## Signature

```python
def dfs[S](
    start: S,
    goal: S | Callable[[S], bool] | None,
    neighbors: Callable[[S], Iterable[S]],
    *,
    max_iter: int = 1_000_000,
) -> Result
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `start` | `S` | required | Starting node |
| `goal` | `S`, `Callable`, or `None` | required | Target node, predicate function, or None to explore all |
| `neighbors` | `Callable` | required | Returns iterable of neighbor nodes |
| `max_iter` | `int` | `1_000_000` | Maximum iterations before stopping |

## Return Value

Returns a `Result` with:
- **solution**: Path as list `[start, ..., goal]`, or set of all reachable nodes if `goal=None`
- **objective**: Path length (number of edges), or node count if exploring all
- **iterations**: Number of nodes processed
- **evaluations**: Number of nodes visited
- **status**: `FEASIBLE` (path found), `INFEASIBLE` (no path), or `MAX_ITER`

## How DFS Works

DFS uses a stack (LIFO) to explore:

1. Push start node onto stack
2. Pop a node, mark as visited
3. If it's the goal, reconstruct path and return
4. Push all unvisited neighbors onto stack
5. Repeat until stack empty or goal found

```
Stack: [A]           Visit A, push B, C
Stack: [B, C]        Visit C, push D
Stack: [B, D]        Visit D (goal!) - return path
```

The stack means DFS goes **deep** before **wide** - it fully explores one branch before backtracking.

## DFS vs BFS

| Feature | DFS | BFS |
|---------|-----|-----|
| Data structure | Stack (LIFO) | Queue (FIFO) |
| Path found | Any path | Shortest path (by edges) |
| Memory | O(depth) | O(width) |
| Status on success | `FEASIBLE` | `OPTIMAL` |
| Best for | Connectivity, any path | Shortest unweighted path |

**When to prefer DFS:**
- Deep graphs where width >> depth
- Only need to know *if* a path exists
- Building spanning trees, topological sorts

**When to prefer BFS:**
- Need guaranteed shortest path
- Shallow graphs where depth >> width
- Level-order traversal

## Common Patterns

### Check if Two Nodes Are Connected

```python
def is_connected(start, end, neighbors):
    result = dfs(start, end, neighbors)
    return result.ok
```

### Find All Connected Components

```python
def find_components(nodes, neighbors):
    visited = set()
    components = []

    for node in nodes:
        if node not in visited:
            result = dfs(node, None, neighbors)
            visited.update(result.solution)
            components.append(result.solution)

    return components
```

### Check for Cycles

```python
def has_cycle(start, neighbors):
    # If DFS visits more unique nodes than edges, there's a cycle
    # (simplified - full cycle detection needs tracking back edges)
    result = dfs(start, None, neighbors)
    return len(result.solution) > 0  # Has reachable nodes
```

## See Also

- [bfs](bfs) - Full documentation for both BFS and DFS
- [dijkstra](dijkstra) - For weighted graphs
- [astar](astar-&-astar_grid) - For goal-directed search with heuristics
- [Pathfinding](Pathfinding) - Category overview
