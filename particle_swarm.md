# particle_swarm

**Swarm intelligence optimizer inspired by bird flocking behavior.**

## At a Glance

- **Category:** [Metaheuristics](Metaheuristics)
- **Problem Type:** Continuous global optimization
- **Complexity:** O(iterations x particles x eval_cost)
- **Guarantees:** None (heuristic)
- **Status:** Returns `FEASIBLE`

## When to Use

- **Continuous optimization without gradients** - black-box functions
- **Multi-modal landscapes** - multiple local optima
- **Parameter tuning** - hyperparameter optimization
- **Medium-dimensional problems** - 10-50 dimensions typically

## When NOT to Use

- **Discrete/combinatorial** - use genetic, tabu, or constraint solvers
- **High precision needed** - follow with local optimizer (BFGS, Nelder-Mead)
- **Highly constrained** - particles don't respect constraints naturally
- **Very high dimensional** - curse of dimensionality hurts swarm methods

## Quick Example

```python
from solvor import particle_swarm

def sphere(x):
    return sum(xi**2 for xi in x)

bounds = [(-5, 5), (-5, 5)]
result = particle_swarm(sphere, bounds, seed=42)
print(f"Solution: {result.solution}")  # Close to (0, 0)
print(f"Objective: {result.objective}")  # Close to 0
```

## Signature

```python
def particle_swarm(
    objective_fn: Callable[[Sequence[float]], float],
    bounds: Sequence[tuple[float, float]],
    *,
    minimize: bool = True,
    n_particles: int = 30,
    max_iter: int = 1000,
    inertia: float = 0.7,
    inertia_decay: float | None = None,
    cognitive: float = 1.5,
    social: float = 1.5,
    v_max: float | None = None,
    seed: int | None = None,
    initial_positions: Sequence[Sequence[float]] | None = None,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `objective_fn` | `Callable` | required | Function to minimize/maximize |
| `bounds` | `Sequence[tuple]` | required | (min, max) for each dimension |
| `minimize` | `bool` | `True` | False to maximize |
| `n_particles` | `int` | `30` | Number of particles in swarm |
| `max_iter` | `int` | `1000` | Maximum iterations |
| `inertia` | `float` | `0.7` | Velocity decay (momentum) |
| `inertia_decay` | `float` | `None` | If set, linearly decay inertia to this value |
| `cognitive` | `float` | `1.5` | Pull toward personal best |
| `social` | `float` | `1.5` | Pull toward global best |
| `v_max` | `float` | `None` | Max velocity per dimension (default: 20% of range) |
| `seed` | `int` | `None` | Random seed for reproducibility |
| `initial_positions` | `Sequence` | `None` | Starting positions (warm start) |
| `on_progress` | `ProgressCallback` | `None` | Called every progress_interval |
| `progress_interval` | `int` | `0` | Iterations between callbacks |

## Velocity Update

Each particle's velocity is updated as:

```
v_new = inertia * v_old + cognitive * r1 * (p_best - x) + social * r2 * (g_best - x)
```

Where:
- `v_old` = current velocity
- `p_best` = particle's personal best position
- `g_best` = global best position (swarm's best)
- `r1, r2` = random factors [0, 1]

## Parameter Tuning

| Scenario | Inertia | Cognitive | Social |
|----------|---------|-----------|--------|
| **Exploration** (multimodal) | 0.9 | 2.0 | 1.0 |
| **Exploitation** (unimodal) | 0.4 | 1.0 | 2.0 |
| **Balanced** (default) | 0.7 | 1.5 | 1.5 |

## Velocity Clamping & Inertia Decay

```python
# Velocity clamping prevents particles from flying too fast
result = particle_swarm(fn, bounds, v_max=1.0)

# Inertia decay: start exploratory, end exploitative
result = particle_swarm(fn, bounds, inertia=0.9, inertia_decay=0.4)
```

- **`v_max`**: Limits velocity per dimension. Prevents particles from overshooting. Default is 20% of the dimension range.
- **`inertia_decay`**: Linearly decays inertia from `inertia` to `inertia_decay` over iterations. High initial inertia explores, low final inertia exploits.

## Warm Starting

```python
# Continue from previous solution
result = particle_swarm(fn, bounds, initial_positions=[prev.solution])

# Or provide multiple starting points
seeds = [[0.1, 0.1], [4.0, -3.0], [-2.0, 2.0]]
result = particle_swarm(fn, bounds, initial_positions=seeds)
```

## See Also

- [differential_evolution](differential_evolution) - Often better for difficult multimodal
- [nelder_mead](nelder_mead) - Derivative-free local optimizer
- [anneal](anneal) - Single-trajectory metaheuristic
- [genetic](genetic) - Population-based with crossover/mutation
