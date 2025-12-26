# adam

**Adam optimizer - momentum + RMSprop combined, the default choice for gradient-based optimization.**

## Summary

- **Category:** [Continuous Optimization](Continuous-Optimization)
- **Problem Type:** Smooth differentiable functions
- **Complexity:** O(iterations x gradient_cost)
- **Guarantees:** Converges to local minimum
- **Status:** Returns `OPTIMAL` (converged) or `MAX_ITER`

## When to Use This

Use Adam when:
- Your objective is **differentiable** and you can compute gradients
- You want a **robust default** that works across many problem types
- Different parameters have **different scales** (Adam adapts per-dimension)
- You're doing **machine learning** training (it's the standard)

**Rule of thumb:** When in doubt, start with Adam. Only switch to other methods if you have a specific reason.

## When NOT to Use This

- **Non-differentiable functions** → Use `nelder_mead`, `differential_evolution`
- **Discrete/integer problems** → Use CP/SAT, MILP
- **Need global optimum** → Use global methods first (`anneal`, `evolve`), then refine with Adam
- **Very simple convex problem** → Vanilla `gradient_descent` may be faster
- **Second-order convergence needed** → Use `bfgs` or `lbfgs`

## Quick Example

```python
from solvor import adam

def grad(x):
    return [2*x[0], 2*x[1]]  # Gradient of x^2 + y^2

result = adam(grad, x0=[5.0, 5.0], lr=0.1)
print(result.solution)  # Close to [0.0, 0.0]
print(result.objective)  # Gradient norm at convergence
```

## Signature

```python
def adam(
    grad_fn: Callable[[Sequence[float]], Sequence[float]],
    x0: Sequence[float],
    *,
    minimize: bool = True,
    lr: float = 0.001,
    lr_schedule: str = "constant",
    warmup_steps: int = 0,
    decay_rate: float = 0.1,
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

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `grad_fn` | `Callable` | required | Returns gradient at point x |
| `x0` | `Sequence[float]` | required | Starting point |
| `minimize` | `bool` | `True` | If False, maximize instead |
| `lr` | `float` | `0.001` | Learning rate (step size) |
| `lr_schedule` | `str` | `"constant"` | Schedule: `"constant"`, `"step"`, `"cosine"`, `"warmup"` |
| `warmup_steps` | `int` | `0` | Linear warmup steps (used with `"warmup"` schedule) |
| `decay_rate` | `float` | `0.1` | LR multiplier at end (used with `"step"` schedule) |
| `beta1` | `float` | `0.9` | First moment decay (momentum term) |
| `beta2` | `float` | `0.999` | Second moment decay (RMSprop term) |
| `eps` | `float` | `1e-8` | Numerical stability constant |
| `max_iter` | `int` | `1000` | Maximum iterations |
| `tol` | `float` | `1e-6` | Stop when gradient norm < tol |

## How Adam Works

Adam combines two ideas:

1. **Momentum** (`beta1`): Keeps a running average of past gradients, smoothing out oscillations
2. **RMSprop** (`beta2`): Keeps a running average of squared gradients, adapting step size per dimension

```
m = beta1 * m + (1 - beta1) * gradient       # First moment (momentum)
v = beta2 * v + (1 - beta2) * gradient^2     # Second moment (RMSprop)

m_hat = m / (1 - beta1^t)                    # Bias correction
v_hat = v / (1 - beta2^t)                    # Bias correction

x = x - lr * m_hat / (sqrt(v_hat) + eps)     # Update
```

The bias correction is important in early iterations when `m` and `v` are still warming up.

## Choosing Parameters

| Parameter | Too Low | Too High | Default works when... |
|-----------|---------|----------|----------------------|
| `lr` | Slow convergence | Divergence, oscillation | Most problems |
| `beta1` | Noisy updates | Slow response to gradient changes | Smooth landscapes |
| `beta2` | Unstable learning rates | Very slow adaptation | Most problems |

**Typical tuning:**
- Start with defaults: `lr=0.001`, `beta1=0.9`, `beta2=0.999`
- If diverging: reduce `lr` by 10x
- If too slow: increase `lr` by 2-5x
- Rarely need to tune `beta1`, `beta2`

## Learning Rate Schedules

| Schedule | Description |
|----------|-------------|
| `"constant"` | Fixed learning rate (default) |
| `"step"` | Linear decay from `lr` to `lr * decay_rate` |
| `"cosine"` | Cosine annealing to near-zero |
| `"warmup"` | Linear warmup for `warmup_steps`, then constant |

```python
# Cosine annealing for smooth convergence
result = adam(grad, x0, lr=0.01, lr_schedule="cosine", max_iter=1000)

# Warmup for stability in early training
result = adam(grad, x0, lr=0.001, lr_schedule="warmup", warmup_steps=100)
```

## Refining Solutions

Adam is excellent for polishing rough solutions from global methods:

```python
from solvor import anneal, adam

# Explore globally with simulated annealing
rough = anneal(initial, objective_fn, neighbor_fn)

# Refine with Adam (if you have gradients)
def grad(x):
    # Analytical or numerical gradient
    h = 1e-7
    return [(objective_fn([x[0]+h, x[1]]) - objective_fn([x[0]-h, x[1]])) / (2*h),
            (objective_fn([x[0], x[1]+h]) - objective_fn([x[0], x[1]-h])) / (2*h)]

polished = adam(grad, rough.solution)
```

## Progress Monitoring

```python
from solvor import adam
from solvor.types import Progress

def monitor(p: Progress) -> bool | None:
    print(f"Iter {p.iteration}: grad_norm={p.objective:.6f}")
    if p.objective < 1e-8:  # Early stopping
        return True

result = adam(grad, x0, on_progress=monitor, progress_interval=100)
```

## Adam vs Other Gradient Methods

| Method | Pros | Cons | Use When |
|--------|------|------|----------|
| `gradient_descent` | Simple, interpretable | No adaptation | Debugging, simple problems |
| `momentum` | Smoother convergence | Single learning rate | Narrow valleys |
| `rmsprop` | Per-dimension adaptation | No momentum | Different scales |
| **`adam`** | Best of both worlds | More memory | **Default choice** |

## See Also

- [gradient_descent](gradient_descent) - Full documentation for all gradient methods
- [bfgs](bfgs) - Quasi-Newton (faster convergence, more memory)
- [nelder_mead](nelder_mead) - Derivative-free optimization
- [Continuous Optimization](Continuous-Optimization) - Category overview
