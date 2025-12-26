# solve_lp

**Simplex algorithm for linear programming.**

## At a Glance

- **Category:** [Linear Programming](Linear-Programming)
- **Problem Type:** Continuous linear optimization
- **Complexity:** Polynomial average, exponential worst
- **Guarantees:** Exact optimal solution
- **Status:** Returns `OPTIMAL`, `INFEASIBLE`, or `UNBOUNDED`

## When to Use

- **Resource allocation** - maximize profit with limited resources
- **Production planning** - optimize output mix
- **Transportation problems** - minimize shipping costs
- **Blending problems** - minimize cost of ingredient mix
- **Any linear objective with linear constraints**

## When NOT to Use

- **Integer constraints** - use `solve_milp`
- **Non-linear objectives** - use gradient methods
- **Discrete decisions** - use CP or SAT
- **Very large sparse problems** - specialized interior point methods may be faster

## Quick Example

```python
from solvor import solve_lp

# Minimize: 2x + 3y
# Subject to: x + y >= 4, x <= 3, x,y >= 0
c = [2, 3]  # Objective coefficients
A = [
    [-1, -1],  # x + y >= 4 (flip to <=)
    [1, 0],    # x <= 3
]
b = [-4, 3]

result = solve_lp(c, A, b)
# result.solution = (3.0, 1.0)
# result.objective = 9.0
```

## Signature

```python
def solve_lp(
    c: Sequence[float],
    A: Sequence[Sequence[float]],
    b: Sequence[float],
    *,
    minimize: bool = True,
    eps: float = 1e-10,
    max_iter: int = 100_000,
) -> Result
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `c` | `Sequence[float]` | required | Objective coefficients (length n) |
| `A` | `Sequence[Sequence[float]]` | required | Constraint matrix (m x n) |
| `b` | `Sequence[float]` | required | Constraint bounds (length m) |
| `minimize` | `bool` | `True` | False to maximize |
| `eps` | `float` | `1e-10` | Numerical tolerance |
| `max_iter` | `int` | `100_000` | Maximum pivot iterations |

## Standard Form

The solver expects:
- **Objective:** minimize c @ x (or maximize if minimize=False)
- **Constraints:** A @ x <= b
- **Bounds:** x >= 0 (non-negative variables)

### Encoding Constraints

```python
# Equality: x + y = 5
# Split into: x + y <= 5 AND x + y >= 5
A = [[1, 1], [-1, -1]]
b = [5, -5]

# Greater-than: x + y >= 3
# Flip signs: -x - y <= -3
A = [[-1, -1]]
b = [-3]
```

## How It Works

1. **Phase 1:** Find a feasible starting point using artificial variables
2. **Phase 2:** Walk along edges of the feasible polytope
3. **Pivot:** At each step, move to adjacent vertex with better objective
4. **Terminate:** When no improving direction exists

Uses Bland's rule to prevent cycling in degenerate cases.

## Result

| Field | Type | Description |
|-------|------|-------------|
| `solution` | `tuple[float]` | Optimal variable values |
| `objective` | `float` | Optimal objective value |
| `status` | `Status` | OPTIMAL, INFEASIBLE, UNBOUNDED, MAX_ITER |

## See Also

- [milp](milp) - Add integer constraints
- [network_simplex](network_simplex) - Specialized for network flow
