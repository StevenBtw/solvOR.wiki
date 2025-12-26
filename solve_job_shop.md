# solve_job_shop

**Job shop scheduling with dispatching rules and local search.**

## Summary

- **Category:** Scheduling
- **Problem Type:** Job Shop Scheduling Problem (JSSP)
- **Complexity:** O(n x m x iterations)
- **Guarantees:** Heuristic (good approximation)
- **Status:** Returns `FEASIBLE`

## When to Use This

Use `solve_job_shop` when:
- **n jobs** need to be scheduled on **m machines**
- Each job has **operations that must run in order**
- Each operation has a **specific machine** and **duration**
- Goal is **minimize makespan** (total completion time)

**Real examples:**
- Manufacturing scheduling
- Workshop planning
- Production line optimization

## When NOT to Use This

- **Need optimal solution** → Use CP-SAT for small instances (<10 jobs)
- **Flexible job shop** (operations can use any machine) → Extend with custom solver
- **No precedence constraints** → Use simpler scheduling

## Quick Example

```python
from solvor import solve_job_shop

# Job = list of (machine, duration) tuples
jobs = [
    [(0, 3), (1, 2)],  # Job 0: machine 0 for 3, then machine 1 for 2
    [(1, 4), (0, 2)],  # Job 1: machine 1 for 4, then machine 0 for 2
    [(0, 2), (1, 3)],  # Job 2: machine 0 for 2, then machine 1 for 3
]

result = solve_job_shop(jobs, rule="spt", local_search=True, seed=42)
print(f"Makespan: {result.objective}")
print(f"Schedule: {result.solution}")  # {(job, op): (start, end)}
```

## Signature

```python
def solve_job_shop(
    jobs: Sequence[Job],
    *,
    rule: str = "spt",
    local_search: bool = True,
    max_iter: int = 1000,
    seed: int | None = None,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `jobs` | `Sequence[Job]` | required | List of jobs, each is list of (machine, duration) tuples |
| `rule` | `str` | `"spt"` | Dispatching rule: `"fifo"`, `"spt"`, `"lpt"`, `"mwkr"`, `"random"` |
| `local_search` | `bool` | `True` | Apply local search improvement after dispatch |
| `max_iter` | `int` | `1000` | Maximum local search iterations |
| `seed` | `int \| None` | `None` | Random seed for reproducibility |
| `on_progress` | `ProgressCallback` | `None` | Callback for progress updates |
| `progress_interval` | `int` | `0` | Call on_progress every N iterations |

## Dispatching Rules

| Rule | Description | Best For |
|------|-------------|----------|
| `"fifo"` | First In, First Out | Simple baseline |
| `"spt"` | Shortest Processing Time | Minimize average completion time |
| `"lpt"` | Longest Processing Time | Balance load across machines |
| `"mwkr"` | Most Work Remaining | Prioritize jobs with more work left |
| `"random"` | Random selection | Baseline for comparison |

**Default:** `"spt"` generally gives good results for makespan minimization.

## Return Value

Returns a `Result` with:
- **solution**: Dictionary `{(job_idx, op_idx): (start_time, end_time)}`
- **objective**: Makespan (maximum end time)
- **iterations**: Number of local search iterations
- **status**: `FEASIBLE`

## Understanding the Schedule

```python
jobs = [
    [(0, 3), (1, 2)],  # Job 0
    [(1, 4), (0, 2)],  # Job 1
]

result = solve_job_shop(jobs)
schedule = result.solution

# Schedule format: (job, operation) -> (start, end)
# schedule[(0, 0)] = (0, 3)  means Job 0, Op 0 runs from time 0 to 3
# schedule[(0, 1)] = (3, 5)  means Job 0, Op 1 runs from time 3 to 5
```

## Local Search

When `local_search=True`, the solver:
1. Generates initial schedule using dispatching rule
2. Tries swapping adjacent operations on same machine
3. Keeps improvements, stops when no progress for 100 iterations

Disable with `local_search=False` for pure dispatching rule solution.

## Example: Manufacturing

```python
from solvor import solve_job_shop

# 3 products, each needs operations on cutting, drilling, assembly machines
jobs = [
    [(0, 10), (1, 5), (2, 8)],   # Product A: cut 10, drill 5, assemble 8
    [(0, 8), (2, 12), (1, 6)],   # Product B: cut 8, assemble 12, drill 6
    [(1, 6), (0, 4), (2, 10)],   # Product C: drill 6, cut 4, assemble 10
]

result = solve_job_shop(jobs, rule="spt", seed=42)

print(f"Minimum time to complete all products: {result.objective}")

# Print Gantt-style schedule
for (job, op), (start, end) in sorted(result.solution.items()):
    machine = jobs[job][op][0]
    print(f"  Job {job} Op {op}: Machine {machine}, time {start}-{end}")
```

## Comparison with Other Approaches

| Approach | Optimality | Speed | Instance Size |
|----------|-----------|-------|---------------|
| `solve_job_shop` | Heuristic | Fast | Any |
| CP-SAT (Model) | Optimal | Slow | Small (<10 jobs) |
| MILP | Optimal | Very slow | Very small |

## See Also

- [Model](Model-(CP-SAT)) - For optimal solutions on small instances
- [Scheduling](Scheduling) - Category overview
