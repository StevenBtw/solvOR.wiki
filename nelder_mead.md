# nelder_mead

**Derivative-free simplex method for local optimization.**

## Summary

- **Category:** [Continuous Optimization](Continuous-Optimization)
- **Problem Type:** Local optimization without gradients
- **Complexity:** O(iterations x eval_cost)
- **Guarantees:** Converges to local minimum
- **Status:** Returns `OPTIMAL` or `MAX_ITER`

## When to Use This

Use Nelder-Mead when you can't compute gradients:
- **Noisy objectives** - simulation outputs, stochastic functions
- **Non-differentiable** - discontinuities, black-box functions
- **Quick prototyping** - before implementing gradients
- **Low dimensions** - works well for < 20 variables

## When NOT to Use This

- **Gradients available** → Use gradient descent, BFGS (much faster)
- **High dimensions (>20)** → Slows down, use other methods
- **Global optimization** → Use differential_evolution, random restarts
- **Discrete variables** → Use metaheuristics

## Quick Example

```python
from solvor import nelder_mead

def booth(x):
    return (x[0] + 2*x[1] - 7)**2 + (2*x[0] + x[1] - 5)**2

x0 = [0.0, 0.0]
result = nelder_mead(booth, x0)
print(f"Solution: {result.solution}")  # (1.0, 3.0)
print(f"Objective: {result.objective}")  # ~0
```

## Signature

```python
def nelder_mead(
    objective_fn: Callable[[Sequence[float]], float],
    x0: Sequence[float],
    *,
    minimize: bool = True,
    max_iter: int = 1000,
    tol: float = 1e-6,
    adaptive: bool = False,
    initial_step: float = 0.05,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `objective_fn` | `Callable` | required | Function to minimize |
| `x0` | `Sequence[float]` | required | Starting point |
| `minimize` | `bool` | `True` | If False, maximize |
| `max_iter` | `int` | `1000` | Maximum iterations |
| `tol` | `float` | `1e-6` | Convergence tolerance |
| `adaptive` | `bool` | `False` | Use adaptive parameters for higher dimensions |
| `initial_step` | `float` | `0.05` | Initial simplex size (fraction of x0 values) |

## Adaptive Mode

For higher dimensional problems (5+ variables), use `adaptive=True`:

```python
def sphere(x):
    return sum(xi**2 for xi in x)

result = nelder_mead(sphere, [1.0]*10, adaptive=True, max_iter=3000)
```

Adaptive parameters (Gao & Han, 2012) scale better with dimension.

## Initial Step

The `initial_step` controls the initial simplex size:

```python
# Default: small step (5% of x0 values)
result = nelder_mead(f, [100.0, 200.0])  # simplex spread ~5-10

# Larger step for distant optima
result = nelder_mead(f, [0.0, 0.0], initial_step=1.0)  # larger simplex
```

## How It Works

Nelder-Mead maintains a **simplex** (triangle in 2D, tetrahedron in 3D) of n+1 points:

1. **Sort** vertices by objective value (best to worst)
2. **Reflect** worst point through centroid
3. If reflection is best yet: **expand** further
4. If reflection is poor: **contract** toward centroid
5. If nothing helps: **shrink** entire simplex toward best point
6. Repeat until converged

**Why it works:** The simplex adapts its shape to "roll downhill" toward the minimum, probing the function without gradients.

## Comparison with Other Methods

| Method | Gradients | Convergence | Best For |
|--------|-----------|-------------|----------|
| `nelder_mead` | No | Slow but robust | Black-box, noisy |
| `gradient_descent` | Yes | Moderate | Smooth, gradients available |
| `bfgs` | Yes | Fast | Smooth, low dimension |
| `powell` | No | Moderate | Coordinate-aligned |

## Limitations

- **Local minima only** - no global optimization
- **Slow in high dimensions** - performance degrades > 20 vars
- **Can stall** - may not converge on ill-conditioned problems
- **No convergence guarantee** - unlike gradient methods

## See Also

- [powell](powell) - Another derivative-free method
- [differential_evolution](differential_evolution) - Global without gradients
- [bfgs](bfgs) - Fast local optimization with gradients
- [Continuous Optimization](Continuous-Optimization) - Category overview
