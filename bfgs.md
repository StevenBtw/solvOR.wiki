# bfgs & lbfgs

**Quasi-Newton methods using inverse Hessian approximation.**

## Summary

- **Category:** [Continuous Optimization](Continuous-Optimization)
- **Problem Type:** Smooth optimization with gradients
- **Complexity:** BFGS: O(n²), L-BFGS: O(mn) where m = memory size
- **Guarantees:** Superlinear convergence near optimum
- **Status:** Returns `OPTIMAL` or `MAX_ITER`

## Signatures

```python
def bfgs(
    grad_fn: Callable[[Sequence[float]], Sequence[float]],
    x0: Sequence[float],
    *,
    minimize: bool = True,
    objective_fn: Callable[[Sequence[float]], float] | None = None,
    max_iter: int = 1000,
    tol: float = 1e-6,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result

def lbfgs(
    grad_fn: Callable[[Sequence[float]], Sequence[float]],
    x0: Sequence[float],
    *,
    minimize: bool = True,
    objective_fn: Callable[[Sequence[float]], float] | None = None,
    m: int = 10,  # memory size
    max_iter: int = 1000,
    tol: float = 1e-6,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

## Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `grad_fn` | `Callable` | Function computing gradient at a point |
| `x0` | `Sequence[float]` | Initial guess |
| `minimize` | `bool` | True to minimize, False to maximize |
| `objective_fn` | `Callable` | Optional objective (enables line search) |
| `m` | `int` | L-BFGS only: number of correction pairs to store |
| `max_iter` | `int` | Maximum iterations |
| `tol` | `float` | Convergence tolerance on gradient norm |

## BFGS vs L-BFGS

| Variant | Memory | Best For |
| ------- | ------ | -------- |
| `bfgs` | O(n²) | Small to medium problems (< 1000 dims) |
| `lbfgs` | O(mn) | Large problems (1000+ dims) |

L-BFGS stores only the last `m` gradient differences instead of the full inverse Hessian, making it suitable for high-dimensional problems.

## When to Use

The go-to method when you have gradients. Faster than gradient descent, doesn't need the actual Hessian.

**Real examples:**
- Machine learning training
- Maximum likelihood estimation
- Curve fitting with derivatives
- Any smooth optimization with gradients available

## Quick Example

```python
from solvor import bfgs, lbfgs

def f(x):
    return (1 - x[0])**2 + 100 * (x[1] - x[0]**2)**2

def grad(x):
    dx0 = -2*(1 - x[0]) - 400*x[0]*(x[1] - x[0]**2)
    dx1 = 200*(x[1] - x[0]**2)
    return [dx0, dx1]

# BFGS
result = bfgs(grad, [0.0, 0.0], objective_fn=f)
print(result.solution)  # Close to (1, 1)

# L-BFGS for large problems
result = lbfgs(grad, [0.0, 0.0], objective_fn=f, m=20)
```

## Tips

- **Provide `objective_fn`** for line search (better convergence)
- **L-BFGS `m` parameter**: 10-20 is usually sufficient
- **If not converging**: check gradient implementation, try larger `max_iter`

## See Also

- [Continuous Optimization](Continuous-Optimization) - Parent category
- [adam](adam) - Adaptive gradient method for ML
- [gradient_descent](gradient_descent) - Simpler first-order method
- [nelder_mead](nelder_mead) - Derivative-free alternative
