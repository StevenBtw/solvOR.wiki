# max_flow, min_cost_flow, solve_assignment

**Network flow algorithms for bottleneck analysis and assignment.**

## Summary

- **Category:** [Network Flow & MST](Network-Flow-&-MST)
- **Problem Type:** Maximum throughput / minimum cost routing
- **Complexity:** max_flow: O(VE²), min_cost_flow: O(V²E)
- **Guarantees:** Optimal
- **Status:** Returns `OPTIMAL` or `INFEASIBLE`

## Signatures

```python
def max_flow(
    graph: dict[Node, list[tuple[Node, int, ...]]],
    source: Node,
    sink: Node,
) -> Result

def min_cost_flow(
    graph: dict[Node, list[tuple[Node, int, int]]],
    source: Node,
    sink: Node,
    demand: int,
) -> Result

def solve_assignment(
    cost_matrix: Sequence[Sequence[float]],
) -> Result
```

## Graph Format

Edges are `(neighbor, capacity, cost)` tuples:

```python
graph = {
    's': [('a', 10, 1), ('b', 5, 2)],  # (neighbor, capacity, cost)
    'a': [('t', 10, 1)],
    'b': [('t', 5, 1)],
    't': []
}
```

For `max_flow`, cost is ignored (but must be present as 0).

## Return Values

- **max_flow**: `solution` is dict of edge flows `{(u,v): flow}`, `objective` is total flow
- **min_cost_flow**: `solution` is dict of edge flows, `objective` is total cost
- **solve_assignment**: `solution` is list of assignments `[worker_i -> task_j]`, `objective` is total cost

## Quick Examples

```python
from solvor import max_flow, min_cost_flow, solve_assignment

# Max flow: find bottleneck
graph = {
    's': [('a', 10, 0), ('b', 5, 0)],
    'a': [('t', 5, 0), ('b', 15, 0)],
    'b': [('t', 10, 0)],
    't': []
}
result = max_flow(graph, source='s', sink='t')
print(result.objective)  # 15 (total flow)

# Min cost flow: cheapest routing
result = min_cost_flow(graph, 's', 't', demand=10)
print(result.objective)  # Total cost

# Assignment: workers to tasks
costs = [[10, 5, 13], [3, 9, 18], [10, 6, 12]]
result = solve_assignment(costs)
print(result.solution)  # [1, 0, 2] worker i assigned to task solution[i]
```

## When to Use

- **max_flow**: Network capacity, bipartite matching, bottleneck analysis
- **min_cost_flow**: Transportation with costs, logistics optimization
- **solve_assignment**: Worker-task assignment, job scheduling

## See Also

- [Network Flow & MST](Network-Flow-&-MST) - Parent category
- [solve_hungarian](solve_hungarian) - Alternative assignment algorithm
- [network_simplex](network_simplex) - Alternative for min cost flow
