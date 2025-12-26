# astar & astar_grid

**A* search - Dijkstra with a heuristic compass.**

## Summary

- **Category:** [Pathfinding](Pathfinding)
- **Problem Type:** Goal-directed shortest path
- **Complexity:** O((V + E) log V) best case
- **Guarantees:** Optimal with admissible heuristic

## Signatures

```python
def astar(
    start: S,
    goal: S | Callable[[S], bool],
    neighbors: Callable[[S], Iterable[tuple[S, float]]],
    heuristic: Callable[[S], float],
    *,
    weight: float = 1.0,
    max_iter: int = 1_000_000,
    max_cost: float | None = None,
) -> Result

def astar_grid(
    grid: Sequence[Sequence[int]],
    start: tuple[int, int],
    goal: tuple[int, int],
    *,
    directions: Literal[4, 8] = 4,
    heuristic: Literal["auto", "manhattan", "octile", "euclidean", "chebyshev"] = "auto",
    blocked: int | set[int] = 1,
    costs: dict[int, float] | None = None,
    weight: float = 1.0,
    max_iter: int = 1_000_000,
) -> Result
```

## Parameters

### astar

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `start` | `S` | Starting state |
| `goal` | `S` or `Callable[[S], bool]` | Target state or predicate function |
| `neighbors` | `Callable` | Returns `(neighbor, cost)` pairs |
| `heuristic` | `Callable[[S], float]` | Estimated cost to goal (must be admissible) |
| `weight` | `float` | Heuristic weight. 1.0 = optimal, >1 = faster but suboptimal |
| `max_iter` | `int` | Maximum iterations before giving up |
| `max_cost` | `float` | Prune nodes exceeding this g-cost |

### astar_grid

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `grid` | `Sequence[Sequence[int]]` | 2D grid of cell values |
| `start` | `tuple[int, int]` | Starting (row, col) |
| `goal` | `tuple[int, int]` | Target (row, col) |
| `directions` | `4` or `8` | Movement directions (4=cardinal, 8=+diagonals) |
| `heuristic` | `str` | Heuristic type (see below) |
| `blocked` | `int` or `set[int]` | Cell values that are impassable |
| `costs` | `dict[int, float]` | Custom traversal costs by cell value |
| `weight` | `float` | Heuristic weight (1.0 = optimal) |
| `max_iter` | `int` | Maximum iterations |

## Heuristics

| Heuristic | Formula | Use When |
| --------- | ------- | -------- |
| `"manhattan"` | \|dx\| + \|dy\| | 4-directional movement |
| `"octile"` | max(dx,dy) + (sqrt(2)-1) * min(dx,dy) | 8-directional movement |
| `"euclidean"` | sqrt(dx² + dy²) | Any direction (always admissible) |
| `"chebyshev"` | max(\|dx\|, \|dy\|) | 8-dir with diagonal cost = 1 |
| `"auto"` | octile if 8-dir, manhattan if 4-dir | Default |

## Quick Example

```python
from solvor import astar, astar_grid

# A* on 2D grid (simplest approach)
maze = [
    [0, 0, 1, 0],
    [0, 0, 0, 0],
    [1, 1, 1, 0],
    [0, 0, 0, 0]
]
result = astar_grid(maze, start=(0, 0), goal=(3, 3), blocked=1)
print(result.solution)  # Path through the maze

# A* with custom heuristic (for non-grid problems)
def heuristic(node):
    return distance_to_goal(node)

result = astar(start, goal, neighbors, heuristic)
```

## Callable Goals

You can pass a predicate function instead of a fixed goal:

```python
# Find any node with value >= 100
result = astar(
    start=0,
    goal=lambda n: n >= 100,  # Callable predicate
    neighbors=get_neighbors,
    heuristic=lambda n: max(0, 100 - n),
)
```

## Weighted A*

Setting `weight > 1` trades optimality for speed:

```python
# Faster search, may not find optimal path
result = astar(start, goal, neighbors, heuristic, weight=1.5)
# result.status == Status.FEASIBLE (not OPTIMAL)
```

## Terrain Costs

Use `costs` to make some cells more expensive to traverse:

```python
grid = [
    [0, 2, 2, 0],  # 2 = swamp (expensive)
    [0, 0, 0, 0],
]
result = astar_grid(
    grid,
    start=(0, 0),
    goal=(0, 3),
    costs={2: 5.0},  # Swamp costs 5x more
)
# Will prefer going around if cheaper
```

## See Also

- [Cookbook: Shortest Path Grid](Cookbook-Shortest-Path-Grid)
- [Pathfinding](Pathfinding)
- [dijkstra](dijkstra) - When you don't have a heuristic
- [bfs](bfs) - For unweighted graphs
