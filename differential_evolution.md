# differential_evolution

**Population-based global optimizer using mutation, crossover, and selection.**

## Summary

- **Category:** [Metaheuristics](Metaheuristics)
- **Problem Type:** Continuous global optimization
- **Complexity:** O(generations × population × eval_cost)
- **Guarantees:** None (heuristic)
- **Status:** Returns `OPTIMAL` (converged) or `MAX_ITER`

## Signature

```python
def differential_evolution(
    objective_fn: Callable[[Sequence[float]], float],
    bounds: Sequence[tuple[float, float]],
    *,
    minimize: bool = True,
    population_size: int = 15,
    mutation: float = 0.8,
    crossover: float = 0.7,
    strategy: str = "rand/1",
    max_iter: int = 1000,
    tol: float = 1e-8,
    seed: int | None = None,
    initial_population: Sequence[Sequence[float]] | None = None,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

## Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `objective_fn` | `Callable` | Function to minimize (receives list of floats) |
| `bounds` | `Sequence[tuple]` | Min/max bounds for each dimension |
| `minimize` | `bool` | True to minimize, False to maximize |
| `population_size` | `int` | Number of candidate solutions |
| `mutation` | `float` | Mutation scale factor (0.5-1.0 typical) |
| `crossover` | `float` | Crossover probability (0.7-0.9 typical) |
| `strategy` | `str` | Mutation strategy (see below) |
| `max_iter` | `int` | Maximum generations |
| `tol` | `float` | Convergence tolerance |
| `seed` | `int` | Random seed for reproducibility |
| `initial_population` | `Sequence` | Warm start from previous solutions |

## Strategies

| Strategy | Description |
| -------- | ----------- |
| `rand/1` | Random base vector, 1 difference (default, good exploration) |
| `best/1` | Best vector as base, 1 difference (faster on unimodal) |
| `rand/2` | Random base, 2 differences (more diversity) |
| `best/2` | Best base, 2 differences |

## When to Use

Great for global optimization when you don't have gradients. Handles multimodal landscapes well.

**Real examples:**
- Hyperparameter tuning
- Calibrating simulation parameters
- Engineering design optimization
- Any "find best parameters" problem

## Quick Example

```python
from solvor import differential_evolution

def rosenbrock(x):
    return (1 - x[0])**2 + 100 * (x[1] - x[0]**2)**2

bounds = [(-5, 5), (-5, 5)]
result = differential_evolution(rosenbrock, bounds, seed=42)
print(result.solution)  # Close to (1, 1)
```

## Warm Starting

Use previous solutions to seed the search:

```python
# Run 1
result1 = differential_evolution(f, bounds, max_iter=100)

# Run 2 - warm start from previous best
result2 = differential_evolution(
    f, bounds,
    initial_population=[result1.solution],
    max_iter=100
)
```

## See Also

- [Metaheuristics](Metaheuristics) - Parent category
- [particle_swarm](particle_swarm) - Another population-based optimizer
- [evolve](evolve) - Genetic algorithm for discrete problems
