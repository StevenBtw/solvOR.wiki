# rmsprop

**Adaptive learning rate per parameter using RMS of gradients.**

See [gradient_descent](gradient_descent) for full documentation of all gradient methods.

## Quick Example

```python
from solvor import rmsprop

def grad(x):
    return [2*x[0], 2*x[1]]

result = rmsprop(grad, x0=[5, 5], lr=0.01)
print(result.solution)  # Close to [0, 0]
```

## Signature

```python
def rmsprop(
    grad_fn: Callable[[Sequence[float]], Sequence[float]],
    x0: Sequence[float],
    *,
    minimize: bool = True,
    lr: float = 0.01,
    decay: float = 0.9,
    eps: float = 1e-8,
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
