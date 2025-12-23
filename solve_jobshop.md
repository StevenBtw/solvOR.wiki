# solve_jobshop

**Job shop scheduling with dispatching rules and local search.**

## At a Glance

- **Category:** Scheduling
- **Problem Type:** Job Shop Scheduling Problem (JSSP)
- **Complexity:** O(n × m × iterations)
- **Guarantees:** Heuristic
- **Status:** Returns `FEASIBLE`

## When to Use This

Schedule jobs on machines where each job has operations that must run in order on specific machines. Uses dispatching rules (SPT, LPT, MWKR) with optional local search improvement.

**Real examples:**
- Manufacturing scheduling
- Workshop planning
- Any multi-machine, multi-job scheduling

## Quick Example

```python
from solvor.job_shop import solve_jobshop

# Job = list of (machine, duration) tuples
jobs = [
    [(0, 3), (1, 2), (2, 2)],  # Job 0: machine 0 for 3, then 1 for 2, then 2 for 2
    [(0, 2), (2, 1), (1, 4)],  # Job 1
    [(1, 4), (2, 3)],          # Job 2
]

result = solve_jobshop(jobs, rule="spt", local_search=True)
print(f"Makespan: {result.objective}")
print(f"Schedule: {result.solution}")  # {(job, op): (start, end)}
```

## See Also
- [Constraint Programming](Constraint-Programming)
- [`Model`](Model-(CP-SAT))
