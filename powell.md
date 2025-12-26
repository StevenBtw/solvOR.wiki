# powell

**Conjugate direction method for derivative-free optimization.**

## At a Glance

- **Category:** [Continuous Optimization](Continuous-Optimization)
- **Problem Type:** Local optimization without gradients
- **Complexity:** O(iterations x n x eval_cost)
- **Guarantees:** Converges to local minimum
- **Status:** Returns `OPTIMAL` or `MAX_ITER`

## When to Use

- **Derivative-free smooth optimization** - black-box with smooth landscape
- **Higher dimensional than Nelder-Mead** - better scaling with dimensions
- **Quadratic-ish objectives** - excellent on nearly quadratic functions
- **Parameter calibration** - simulation optimization

## When NOT to Use

- **Noisy functions** - try Nelder-Mead which is more robust to noise
- **Non-smooth objectives** - line search assumes smoothness
- **Very high dimensions** - O(n) line searches per iteration
- **Global optimization** - this is a local optimizer

## Quick Example

```python
from solvor import powell

def rosenbrock(x):
    return (1 - x[0])**2 + 100 * (x[1] - x[0]**2)**2

x0 = [0.0, 0.0]
result = powell(rosenbrock, x0)
print(f"Solution: {result.solution}")  # Close to (1, 1)
print(f"Objective: {result.objective}")  # Close to 0
```

## Signature

```python
def powell(
    objective_fn: Callable[[Sequence[float]], float],
    x0: Sequence[float],
    *,
    minimize: bool = True,
    bounds: Sequence[tuple[float, float]] | None = None,
    max_iter: int = 1000,
    tol: float = 1e-6,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `objective_fn` | `Callable` | required | Function to minimize/maximize |
| `x0` | `Sequence[float]` | required | Initial guess |
| `minimize` | `bool` | `True` | False to maximize |
| `bounds` | `Sequence[tuple]` | `None` | (min, max) for each dimension |
| `max_iter` | `int` | `1000` | Maximum iterations (each = n line searches) |
| `tol` | `float` | `1e-6` | Convergence tolerance on f change |
| `on_progress` | `ProgressCallback` | `None` | Called every progress_interval |
| `progress_interval` | `int` | `0` | Iterations between callbacks |

## How It Works

1. **Initialize** with coordinate axis directions
2. **Line search** along each direction sequentially
3. **Track** direction with largest decrease
4. **Compute** overall displacement from iteration start
5. **Replace** max-decrease direction with normalized displacement
6. **Extra line search** along new direction
7. **Repeat** until convergence or max_iter

Over iterations, directions become conjugate (orthogonal in Hessian metric), giving quadratic convergence on quadratic functions.

## Powell vs Nelder-Mead

| Aspect | Powell | Nelder-Mead |
|--------|--------|-------------|
| **Strategy** | Line searches along directions | Simplex operations |
| **Smoothness** | Requires smooth objective | Handles some noise |
| **Dimensions** | Better for n > 5 | Better for n <= 5 |
| **Convergence** | Faster on smooth quadratics | More robust |
| **Evaluations** | More per iteration | Fewer per iteration |

## See Also

- [nelder_mead](nelder_mead) - Alternative derivative-free local optimizer
- [bfgs](bfgs) - When gradients are available
- [particle_swarm](particle_swarm) - For global search
