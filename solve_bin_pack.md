# solve_bin_pack

**Bin packing using classic heuristics (FFD, BFD, etc.).**

## Summary

- **Category:** Combinatorial Optimization
- **Problem Type:** Bin Packing
- **Complexity:** O(n log n) for decreasing heuristics
- **Guarantees:** FFD uses at most 11/9 × OPT + 6/9 bins
- **Status:** Returns `FEASIBLE` (or `OPTIMAL` for single bin)

## Signature

```python
def solve_bin_pack(
    item_sizes: Sequence[float],
    bin_capacity: float,
    *,
    algorithm: str = "best-fit-decreasing",
) -> Result
```

## Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `item_sizes` | `Sequence[float]` | List of item sizes to pack |
| `bin_capacity` | `float` | Maximum capacity of each bin |
| `algorithm` | `str` | Packing algorithm to use |

## Algorithms

| Algorithm | Description |
| --------- | ----------- |
| `first-fit` | Place in first bin that fits |
| `best-fit` | Place in bin with least remaining space |
| `first-fit-decreasing` | Sort by size descending, then first-fit |
| `best-fit-decreasing` | Sort by size descending, then best-fit (default) |

Decreasing variants typically produce better results.

## Return Value

- `solution`: Tuple of bin assignments (item i -> bin index)
- `objective`: Number of bins used

## When to Use

Pack items into minimum number of fixed-capacity bins. Fast heuristics that work well in practice. For optimal solutions, use MILP.

**Real examples:**
- Container loading
- VM placement
- Memory allocation
- Cutting stock problems

## Quick Example

```python
from solvor import solve_bin_pack

items = [4, 8, 1, 4, 2, 1]
capacity = 10

result = solve_bin_pack(items, capacity, algorithm="best-fit-decreasing")
print(f"Bins used: {int(result.objective)}")
print(f"Assignment: {result.solution}")  # bin index per item
```

## See Also

- [solve_knapsack](solve_knapsack) - Maximize value within capacity
- [solve_milp](solve_milp) - For optimal bin packing via MILP
