# powell

**Conjugate direction method for derivative-free optimization.**

## At a Glance

- **Category:** [Continuous Optimization](Continuous-Optimization)
- **Problem Type:** Local optimization without gradients
- **Complexity:** O(iterations × n × eval_cost)
- **Guarantees:** Converges to local minimum
- **Status:** Returns `OPTIMAL` or `MAX_ITER`

## When to Use This

Alternative to Nelder-Mead for derivative-free optimization. Uses line searches along conjugate directions. Often more efficient than Nelder-Mead for higher dimensions.

**Real examples:**
- Parameter calibration
- Simulation optimization
- When gradients are unavailable or expensive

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

## See Also
- [Continuous Optimization](Continuous-Optimization)
- [`nelder_mead`](nelder_mead)
