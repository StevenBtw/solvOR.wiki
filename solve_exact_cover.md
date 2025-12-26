# solve_exact_cover

**Dancing Links (DLX), Knuth's Algorithm X for exact cover.**

## Summary

- **Category:** [Exact Cover](Exact-Cover)
- **Problem Type:** Exact cover satisfaction
- **Complexity:** Exponential (very fast in practice)
- **Guarantees:** Finds all solutions or proves none exist
- **Status:** Returns `OPTIMAL`, `INFEASIBLE`, or `MAX_ITER`

## Signature

```python
def solve_exact_cover(
    matrix: Sequence[Sequence[int]],
    *,
    columns: Sequence | None = None,
    secondary: Sequence | None = None,
    find_all: bool = False,
    max_solutions: int | None = None,
    max_iter: int = 10_000_000,
) -> Result
```

## Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `matrix` | `Sequence[Sequence[int]]` | Binary matrix (1 = covers, 0 = doesn't) |
| `columns` | `Sequence` | Optional column names for debugging |
| `secondary` | `Sequence` | Column names that are optional (covered at most once, not required) |
| `find_all` | `bool` | Find all solutions instead of just one |
| `max_solutions` | `int` | Stop after finding this many solutions |
| `max_iter` | `int` | Maximum iterations |

## Return Value

- **Single solution**: `solution` is a tuple of row indices
- **All solutions**: `solution` is a list of tuples (when `find_all=True`)
- **objective**: Number of rows in solution (or count of solutions)

## Quick Example

```python
from solvor import solve_exact_cover

# Cover columns using rows (each column exactly once)
matrix = [
    [1, 0, 0, 1, 0, 0, 1],
    [1, 0, 0, 1, 0, 0, 0],
    [0, 0, 0, 1, 1, 0, 1],
    [0, 0, 1, 0, 1, 1, 0],
    [0, 1, 1, 0, 0, 1, 1],
    [0, 1, 0, 0, 0, 0, 1],
]

result = solve_exact_cover(matrix)
print(result.solution)  # (1, 3, 5) - rows that cover all columns exactly once
```

## Finding All Solutions

```python
# Find all valid covers
result = solve_exact_cover(matrix, find_all=True)
print(f"Found {len(result.solution)} solutions")

# Limit number of solutions
result = solve_exact_cover(matrix, find_all=True, max_solutions=10)
```

## When to Use

Perfect for problems with "cover exactly once" structure:

**Real examples:**
- **Sudoku**: Each cell/row/column/box constraint satisfied exactly once
- **Pentomino tiling**: Each piece used exactly once, each cell covered once
- **N-Queens**: Each row/column covered exactly once
- **Scheduling**: Each task assigned exactly once

## Secondary Columns (Optional Constraints)

Some problems have constraints that are optional - they can be satisfied at most once, but don't have to be satisfied at all. Use the `secondary` parameter for these.

```python
# N-Queens with diagonal constraints (diagonals are optional)
columns = ['R0', 'R1', 'C0', 'C1', 'D0', 'D1', 'D2', 'A0', 'A1', 'A2']
secondary = ['D0', 'D1', 'D2', 'A0', 'A1', 'A2']  # Diagonals are optional

result = solve_exact_cover(matrix, columns=columns, secondary=secondary)
```

Primary columns (rows, columns in N-Queens) must be covered exactly once. Secondary columns (diagonals) can be covered at most once, but empty diagonals are fine.

## How It Works

Algorithm X with "Dancing Links" data structure:
1. Build doubly-linked matrix of 1s
2. Pick column with fewest 1s (minimum remaining values)
3. For each row covering that column, recursively solve remaining columns
4. Use "cover/uncover" operations that can be undone in O(1)

The key insight: covering/uncovering is just pointer manipulation, no copying.

## See Also

- [Exact Cover](Exact-Cover) - Category overview
- [Cookbook: Sudoku](Cookbook-Sudoku) - Sudoku as exact cover
- [Model (CP-SAT)](Model-(CP-SAT)) - Alternative for constraint satisfaction
