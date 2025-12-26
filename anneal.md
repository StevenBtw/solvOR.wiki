# anneal

**Simulated annealing - probabilistic hill climbing that escapes local optima.**

## Summary

- **Category:** [Metaheuristics](Metaheuristics)
- **Problem Type:** Black-box optimization
- **Complexity:** O(iterations × neighbor_cost)
- **Guarantees:** None (heuristic)
- **Status:** Returns `FEASIBLE` or `MAX_ITER`

## Signature

```python
def anneal(
    initial: T,
    objective_fn: Callable[[T], float],
    neighbors: Callable[[T], T],
    *,
    minimize: bool = True,
    temperature: float = 1000.0,
    cooling: float | CoolingSchedule = 0.9995,
    min_temp: float = 1e-8,
    max_iter: int = 100_000,
    seed: int | None = None,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

## Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `initial` | `T` | Starting solution |
| `objective_fn` | `Callable[[T], float]` | Function to minimize (or maximize) |
| `neighbors` | `Callable[[T], T]` | Returns a neighbor solution |
| `minimize` | `bool` | True to minimize, False to maximize |
| `temperature` | `float` | Starting temperature (higher = more exploration) |
| `cooling` | `float` or `CoolingSchedule` | Cooling rate or schedule function |
| `min_temp` | `float` | Stop when temperature drops below this |
| `max_iter` | `int` | Maximum iterations |
| `seed` | `int` | Random seed for reproducibility |
| `on_progress` | `ProgressCallback` | Callback for progress monitoring |
| `progress_interval` | `int` | Call progress every N iterations (0 = disabled) |

## Cooling Schedules

```python
from solvor.anneal import exponential_cooling, linear_cooling, logarithmic_cooling

# Exponential (default): temp = initial * rate^iteration
result = anneal(..., cooling=0.9995)  # shorthand for exponential
result = anneal(..., cooling=exponential_cooling(0.999))

# Linear: temp decreases linearly to min_temp
result = anneal(..., cooling=linear_cooling(min_temp=0.01))

# Logarithmic: temp = initial / (1 + c * log(1 + iter)) - slowest cooling
result = anneal(..., cooling=logarithmic_cooling(c=1.0))

# Custom: any callable (initial_temp, iteration, max_iter) -> temperature
def my_schedule(initial, iteration, max_iter):
    return initial * (1 - iteration / max_iter)
result = anneal(..., cooling=my_schedule)
```

## When to Use This

Perfect when you have an objective function and can generate neighbors, but don't know much else about the problem structure. Fast to prototype, handles many local optima well.

**Real examples:**
- TSP with custom constraints
- Layout optimization
- Parameter tuning for simulators
- Any "move pieces around" problem

## Quick Example

```python
from solvor import anneal

def objective(x):
    return sum(xi**2 for xi in x)

def neighbor(x):
    import random
    i = random.randint(0, len(x)-1)
    x_new = list(x)
    x_new[i] += random.uniform(-0.5, 0.5)
    return x_new

result = anneal([5, 5, 5], objective, neighbor, max_iter=10000)
print(result.solution)  # Close to [0, 0, 0]
```

## Tips

- **Higher temperature** = more exploration, accepts worse solutions
- **Slower cooling** = better solutions but takes longer
- **Small neighbor moves** = better search (don't teleport randomly)
- **If stuck**: try higher starting temperature or slower cooling
- **If too slow**: cool faster (lower rate)

## See Also

- [Metaheuristics](Metaheuristics)
- [tabu_search](tabu_search) - Deterministic alternative with memory
- [evolve](evolve) - Population-based alternative
