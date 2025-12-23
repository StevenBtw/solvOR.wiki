# solve_binpack

**Bin packing using classic heuristics (FFD, BFD, etc.).**

## At a Glance

- **Category:** Combinatorial Optimization
- **Problem Type:** Bin Packing
- **Complexity:** O(n log n) for decreasing heuristics
- **Guarantees:** FFD uses at most 11/9 × OPT + 6/9 bins
- **Status:** Returns `FEASIBLE`

## When to Use This

Pack items into minimum number of fixed-capacity bins. Fast heuristics that work well in practice. For optimal solutions, use MILP.

**Algorithms available:**
- `first-fit` / `first-fit-decreasing`
- `best-fit` / `best-fit-decreasing`

**Real examples:**
- Container loading
- VM placement
- Memory allocation
- Cutting stock problems

## Quick Example

```python
from solvor.bin_pack import solve_binpack

items = [4, 8, 1, 4, 2, 1]
capacity = 10

result = solve_binpack(items, capacity, algorithm="best-fit-decreasing")
print(f"Bins used: {result.objective}")
print(f"Assignment: {result.solution}")  # bin index per item
```

## See Also
- [`solve_knapsack`](solve_knapsack)
- [`solve_milp`](solve_milp) for optimal bin packing
