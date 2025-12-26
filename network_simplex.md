# network_simplex

**Network simplex, specialized simplex for flow networks.**

## At a Glance

- **Category:** [Network Flow & MST](Network-Flow-&-MST)
- **Problem Type:** Min-cost flow (large scale)
- **Complexity:** O(V²E) typical

Simplex on a diet, exploits flow network structure.

## When to Use

- **Large min-cost flow problems** - scales better than successive shortest paths
- **Transportation/logistics networks** - routing goods from suppliers to consumers
- **Assignment problems as flow** - when modeled as bipartite network flow
- **Multi-commodity flow** - decomposed into single-commodity subproblems

## When NOT to Use

- **Tiny networks** - `min_cost_flow` is simpler with less setup overhead
- **Non-flow problems** - use `solve_lp` or `solve_milp` for general optimization
- **Max flow only** - use `max_flow` if you don't care about costs
- **Shortest paths** - use `dijkstra` or `bellman_ford` for single-pair routing

## Quick Example

```python
from solvor import network_simplex

arcs = [
    (0, 1, 10, 2),  # (from, to, capacity, cost)
    (0, 2, 5, 3),
    (1, 3, 10, 1),
    (2, 3, 10, 1)
]
supplies = [15, 0, 0, -15]  # +produce, -consume, 0=passthrough

result = network_simplex(n_nodes=4, arcs=arcs, supplies=supplies)
print(result.solution)   # {(0, 1): 10, (0, 2): 5, (1, 3): 10, (2, 3): 5}
print(result.objective)  # Total cost
```

## Signature

```python
def network_simplex(
    n_nodes: int,
    arcs: list[tuple[int, int, int, float]],
    supplies: list[float],
    *,
    max_iter: int = 1_000_000,
) -> Result
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `n_nodes` | `int` | Number of nodes in the network (0-indexed) |
| `arcs` | `list[tuple[int, int, int, float]]` | List of (from, to, capacity, cost) tuples |
| `supplies` | `list[float]` | Supply/demand at each node: positive=source, negative=sink, zero=transship |
| `max_iter` | `int` | Maximum pivot iterations (default: 1,000,000) |

## Result

| Field | Type | Description |
|-------|------|-------------|
| `solution` | `dict[(int,int), int]` | Flow on each arc as {(from, to): flow} |
| `objective` | `float` | Total transportation cost |
| `status` | `Status` | OPTIMAL, INFEASIBLE, or MAX_ITER |

## How It Works

Network simplex maintains a spanning tree of the flow network instead of a dense simplex tableau:

1. **Initialize** with artificial arcs to root node (Big-M method)
2. **Find entering arc** with negative reduced cost (pricing)
3. **Find cycle** created by adding entering arc to tree
4. **Augment flow** around cycle until an arc saturates
5. **Pivot** - swap entering/leaving arcs in spanning tree
6. **Repeat** until no negative reduced costs

The spanning tree structure makes pivots O(V) instead of O(V²).

## Modeling Notes

- **Balance constraint**: `sum(supplies)` must equal zero (flow conservation)
- **Nodes**: 0-indexed from 0 to n_nodes-1
- **Capacities**: Integer capacities for exact arithmetic
- **Costs**: Can be float, minimize total `flow * cost`

## See Also

- [min_cost_flow](min_cost_flow) - Simpler successive shortest paths approach
- [max_flow](max_flow) - When cost doesn't matter, just maximize flow
- [simplex](simplex) - General LP simplex (not network-specialized)
