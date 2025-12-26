# momentum

**Gradient descent with velocity, smooths oscillations in narrow valleys.**

See [gradient_descent](gradient_descent) for full documentation of all gradient methods.

## Quick Example

```python
from solvor import momentum

def grad(x):
    return [2*x[0], 2*x[1]]

result = momentum(grad, x0=[5, 5], lr=0.01, beta=0.9)
print(result.solution)  # Close to [0, 0]
```

## Signature

```python
def momentum(
    grad_fn: Callable[[Sequence[float]], Sequence[float]],
    x0: Sequence[float],
    *,
    minimize: bool = True,
    lr: float = 0.01,
    beta: float = 0.9,
    max_iter: int = 1000,
    tol: float = 1e-6,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

## See Also

- [gradient_descent](gradient_descent) - Full documentation for all gradient methods
- [adam](adam) - Recommended default (momentum + RMSprop)
- [Continuous Optimization](Continuous-Optimization) - Category overview
