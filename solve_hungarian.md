# solve_hungarian

**Optimal assignment in O(n³), the workhorse for one-to-one matching.**

## Summary

- **Category:** [Assignment](Assignment)
- **Problem Type:** Optimal bipartite matching
- **Complexity:** O(n³)
- **Guarantees:** Globally optimal assignment
- **Status:** Returns `OPTIMAL`

## When to Use This

Use `solve_hungarian` when:
- **n workers need n tasks** (or rectangular: min(m,n) assignments)
- **Each worker does exactly one task** and each task done by exactly one worker
- **Minimize (or maximize)** total cost

**Classic examples:**
- Assign employees to shifts
- Match students to projects
- Pair resources to jobs

## When NOT to Use This

- **Matching within a single group** (roommates, tennis doubles) → Use matching algorithms
- **One worker handles multiple tasks** → Use `min_cost_flow`
- **One task needs multiple workers** → Use `min_cost_flow`
- **General network flow** → Use `max_flow` or `min_cost_flow`

## Quick Example

```python
from solvor import solve_hungarian

costs = [
    [10, 5, 13],  # Worker 0's costs for each task
    [3, 9, 18],   # Worker 1's costs
    [10, 6, 12]   # Worker 2's costs
]

result = solve_hungarian(costs)
print(result.solution)  # [1, 0, 2] -> Worker 0→Task 1, Worker 1→Task 0, Worker 2→Task 2
print(result.objective)  # 20 (total cost: 5 + 3 + 12)
```

## Signature

```python
def solve_hungarian(
    cost_matrix: Sequence[Sequence[float]],
    *,
    minimize: bool = True,
) -> Result
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `cost_matrix` | `Sequence[Sequence[float]]` | required | n×m cost matrix, cost[i][j] = cost of assigning row i to column j |
| `minimize` | `bool` | `True` | If False, maximize total value instead |

## Return Value

Returns a `Result` with:
- **solution**: List where `solution[i]` = column (task) assigned to row i (worker). Value is `-1` if row is unassigned (rectangular case with more rows than columns).
- **objective**: Total cost (or value if maximizing)
- **status**: Always `OPTIMAL`

## Maximize Example

```python
# Maximize total value (e.g., matching skills to tasks)
values = [
    [5, 8, 2],
    [3, 9, 1],
    [7, 4, 6]
]

result = solve_hungarian(values, minimize=False)
print(result.objective)  # Maximum total value
```

## Rectangular Matrices

Hungarian handles non-square matrices:

```python
# More tasks than workers: some tasks unassigned
costs = [
    [10, 5, 13, 4],  # 2 workers
    [3, 9, 18, 13]   # 4 tasks
]
result = solve_hungarian(costs)
# Assigns 2 workers to 2 tasks, 2 tasks left unassigned

# More workers than tasks: some workers unassigned
costs = [
    [10, 5],   # 4 workers
    [3, 9],    # 2 tasks
    [7, 2],
    [8, 6]
]
result = solve_hungarian(costs)
# solution contains -1 for unassigned workers
```

## How It Works

The Hungarian algorithm:
1. **Row/column reduction**: Subtract row and column minima
2. **Find initial assignment** using zeros in reduced matrix
3. **Augment matching** when stuck using primal-dual technique
4. Repeat until all rows assigned

The algorithm uses potentials (dual variables) to maintain complementary slackness while searching for augmenting paths.

## Comparison with Other Solvers

| Problem | Solver |
|---------|--------|
| 1-to-1 bipartite matching | `solve_hungarian` (optimal) |
| Many-to-one assignment | `min_cost_flow` |
| Maximum cardinality matching | `max_flow` |
| Weighted matching in general graph | Use specialized library |

## See Also

- [min_cost_flow](max_flow) - For capacitated assignment
- [solve_assignment](max_flow) - Alternative interface (same algorithm)
- [Assignment](Assignment) - Category overview
