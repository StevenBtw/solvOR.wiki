# differential_evolution

**Population-based global optimizer using mutation, crossover, and selection.**

## At a Glance

- **Category:** [Metaheuristics](Metaheuristics)
- **Problem Type:** Continuous global optimization
- **Complexity:** O(generations × population × eval_cost)
- **Guarantees:** None (heuristic)
- **Status:** Returns `FEASIBLE`

## When to Use This

Great for global optimization of continuous functions when you don't have gradients. Handles multimodal landscapes well. More robust than single-solution methods for functions with many local minima.

**Real examples:**
- Hyperparameter tuning
- Calibrating simulation parameters
- Engineering design optimization
- Any "find best parameters" problem

## Quick Example

```python
from solvor import differential_evolution

def rosenbrock(x):
    return (1 - x[0])**2 + 100 * (x[1] - x[0]**2)**2

bounds = [(-5, 5), (-5, 5)]
result = differential_evolution(rosenbrock, bounds, seed=42)
print(f"Solution: {result.solution}")  # Close to (1, 1)
print(f"Objective: {result.objective}")  # Close to 0
```

## See Also
- [Metaheuristics](Metaheuristics)
- [`particle_swarm`](particle_swarm)
- [`evolve`](evolve)
