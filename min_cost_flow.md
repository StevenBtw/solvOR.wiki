# min_cost_flow

**Minimum cost flow - route a specified amount of flow at minimum total cost.**

## Summary

- **Category:** [Network Flow & MST](Network-Flow-&-MST)
- **Problem Type:** Min-cost routing with capacity constraints
- **Complexity:** O(demand x V x E) using successive shortest paths
- **Guarantees:** Optimal if demand is satisfiable
- **Status:** Returns `OPTIMAL` or `INFEASIBLE`

## When to Use This

Use min_cost_flow when:
- You need to **route a specific amount** through a network
- Each edge has both a **capacity** and a **cost per unit**
- You want the **cheapest way** to satisfy demand
- Problem is **small to medium** sized

**Classic applications:**
- Transportation/logistics with shipping costs
- Resource allocation with different cost options
- Network routing with bandwidth costs
- Assignment problems (workers to jobs with costs)

## When NOT to Use This

- **Large networks** → Use `network_simplex` (much faster)
- **Just need max throughput** → Use `max_flow` (no costs)
- **One-to-one matching** → Use `solve_hungarian` (specialized, faster)
- **No capacity limits** → Use shortest path algorithms

## Quick Example

```python
from solvor import min_cost_flow

# Graph: node -> [(neighbor, capacity, cost), ...]
graph = {
    's': [('a', 10, 2), ('b', 10, 3)],  # s->a: cap 10, cost 2/unit
    'a': [('t', 10, 1)],                 # a->t: cap 10, cost 1/unit
    'b': [('t', 10, 1)],                 # b->t: cap 10, cost 1/unit
    't': []
}

result = min_cost_flow(graph, source='s', sink='t', demand=10)
print(result.objective)  # 30 (cheapest: 10 units via s->a->t = 10*(2+1))
print(result.solution)   # {('s', 'a'): 10, ('a', 't'): 10}
```

## Signature

```python
def min_cost_flow[Node](
    graph: dict[Node, list[tuple[Node, int, int]]],
    source: Node,
    sink: Node,
    demand: int,
) -> Result
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `graph` | `dict` | Adjacency dict: `node -> [(neighbor, capacity, cost), ...]` |
| `source` | `Node` | Source node where flow originates |
| `sink` | `Node` | Sink node where flow terminates |
| `demand` | `int` | Amount of flow to route from source to sink |

## Return Value

Returns a `Result` with:
- **solution**: Dict of `{(u, v): flow_amount}` for edges with positive flow
- **objective**: Total cost (sum of flow × cost for all edges)
- **status**: `OPTIMAL` if demand was satisfied, `INFEASIBLE` if impossible

## How It Works

Uses the **successive shortest paths** algorithm:

1. Find the shortest (cheapest) path from source to sink using Bellman-Ford
2. Push as much flow as possible along this path (limited by edge capacities and remaining demand)
3. Update residual capacities
4. Repeat until demand is satisfied or no path exists

```
Graph:           Iteration 1:              Iteration 2:
s --2-- a        Find cheapest path:       If more demand, find next
 \      |        s -> a -> t (cost 3/unit) cheapest path...
  3     1        Push flow along it
   \    |
    b --1-- t
```

The algorithm guarantees optimality because it always uses the cheapest available path.

## Example: Transportation Problem

Route goods from factories to warehouses at minimum shipping cost:

```python
from solvor import min_cost_flow

# Factories (supply) -> Warehouses (demand) with shipping costs
graph = {
    'factory_1': [('warehouse_A', 100, 5), ('warehouse_B', 100, 8)],
    'factory_2': [('warehouse_A', 100, 6), ('warehouse_B', 100, 4)],
    'source': [('factory_1', 80, 0), ('factory_2', 70, 0)],  # Production capacity
    'warehouse_A': [('sink', 60, 0)],  # Demand
    'warehouse_B': [('sink', 90, 0)],
    'sink': []
}

# Route 150 units total
result = min_cost_flow(graph, 'source', 'sink', demand=150)
print(f"Minimum shipping cost: {result.objective}")
print(f"Routing: {result.solution}")
```

## Example: Multi-Path Routing

When one path isn't enough:

```python
from solvor import min_cost_flow

# Network where single path has insufficient capacity
graph = {
    's': [('a', 5, 1), ('b', 5, 2)],  # Two paths with different costs
    'a': [('t', 5, 1)],
    'b': [('t', 5, 1)],
    't': []
}

# Need to route 8 units (more than any single path)
result = min_cost_flow(graph, 's', 't', demand=8)
# Uses 5 via s->a->t (cost 10) + 3 via s->b->t (cost 9) = 19 total
print(result.objective)  # 19
```

## min_cost_flow vs network_simplex

| Feature | min_cost_flow | network_simplex |
|---------|---------------|-----------------|
| Algorithm | Successive shortest paths | Network simplex |
| Complexity | O(demand × V × E) | O(V × E × log V) typically |
| Best for | Small networks | Large networks |
| Input format | Adjacency dict | Arc list with supplies |
| Setup | Simpler | More flexible |

**Use min_cost_flow** for quick setup on small problems.
**Use network_simplex** for better performance on larger instances.

## Handling Infeasibility

If demand cannot be satisfied (not enough capacity), returns `INFEASIBLE`:

```python
from solvor import min_cost_flow

graph = {
    's': [('t', 5, 1)],  # Only 5 units of capacity
    't': []
}

result = min_cost_flow(graph, 's', 't', demand=10)  # Want 10 units
print(result.status)  # INFEASIBLE
print(result.ok)      # False
```

## See Also

- [network_simplex](network_simplex) - Faster algorithm for large networks
- [max_flow](max_flow) - Maximum flow without costs
- [solve_hungarian](solve_hungarian) - Optimal assignment (special case)
- [Network Flow & MST](Network-Flow-&-MST) - Category overview
