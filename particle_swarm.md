# particle_swarm

**Swarm intelligence optimizer inspired by bird flocking behavior.**

## At a Glance

- **Category:** [Metaheuristics](Metaheuristics)
- **Problem Type:** Continuous global optimization
- **Complexity:** O(iterations × particles × eval_cost)
- **Guarantees:** None (heuristic)
- **Status:** Returns `FEASIBLE`

## When to Use This

Good for continuous optimization without gradients. Particles share information about good regions, balancing exploration and exploitation. Often faster than genetic algorithms for continuous problems.

**Real examples:**
- Neural network weight initialization
- Control system tuning
- Antenna design optimization
- Any continuous parameter search

## Quick Example

```python
from solvor import particle_swarm

def sphere(x):
    return sum(xi**2 for xi in x)

bounds = [(-5, 5), (-5, 5)]
result = particle_swarm(sphere, bounds, seed=42)
print(f"Solution: {result.solution}")  # Close to (0, 0)
print(f"Objective: {result.objective}")  # Close to 0
```

## See Also
- [Metaheuristics](Metaheuristics)
- [`differential_evolution`](differential_evolution)
