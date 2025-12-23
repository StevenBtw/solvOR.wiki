# nelder_mead

**Derivative-free simplex method for local optimization.**

## At a Glance

- **Category:** [Continuous Optimization](Continuous-Optimization)
- **Problem Type:** Local optimization without gradients
- **Complexity:** O(iterations × eval_cost)
- **Guarantees:** Converges to local minimum
- **Status:** Returns `OPTIMAL` or `MAX_ITER`

## When to Use This

Perfect when you can't compute gradients but need a local optimizer. Simple and robust. Works well for low-dimensional problems (< 20 variables).

**Real examples:**
- Fitting models to data
- Optimizing simulation parameters
- Quick prototyping before implementing gradients
- Any "just find a nearby minimum" problem

## Quick Example

```python
from solvor import nelder_mead

def booth(x):
    return (x[0] + 2*x[1] - 7)**2 + (2*x[0] + x[1] - 5)**2

x0 = [0.0, 0.0]
result = nelder_mead(booth, x0)
print(f"Solution: {result.solution}")  # Close to (1, 3)
print(f"Objective: {result.objective}")  # Close to 0
```

## See Also
- [Continuous Optimization](Continuous-Optimization)
- [`powell`](powell)
