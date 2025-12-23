# solve_knapsack

**0/1 Knapsack solver using dynamic programming.**

## At a Glance

- **Category:** Combinatorial Optimization
- **Problem Type:** 0/1 Knapsack
- **Complexity:** O(n × capacity)
- **Guarantees:** Optimal solution
- **Status:** Returns `OPTIMAL`

## When to Use This

The classic: select items to maximize value without exceeding weight capacity. This solver uses pseudo-polynomial DP, exact and fast for reasonable capacities.

**Real examples:**
- Budget allocation
- Cargo loading
- Project selection
- Resource allocation with fixed items

## Quick Example

```python
from solvor import solve_knapsack

values = [60, 100, 120]
weights = [10, 20, 30]
capacity = 50

result = solve_knapsack(values, weights, capacity)
print(f"Selected items: {result.solution}")  # [1, 2]
print(f"Total value: {result.objective}")     # 220
```

## See Also
- [Linear & Integer Programming](Linear-&-Integer-Programming)
- [`solve_milp`](solve_milp) for variants
