# Gradient Descent Methods

**Follow the gradient downhill. Four variants: vanilla, momentum, RMSprop, Adam.**

## Summary

- **Category:** [Continuous Optimization](Continuous-Optimization)
- **Problem Type:** Smooth differentiable functions
- **Complexity:** O(iterations x gradient_cost)
- **Guarantees:** Converges to local minimum (not global)
- **Status:** Returns `OPTIMAL` (converged) or `MAX_ITER`

## When to Use This

Use gradient methods when:
- Your objective is **differentiable** and you can compute gradients
- You want to **refine** solutions from other methods (anneal, genetic, etc.)
- You need a **simple, interpretable** optimizer

**Warning:** Gradient descent finds local minima, not global ones. Starting point matters!

## When NOT to Use This

- **Non-differentiable functions** → Use metaheuristics
- **Discrete problems** → Use CP/SAT, MILP
- **No gradient access** → Use Nelder-Mead, differential evolution
- **Need global optimum** → Use global methods first, then refine with gradient

## The Four Variants

| Method | Description | Best For |
|--------|-------------|----------|
| `gradient_descent` | Vanilla, follows gradient | Simple problems, debugging |
| `momentum` | Adds velocity, smooths oscillations | Narrow valleys, faster convergence |
| `rmsprop` | Adapts learning rate per dimension | Different scales per dimension |
| `adam` | Momentum + RMSprop combined | **Default choice**, works almost everywhere |

## Quick Examples

```python
from solvor import gradient_descent, momentum, rmsprop, adam

def grad(x):
    return [2*x[0], 2*x[1]]  # Gradient of x^2 + y^2

x0 = [5.0, 5.0]

# Vanilla
result = gradient_descent(grad, x0, lr=0.1)

# With momentum
result = momentum(grad, x0, lr=0.01, beta=0.9)

# RMSprop (adaptive)
result = rmsprop(grad, x0, lr=0.01)

# Adam (recommended default)
result = adam(grad, x0, lr=0.1)
```

## Signatures

### gradient_descent

```python
def gradient_descent(
    grad_fn: Callable[[Sequence[float]], Sequence[float]],
    x0: Sequence[float],
    *,
    minimize: bool = True,
    lr: float = 0.01,
    max_iter: int = 1000,
    tol: float = 1e-6,
    line_search: bool = False,
    objective_fn: Callable[[Sequence[float]], float] | None = None,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

### momentum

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

### rmsprop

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

### adam

```python
def adam(
    grad_fn: Callable[[Sequence[float]], Sequence[float]],
    x0: Sequence[float],
    *,
    minimize: bool = True,
    lr: float = 0.001,
    beta1: float = 0.9,
    beta2: float = 0.999,
    eps: float = 1e-8,
    max_iter: int = 1000,
    tol: float = 1e-6,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

## Parameters

### Common Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `grad_fn` | `Callable` | required | Returns gradient at point x |
| `x0` | `Sequence[float]` | required | Starting point |
| `minimize` | `bool` | `True` | If False, maximize instead |
| `lr` | `float` | varies | Learning rate (step size) |
| `max_iter` | `int` | `1000` | Maximum iterations |
| `tol` | `float` | `1e-6` | Stop when gradient norm < tol |

### Variant-Specific Parameters

| Parameter | Variant | Default | Description |
|-----------|---------|---------|-------------|
| `beta` | momentum | `0.9` | Momentum coefficient |
| `decay` | rmsprop | `0.9` | RMS decay rate |
| `beta1` | adam | `0.9` | First moment decay |
| `beta2` | adam | `0.999` | Second moment decay |
| `eps` | rmsprop, adam | `1e-8` | Numerical stability |
| `line_search` | gradient_descent | `False` | Armijo line search |
| `objective_fn` | gradient_descent | `None` | Required if line_search=True |

## Line Search

Gradient descent supports Armijo line search to automatically find a good step size:

```python
def objective(x):
    return x[0]**2 + x[1]**2

def grad(x):
    return [2*x[0], 2*x[1]]

result = gradient_descent(
    grad, [5.0, 5.0],
    line_search=True,
    objective_fn=objective
)
```

Line search requires both the gradient function and the objective function.

## Choosing Learning Rate

| Problem | Vanilla | Momentum | RMSprop | Adam |
|---------|---------|----------|---------|------|
| Start | 0.01 | 0.01 | 0.01 | 0.001 |
| If diverging | Reduce by 10x | Reduce by 10x | Reduce by 10x | Reduce by 10x |
| If too slow | Increase by 2x | Increase by 2x | Increase by 2x | Increase by 2x |

**Tip:** Adam's default lr=0.001 works well for most problems. Start there.

## Which Variant to Use

```
Need simple, interpretable → gradient_descent
                          ↓
Narrow valleys, oscillation → momentum
                            ↓
Different scales per dimension → rmsprop
                                ↓
General purpose → adam (DEFAULT)
```

**Rule of thumb:** Start with `adam`. Only use others if you have a specific reason.

## Refining Solutions

Gradient descent is great for polishing solutions from other methods:

```python
from solvor import anneal, adam

# Explore globally with simulated annealing
rough = anneal(objective, neighbor, x0)

# Refine with gradient descent
def grad(x):
    # Numerical gradient or analytical
    ...

polished = adam(grad, rough.solution)
```

## See Also

- [bfgs](bfgs) - Quasi-Newton methods (faster convergence, more memory)
- [nelder_mead](nelder_mead) - Derivative-free optimization
- [differential_evolution](differential_evolution) - Global optimization without gradients
- [Continuous Optimization](Continuous-Optimization) - Category overview
