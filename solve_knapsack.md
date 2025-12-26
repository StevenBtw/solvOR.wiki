# solve_knapsack

**0/1 Knapsack solver using dynamic programming.**

## Summary

- **Category:** Combinatorial Optimization
- **Problem Type:** 0/1 Knapsack
- **Complexity:** O(n x capacity) pseudo-polynomial
- **Guarantees:** Optimal solution
- **Status:** Returns `OPTIMAL`

## When to Use This

The classic problem: select items to maximize value without exceeding weight capacity. Each item is taken or left (0/1), no fractional items.

**Real examples:**
- Budget allocation
- Cargo loading
- Project selection
- Resource allocation with fixed choices

## When NOT to Use This

- **Fractional items allowed** → Use greedy (sort by value/weight ratio)
- **Multiple knapsacks** → Use MILP
- **Multiple constraints** → Use MILP or CP-SAT
- **Very large capacity (>10^6)** → Use MILP or approximation

## Quick Example

```python
from solvor import solve_knapsack

values = [60, 100, 120]
weights = [10, 20, 30]
capacity = 50

result = solve_knapsack(values, weights, capacity)
print(f"Selected items: {result.solution}")  # (1, 2)
print(f"Total value: {result.objective}")    # 220
```

## Signature

```python
def solve_knapsack(
    values: Sequence[float],
    weights: Sequence[float],
    capacity: float,
    *,
    minimize: bool = False,
) -> Result
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `values` | `Sequence[float]` | required | Value of each item |
| `weights` | `Sequence[float]` | required | Weight of each item |
| `capacity` | `float` | required | Maximum total weight |
| `minimize` | `bool` | `False` | If True, minimize total value instead |

## Return Value

Returns a `Result` with:
- **solution**: Tuple of selected item indices (0-based)
- **objective**: Total value of selected items
- **status**: `OPTIMAL`

## Minimize Mode

Use `minimize=True` for problems where you want lowest value that fits:

```python
# Select items with minimum cost
costs = [100, 10, 50]
weights = [5, 5, 5]
capacity = 10

result = solve_knapsack(costs, weights, capacity, minimize=True)
# Takes nothing (0 cost) since there's no requirement to take items
```

**Note:** Minimize mode is mainly useful with negative values or when combined with other constraints.

## Fractional Weights

The solver handles fractional weights by internal scaling:

```python
values = [100, 200]
weights = [1.5, 2.5]
capacity = 3.0

result = solve_knapsack(values, weights, capacity)
# Works correctly with fractional values
```

## How It Works

Uses dynamic programming with space optimization:

1. Create DP table: `dp[w]` = max value achievable with capacity `w`
2. For each item, update table from right to left (prevents reuse)
3. Backtrack to find which items were selected

**Time:** O(n x capacity)
**Space:** O(n x capacity) for tracking selected items

## Comparison with MILP

| Approach | Optimality | Speed | Best For |
|----------|-----------|-------|----------|
| `solve_knapsack` | Optimal | Fast | Pure 0/1 knapsack |
| `solve_milp` | Optimal | Slower | Variants, multiple constraints |

Use MILP when you need:
- Multiple knapsacks
- Item dependencies (if A then B)
- Additional constraints beyond weight

## Example: Budget Allocation

```python
from solvor import solve_knapsack

# Projects with expected ROI and cost
projects = [
    ("Web App", 150, 40),      # (name, value, cost)
    ("Mobile", 200, 60),
    ("API", 100, 30),
    ("Analytics", 80, 25),
]

values = [p[1] for p in projects]
costs = [p[2] for p in projects]
budget = 100

result = solve_knapsack(values, costs, budget)

print("Selected projects:")
for i in result.solution:
    print(f"  {projects[i][0]}: value={projects[i][1]}, cost={projects[i][2]}")
print(f"Total value: {result.objective}")
print(f"Total cost: {sum(costs[i] for i in result.solution)}")
```

## See Also

- [solve_milp](solve_milp) - For knapsack variants with extra constraints
- [solve_bin_pack](solve_bin_pack) - Opposite problem: minimize bins to fit all items
- [Linear & Integer Programming](Linear-&-Integer-Programming) - Category overview
