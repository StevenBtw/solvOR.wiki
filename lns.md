# lns & alns

**Large Neighborhood Search - destroy and repair for complex combinatorial problems.**

## Summary

- **Category:** [Metaheuristics](Metaheuristics)
- **Problem Type:** Complex routing, scheduling, assignment
- **Complexity:** O(iterations x operator_cost)
- **Guarantees:** Heuristic
- **Status:** Returns `FEASIBLE`

## When to Use This

Use LNS when:
- **Local moves get stuck** - 2-opt, swaps can't escape local optima
- **Solution has destroy/repair structure** - can remove and reinsert parts
- **Domain knowledge available** - you can design good operators

**Classic applications:**
- Vehicle routing (VRPTW)
- Job shop scheduling
- Nurse rostering
- Pickup and delivery problems

## When NOT to Use This

- **Simple neighborhood works** → Use simpler local search
- **Need optimality proof** → Use MILP or CP-SAT
- **No natural destroy/repair** → Use other metaheuristics
- **Small problem** → Exact methods are faster

## Key Concept

LNS iteratively:
1. **Destroy**: Remove part of the current solution (e.g., unassign some customers)
2. **Repair**: Reconstruct a complete solution (e.g., reinsert customers)
3. **Accept/Reject**: Keep new solution based on acceptance criterion

Unlike local search (small moves), LNS makes **large jumps** in solution space.

## Quick Examples

### Basic LNS

```python
from solvor import lns

def objective(solution):
    return sum(solution)  # Minimize sum

def destroy(solution, rng):
    # Remove a random element
    solution = list(solution)
    idx = rng.randint(0, len(solution)-1)
    solution[idx] = None
    return solution

def repair(partial, rng):
    # Replace None with 0
    return [0 if x is None else x for x in partial]

result = lns([10, 20, 30], objective, destroy, repair)
print(result.solution)  # [0, 0, 0]
```

### Adaptive LNS (ALNS)

```python
from solvor import alns

# Multiple destroy operators
def destroy_random(sol, rng):
    ...

def destroy_worst(sol, rng):
    ...

# Multiple repair operators
def repair_greedy(sol, rng):
    ...

def repair_regret(sol, rng):
    ...

result = alns(
    initial_solution,
    objective,
    destroy_ops=[destroy_random, destroy_worst],
    repair_ops=[repair_greedy, repair_regret],
)
```

## Signatures

### lns

```python
def lns[T](
    initial: T,
    objective_fn: Callable[[T], float],
    destroy: Callable[[T, Random], T],
    repair: Callable[[T, Random], T],
    *,
    minimize: bool = True,
    accept: str | AcceptFn = "improving",
    start_temp: float = 100.0,
    cooling_rate: float = 0.9995,
    max_iter: int = 1000,
    max_no_improve: int = 100,
    seed: int | None = None,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

### alns

```python
def alns[T](
    initial: T,
    objective_fn: Callable[[T], float],
    destroy_ops: Sequence[Callable[[T, Random], T]],
    repair_ops: Sequence[Callable[[T, Random], T]],
    *,
    minimize: bool = True,
    accept: str | AcceptFn = "simulated_annealing",
    start_temp: float = 100.0,
    cooling_rate: float = 0.9995,
    segment_size: int = 100,
    reaction_factor: float = 0.1,
    score_best: float = 3.0,
    score_better: float = 2.0,
    score_accept: float = 1.0,
    destroy_weights: Sequence[float] | None = None,
    repair_weights: Sequence[float] | None = None,
    max_iter: int = 10000,
    max_no_improve: int = 500,
    seed: int | None = None,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

## Parameters

### Common Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `initial` | `T` | required | Starting solution |
| `objective_fn` | `Callable` | required | Returns cost of solution |
| `minimize` | `bool` | `True` | If False, maximize |
| `accept` | `str \| Callable` | varies | Acceptance criterion |
| `max_iter` | `int` | varies | Maximum iterations |
| `max_no_improve` | `int` | varies | Stop if no improvement for N iterations |
| `seed` | `int \| None` | `None` | Random seed |

### Acceptance Criteria

| Value | Description |
|-------|-------------|
| `"improving"` | Only accept better solutions (LNS default) |
| `"accept_all"` | Accept all solutions (pure random restart) |
| `"simulated_annealing"` | SA-style probabilistic (ALNS default) |
| Custom callable | `(current_obj, new_obj, iteration, rng) -> bool` |

### ALNS-Specific Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `destroy_ops` | `Sequence[Callable]` | required | List of destroy operators |
| `repair_ops` | `Sequence[Callable]` | required | List of repair operators |
| `segment_size` | `int` | `100` | Update weights every N iterations |
| `reaction_factor` | `float` | `0.1` | How fast weights adapt (0-1) |
| `score_best` | `float` | `3.0` | Score for new global best |
| `score_better` | `float` | `2.0` | Score for improving current |
| `score_accept` | `float` | `1.0` | Score for accepted (worse) solution |

## Designing Operators

### Destroy Operators

Remove part of the solution. Common strategies:
- **Random removal**: Remove k random elements
- **Worst removal**: Remove elements with highest cost contribution
- **Related removal**: Remove similar/nearby elements (clusters)
- **Segment removal**: Remove contiguous portions

```python
def destroy_random_k(solution, rng, k=3):
    solution = list(solution)
    indices = rng.sample(range(len(solution)), min(k, len(solution)))
    for i in indices:
        solution[i] = None
    return solution
```

### Repair Operators

Reconstruct a complete solution. Common strategies:
- **Greedy insertion**: Insert at best position
- **Regret insertion**: Insert element with highest regret first
- **Random insertion**: Insert at random valid positions

```python
def repair_greedy(partial, rng):
    solution = list(partial)
    for i, val in enumerate(solution):
        if val is None:
            solution[i] = best_insertion_value(solution, i)
    return solution
```

## LNS vs ALNS

| Feature | LNS | ALNS |
|---------|-----|------|
| Operators | Single destroy/repair | Multiple operators |
| Adaptation | None | Weights adjust based on performance |
| Use when | One good operator known | Multiple strategies worth trying |
| Complexity | Simpler | More parameters to tune |

## See Also

- [anneal](anneal) - Single-solution metaheuristic
- [tabu](tabu) - Search with memory
- [evolve](evolve) - Population-based search
- [Metaheuristics](Metaheuristics) - Category overview
