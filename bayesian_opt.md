# bayesian_opt

**Bayesian optimization for expensive function evaluations.**

## Summary

- **Category:** [Metaheuristics](Metaheuristics)
- **Problem Type:** Expensive black-box optimization
- **Complexity:** O(iterations × dimensions²)
- **Guarantees:** None (sample-efficient)
- **Status:** Returns `FEASIBLE` or `MAX_ITER`

## Signature

```python
def bayesian_opt(
    objective_fn: Callable[[Sequence[float]], float],
    bounds: Sequence[tuple[float, float]],
    *,
    minimize: bool = True,
    max_iter: int = 50,
    n_initial: int = 5,
    acquisition: str = "ei",
    kappa: float = 2.0,
    acq_restarts: int = 6,
    seed: int | None = None,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

## Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `objective_fn` | `Callable` | Function to optimize (receives list of floats) |
| `bounds` | `Sequence[tuple[float, float]]` | Min/max bounds for each dimension |
| `minimize` | `bool` | True to minimize, False to maximize |
| `max_iter` | `int` | Total evaluations (including initial samples) |
| `n_initial` | `int` | Random samples before Bayesian optimization starts |
| `acquisition` | `str` | `"ei"` (Expected Improvement) or `"ucb"` (Upper Confidence Bound) |
| `kappa` | `float` | UCB exploration parameter (only used with `acquisition="ucb"`) |
| `acq_restarts` | `int` | Random restarts for acquisition optimization |
| `seed` | `int` | Random seed for reproducibility |
| `on_progress` | `ProgressCallback` | Called every `progress_interval` iterations |
| `progress_interval` | `int` | Iterations between progress callbacks |

## When to Use This

Use when each evaluation costs real time or money: 10-100 evaluations total.

**Perfect for:**
- Hyperparameter tuning (ML models)
- A/B testing optimization
- Simulation optimization
- Any expensive black-box function

**Limitations:**
- Struggles with high dimensions (>15-20)
- Overhead not worth it for cheap functions (use anneal instead)
- Continuous parameters only (discrete needs encoding)

## Quick Example

```python
from solvor import bayesian_opt

def expensive_objective(x):
    # Imagine this takes 10 seconds per evaluation
    return (x[0] - 2) ** 2 + (x[1] + 1) ** 2

result = bayesian_opt(
    expensive_objective,
    bounds=[(-5, 5), (-5, 5)],
    max_iter=30,
)
print(result.solution)  # Close to [2, -1] with only 30 evaluations
```

## How It Works

1. **Initial random sampling**: Evaluates `n_initial` random points
2. **Builds surrogate model**: Fits a Gaussian Process (using Cholesky decomposition) to observed (x, y) pairs
3. **Acquisition function**: Uses Expected Improvement (EI) or Upper Confidence Bound (UCB) to decide where to sample next
4. **Multi-start optimization**: Optimizes acquisition function with multiple Nelder-Mead restarts to find the best next point
5. **Iterates**: Samples the most promising point, updates model, repeats

The surrogate model "remembers" previous evaluations and predicts where good solutions might be, avoiding wasted evaluations in bad regions.

### Acquisition Functions

- **EI (Expected Improvement)**: Balances exploitation (points with good predicted values) and exploration (points with high uncertainty). Default choice.
- **UCB (Upper Confidence Bound)**: `mu(x) + kappa * sigma(x)`. Higher `kappa` = more exploration.

## See Also

- [Metaheuristics](Metaheuristics) - Parent category
- [anneal](anneal) - For cheap evaluations (many iterations)
- [Continuous Optimization](Continuous-Optimization) - Gradient-based alternatives
