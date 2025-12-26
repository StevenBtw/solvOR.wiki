# evolve

**Genetic algorithm, population-based search with crossover and mutation.**

## Summary

- **Category:** [Metaheuristics](Metaheuristics)
- **Problem Type:** Multi-objective, exploration-heavy, combinatorial
- **Complexity:** O(generations x population x eval_cost)
- **Guarantees:** None (heuristic)
- **Status:** Returns `FEASIBLE`

## When to Use This

Genetic algorithms excel when:
- **Multi-objective problems** where objectives compete (Pareto fronts)
- **Exploring in the dark** without structure to exploit
- **Problems with natural crossover operators** (TSP, scheduling, permutations)
- **Parallelization needed** - populations parallelize beautifully

Unlike `anneal` and `tabu` (single solution), GA evolves a whole population - more overhead but better diversity and less likely to get trapped.

## When NOT to Use This

- **Have gradients** → Use gradient descent (much faster)
- **Convex problems** → Use simplex or interior point
- **Discrete structured** → Use CP/SAT (guaranteed optimal if feasible)
- **Single-objective continuous** → Differential evolution often better

## Quick Example

```python
from solvor import evolve

def objective(bits):
    return sum(bits)  # minimize sum

def crossover(p1, p2):
    mid = len(p1) // 2
    return p1[:mid] + p2[mid:]

def mutate(bits):
    import random
    bits = list(bits)
    i = random.randint(0, len(bits)-1)
    bits[i] = 1 - bits[i]
    return tuple(bits)

population = [tuple(1 for _ in range(10)) for _ in range(50)]
result = evolve(objective, population, crossover, mutate)
```

## Signature

```python
def evolve[T](
    objective_fn: Callable[[T], float],
    population: Sequence[T],
    crossover: Callable[[T, T], T],
    mutate: Callable[[T], T],
    *,
    minimize: bool = True,
    elite_size: int = 2,
    mutation_rate: float = 0.1,
    adaptive_mutation: bool = False,
    max_gen: int = 100,
    tournament_k: int = 3,
    seed: int | None = None,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `objective_fn` | `Callable[[T], float]` | required | Fitness function to minimize/maximize |
| `population` | `Sequence[T]` | required | Initial population of solutions |
| `crossover` | `Callable[[T, T], T]` | required | Combines two parents into child |
| `mutate` | `Callable[[T], T]` | required | Small random changes to solution |
| `minimize` | `bool` | `True` | If False, maximize instead |
| `elite_size` | `int` | `2` | Best individuals kept unchanged each generation |
| `mutation_rate` | `float` | `0.1` | Probability of mutating each child |
| `adaptive_mutation` | `bool` | `False` | Auto-adjust mutation rate based on progress |
| `max_gen` | `int` | `100` | Maximum generations to evolve |
| `tournament_k` | `int` | `3` | Tournament selection size (higher = greedier) |
| `seed` | `int \| None` | `None` | Random seed for reproducibility |
| `on_progress` | `ProgressCallback` | `None` | Callback for progress updates |
| `progress_interval` | `int` | `0` | Call on_progress every N generations |

## Crossover Operators

The crossover function is critical - bad crossover = expensive random search.

**Single-point crossover** (for bit strings):
```python
def crossover(p1, p2):
    mid = len(p1) // 2
    return p1[:mid] + p2[mid:]
```

**Order crossover (OX)** (for permutations like TSP):
```python
def order_crossover(p1, p2):
    start, end = sorted(random.sample(range(len(p1)), 2))
    child = [None] * len(p1)
    child[start:end+1] = p1[start:end+1]
    segment = set(child[start:end+1])
    pos = (end + 1) % len(p1)
    for city in p2:
        if city not in segment:
            while child[pos] is not None:
                pos = (pos + 1) % len(p1)
            child[pos] = city
    return child
```

**Blend crossover** (for real-valued):
```python
def blend(p1, p2, alpha=0.5):
    return tuple(alpha*a + (1-alpha)*b for a, b in zip(p1, p2))
```

## Mutation Operators

Mutation provides exploration - keep it subtle.

**Bit flip** (for binary):
```python
def mutate(bits):
    bits = list(bits)
    i = random.randint(0, len(bits)-1)
    bits[i] = 1 - bits[i]
    return tuple(bits)
```

**Swap** (for permutations):
```python
def swap_mutate(tour):
    tour = list(tour)
    i, j = random.sample(range(len(tour)), 2)
    tour[i], tour[j] = tour[j], tour[i]
    return tour
```

**Gaussian** (for real-valued):
```python
def gaussian_mutate(x, sigma=0.1):
    return tuple(xi + random.gauss(0, sigma) for xi in x)
```

## Parameter Tuning

| Parameter | Low Value Effect | High Value Effect |
|-----------|------------------|-------------------|
| `population` size | Less diversity, faster | More diversity, slower |
| `elite_size` | More exploration | Faster convergence, risk stagnation |
| `mutation_rate` | Premature convergence | Random search |
| `tournament_k` | Less selection pressure | Greedy, fast convergence |

**Rules of thumb:**
- Population: 20-100 for most problems
- Elite: 1-5 individuals
- Mutation rate: 0.1-0.3
- Tournament k: 2-5

## Adaptive Mutation

When `adaptive_mutation=True`, the mutation rate automatically adjusts:
- **Improving**: Decreases mutation rate (exploitation)
- **Stagnating**: Increases mutation rate after 5 generations without improvement (exploration)

```python
result = evolve(objective, population, crossover, mutate,
                mutation_rate=0.1, adaptive_mutation=True)
```

This helps escape local optima without manual tuning.

## TSP Example

```python
from solvor import evolve

# Order crossover for permutations
def order_crossover(p1, p2):
    ...  # see above

def swap_mutate(tour):
    ...  # see above

def tour_length(tour):
    return sum(distance(tour[i], tour[(i+1) % len(tour)])
               for i in range(len(tour)))

population = [random.sample(range(N), N) for _ in range(50)]
result = evolve(tour_length, population, order_crossover, swap_mutate,
                max_gen=200, mutation_rate=0.2)
```

## Progress Callback

```python
def monitor(progress):
    print(f"Gen {progress.iteration}: best = {progress.objective}")
    if progress.objective < 0.001:
        return True  # Stop early

result = evolve(objective, population, crossover, mutate,
                on_progress=monitor, progress_interval=10)
```

## Comparison with Other Metaheuristics

| Solver | Type | Best For |
|--------|------|----------|
| `evolve` | Population-based | Multi-objective, parallelizable |
| `anneal` | Single-solution | Single objective, fine-tuning |
| `tabu` | Single-solution | Discrete with memory |
| `differential_evolution` | Population-based | Continuous optimization |

## See Also

- [anneal](anneal) - Single-solution simulated annealing
- [tabu](tabu) - Tabu search with memory
- [differential_evolution](differential_evolution) - DE for continuous
- [Metaheuristics](Metaheuristics) - Category overview
