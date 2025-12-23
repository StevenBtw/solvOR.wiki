# bfgs

**Quasi-Newton method using inverse Hessian approximation.**

## At a Glance

- **Category:** [Continuous Optimization](Continuous-Optimization)
- **Problem Type:** Smooth optimization with gradients
- **Complexity:** O(iterations × n²) where n = dimensions
- **Guarantees:** Superlinear convergence near optimum
- **Status:** Returns `OPTIMAL` or `MAX_ITER`

## When to Use This

The go-to method when you have gradients. Faster than gradient descent, doesn't need the actual Hessian. Works well for medium-sized smooth problems.

**Real examples:**
- Machine learning training
- Maximum likelihood estimation
- Curve fitting with derivatives
- Any smooth optimization with gradients available

## Quick Example

```python
from solvor import bfgs

def f(x):
    return (1 - x[0])**2 + 100 * (x[1] - x[0]**2)**2

def grad(x):
    dx0 = -2*(1 - x[0]) - 400*x[0]*(x[1] - x[0]**2)
    dx1 = 200*(x[1] - x[0]**2)
    return [dx0, dx1]

x0 = [0.0, 0.0]
result = bfgs(grad, x0, objective_fn=f)
print(f"Solution: {result.solution}")  # Close to (1, 1)
```

## See Also
- [Continuous Optimization](Continuous-Optimization)
- [`adam`](adam)
- [`gradient_descent`](gradient_descent)
