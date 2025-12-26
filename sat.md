# solve_sat

**CDCL SAT solver with clause learning.**

## At a Glance

- **Category:** [Constraint & Logic](Constraint-&-Logic)
- **Problem Type:** Boolean satisfiability
- **Complexity:** NP-complete (exponential worst case)
- **Guarantees:** Complete - finds solution or proves UNSAT
- **Status:** Returns `OPTIMAL`, `INFEASIBLE`, or `MAX_ITER`

## When to Use

- **Boolean constraint satisfaction** - "can this configuration exist?"
- **Logic puzzles** - Sudoku, graph coloring, etc.
- **Dependency resolution** - package managers, scheduling conflicts
- **Verification problems** - circuit checking, model validation

## When NOT to Use

- **Optimization problems** - use MILP or CP for min/max objectives
- **Continuous variables** - use simplex, gradient methods
- **Integer domains natural** - use CP (handles boolean encoding for you)
- **Exact cover** - DLX is more efficient than SAT encoding

## Quick Example

```python
from solvor import solve_sat

# Clauses in CNF: each clause is OR'd literals, all AND'd
# Positive int = true, negative = false
# (x1 OR x2) AND (NOT x1 OR x3) AND (NOT x2 OR NOT x3)
clauses = [
    [1, 2],    # x1 OR x2
    [-1, 3],   # NOT x1 OR x3
    [-2, -3],  # NOT x2 OR NOT x3
]

result = solve_sat(clauses)
# result.solution = {1: True, 2: False, 3: True}
```

## Signature

```python
def solve_sat(
    clauses: Sequence[Sequence[int]],
    *,
    assumptions: Sequence[int] | None = None,
    max_conflicts: int = 100_000,
    max_restarts: int = 10_000,
    solution_limit: int = 1,
    luby_factor: int = 100,
) -> Result
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `clauses` | `Sequence[Sequence[int]]` | required | CNF clauses (list of literal lists) |
| `assumptions` | `Sequence[int]` | `None` | Literals assumed true |
| `max_conflicts` | `int` | `100_000` | Conflict limit before giving up |
| `max_restarts` | `int` | `10_000` | Restart limit |
| `solution_limit` | `int` | `1` | Number of solutions to find |
| `luby_factor` | `int` | `100` | Luby restart sequence multiplier |

## CNF Encoding

Clauses use DIMACS-like format:
- Variables are positive integers: 1, 2, 3, ...
- Positive literal = variable true: `1` means x1 = True
- Negative literal = variable false: `-1` means x1 = False
- Each clause is a disjunction (OR)
- All clauses are a conjunction (AND)

```python
# At least one: x1 OR x2 OR x3
[1, 2, 3]

# At most one of x1, x2 (pairwise): (NOT x1 OR NOT x2)
[-1, -2]

# Exactly one of x1, x2: (x1 OR x2) AND (NOT x1 OR NOT x2)
[[1, 2], [-1, -2]]

# Implication x1 -> x2: (NOT x1 OR x2)
[-1, 2]
```

## Result

| Field | Type | Description |
|-------|------|-------------|
| `solution` | `dict[int, bool]` | Variable assignments {var: True/False} |
| `status` | `Status` | OPTIMAL (SAT), INFEASIBLE (UNSAT), MAX_ITER |
| `solutions` | `tuple[dict]` | Multiple solutions if solution_limit > 1 |

## How It Works

1. **Unit propagation** - assign forced variables
2. **Decision** - pick unassigned variable (VSIDS heuristic)
3. **Propagate** - deduce implications from decision
4. **Conflict** - if contradiction, learn clause blocking mistake
5. **Backtrack** - undo to appropriate level
6. **Restart** - periodically restart with learned clauses

Uses CDCL (Conflict-Driven Clause Learning) with:
- Two-watched literals for efficient propagation
- VSIDS variable ordering
- Luby restart schedule
- LBD-based clause database cleanup

## Finding Multiple Solutions

```python
# Find up to 10 satisfying assignments
result = solve_sat(clauses, solution_limit=10)

for sol in result.solutions:
    print(sol)  # {1: True, 2: False, ...}
```

## See Also

- [cp](cp) - Constraint programming (uses SAT internally)
- [dlx](dlx) - Algorithm X for exact cover problems
- [milp](milp) - For optimization over boolean/integer variables
