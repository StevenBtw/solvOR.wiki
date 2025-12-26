# tabu_search

**Local search with memory to escape cycles.**

## At a Glance

- **Category:** [Metaheuristics](Metaheuristics)
- **Problem Type:** Combinatorial/discrete optimization
- **Complexity:** O(iterations x neighborhood_size x eval_cost)
- **Guarantees:** None (heuristic)
- **Status:** Returns `FEASIBLE`

## When to Use

- **Combinatorial optimization** - TSP, scheduling, routing
- **Want reproducibility** - deterministic (unlike simulated annealing)
- **Escape local optima** - tabu list prevents cycling
- **Need control** - tune cooldown/tenure explicitly

## When NOT to Use

- **Continuous optimization** - use gradient methods or PSO
- **Very large neighborhoods** - evaluating all neighbors expensive
- **Need global optimum guarantee** - this is a heuristic
- **Simple landscape** - local search without tabu may suffice

## Quick Example

```python
from solvor import tabu_search

def objective(perm):
    return sum(abs(perm[i] - perm[i+1]) for i in range(len(perm)-1))

def neighbors(perm):
    for i in range(len(perm)):
        for j in range(i+1, len(perm)):
            new = perm[:]
            new[i], new[j] = new[j], new[i]
            yield (i, j), new  # (move, solution)

x0 = [3, 1, 4, 1, 5, 9, 2, 6]
result = tabu_search(x0, objective, neighbors)
```

## Signature

```python
def tabu_search[T, M](
    initial: T,
    objective_fn: Callable[[T], float],
    neighbors: Callable[[T], Sequence[tuple[M, T]]],
    *,
    minimize: bool = True,
    cooldown: int = 10,
    max_iter: int = 1000,
    max_no_improve: int = 100,
    seed: int | None = None,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `initial` | `T` | required | Starting solution |
| `objective_fn` | `Callable[[T], float]` | required | Evaluates solution quality |
| `neighbors` | `Callable[[T], Sequence[tuple[M, T]]]` | required | Returns (move, solution) pairs |
| `minimize` | `bool` | `True` | False to maximize |
| `cooldown` | `int` | `10` | Tabu tenure (how long moves stay forbidden) |
| `max_iter` | `int` | `1000` | Maximum iterations |
| `max_no_improve` | `int` | `100` | Stop after this many non-improving iterations |
| `seed` | `int` | `None` | Random seed for tie-breaking |
| `on_progress` | `ProgressCallback` | `None` | Progress callback |
| `progress_interval` | `int` | `0` | Iterations between callbacks |

## Neighbor Function

Unlike simulated annealing, tabu search needs **moves** to track what's forbidden:

```python
def neighbors(solution):
    """Return list of (move, new_solution) pairs."""
    results = []
    for i in range(len(solution)):
        for j in range(i+1, len(solution)):
            new = solution[:]
            new[i], new[j] = new[j], new[i]
            results.append(((i, j), new))  # Move is hashable tuple
    return results
```

## Built-in TSP Solver

```python
from solvor import solve_tsp

distances = [
    [0, 10, 15, 20],
    [10, 0, 35, 25],
    [15, 35, 0, 30],
    [20, 25, 30, 0],
]

result = solve_tsp(distances)
print(result.solution)   # Tour as city indices
print(result.objective)  # Total tour length
```

## How It Works

1. **Generate** all neighbors with their moves
2. **Select** best non-tabu neighbor (aspiration: accept tabu if improves best)
3. **Update** current solution
4. **Add move** to tabu list
5. **Remove** oldest move when cooldown exceeded
6. **Repeat** until max_iter or max_no_improve

## Cooldown Tuning

| Cooldown | Effect |
|----------|--------|
| Too short | May cycle back to recent solutions |
| Too long | Limits exploration, may miss good moves |
| sqrt(n) | Common heuristic for n-element problems |

## See Also

- [anneal](anneal) - Probabilistic alternative
- [genetic](genetic) - Population-based search
- [lns](lns) - Large neighborhood search
