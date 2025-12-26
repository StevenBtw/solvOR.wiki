# Troubleshooting

Common issues and solutions when using solvOR.

## Installation Issues

### "Python version not supported"

solvOR requires **Python 3.12 or higher**.

```bash
python --version  # Check your version
```

If you have multiple Python versions, specify the version:

```bash
uv add solvor --python 3.14
```

### "Module not found" after installation

Make sure you're in the right virtual environment:

```bash
uv sync
uv run python -c "import solvor; print('OK')"
```

---

## Solver Returns Unexpected Results

### Status is `INFEASIBLE` but I expected a solution

**For LP/MILP:**
- Check your constraint directions. `A @ x <= b` means all constraints are upper bounds.
- For `>=` constraints, multiply by -1: `[-1, -1], -4` instead of `[1, 1], 4`
- Make sure variable bounds are correct (default is `x >= 0`)

```python
# Want: x + y >= 4
# Wrong:
result = solve_lp([1, 2], [[1, 1]], [4])  # This says x + y <= 4

# Correct:
result = solve_lp([1, 2], [[-1, -1]], [-4])  # -x - y <= -4 means x + y >= 4
```

**For SAT/CP:**
- Print your clauses/constraints to verify encoding
- Check for conflicting constraints
- Try a simpler version of the problem first

### Status is `UNBOUNDED`

Your LP/MILP has no finite optimum. Common causes:
- Missing constraints
- Wrong constraint direction
- Maximizing without upper bounds

```python
# Unbounded: maximize x with no upper limit
result = solve_lp([-1], [], [], minimize=False)  # No constraints!

# Fixed: add constraint
result = solve_lp([-1], [[1]], [10], minimize=False)  # x <= 10
```

### Status is `MAX_ITER`

The solver hit its iteration limit. Options:
- Increase `max_iter` parameter
- Simplify the problem
- Try a different solver/approach

```python
# Increase iteration limit
result = solve_lp(c, A, b, max_iter=500_000)
result = anneal(initial, objective, neighbors, max_iter=200_000)
```

### Metaheuristic stuck at local optimum

**Simulated annealing:**
- Increase starting `temperature`
- Slow down `cooling` rate (closer to 1.0)
- Improve your `neighbors` function to explore more

```python
# More exploration
result = anneal(
    initial, objective, neighbors,
    temperature=10000,  # Higher starting temp
    cooling=0.9999,     # Slower cooling (closer to 1)
    max_iter=200_000
)
```

**Tabu search:**
- Increase `cooldown` to remember more moves
- Generate more diverse neighbors

**General tips:**
- Run multiple times with different seeds
- Try different starting solutions
- Combine with local search refinement

---

## Numerical Issues

### "Large coefficients detected" warning

Large coefficient differences can cause numerical instability in simplex:

```python
# Problematic: mixing 1e-6 and 1e6
A = [[1e-6, 1e6], [1e6, 1e-6]]

# Better: scale your data
# Divide large values, multiply small ones to get similar magnitudes
```

**Solutions:**
- Rescale your problem (normalize coefficients)
- Use larger `eps` tolerance
- Consider if precision really matters for your application

### Floating point precision issues

Some problems require higher precision than default:

```python
# Increase tolerance for comparison
result = solve_lp(c, A, b, eps=1e-8)  # Tighter tolerance
```

For very sensitive problems, consider reformulating with integer scaling.

### Gradient-based optimizer diverging

**Symptoms:** objective goes to infinity, NaN values

**Solutions:**
- Reduce learning rate: `lr=0.001` → `lr=0.0001`
- Check your gradient function for bugs
- Normalize your input data
- Use line search: `gradient_descent(..., line_search=True, objective_fn=f)`

```python
# Start with small learning rate
result = adam(grad, x0, lr=0.0001)

# Or use line search (vanilla gradient descent only)
result = gradient_descent(grad, x0, line_search=True, objective_fn=objective)
```

---

## Performance Issues

### Solver is too slow

**General tips:**
- Reduce problem size for testing
- Profile to find bottlenecks
- Consider approximate methods

**Specific solvers:**

| Problem | Slow Solver | Faster Alternative |
|---------|-------------|-------------------|
| Assignment | `min_cost_flow` | `solve_hungarian` (O(n³)) |
| Large min-cost flow | `min_cost_flow` | `network_simplex` |
| Large SAT | `solve_sat` | Reduce clause count |
| Pathfinding | `dijkstra` | `astar` with good heuristic |

**Use Python 3.14:** It's measurably faster than 3.12/3.13 for pure Python code.

### Memory issues

**Large graphs:**
- Use generators instead of lists for neighbors
- Process in batches if possible
- Consider edge list vs adjacency dict representation

```python
# Memory-efficient neighbors (generator)
def neighbors(node):
    for edge in edges:
        if edge[0] == node:
            yield edge[1]  # Don't build list
```

---

## Common Mistakes

### Wrong input format

Each solver has specific input requirements:

```python
# LP: c is 1D, A is 2D, b is 1D
solve_lp(c=[1, 2], A=[[1, 1], [2, 1]], b=[4, 5])  # Correct
solve_lp(c=[1, 2], A=[1, 1, 2, 1], b=[4, 5])      # Wrong: A must be 2D

# Hungarian: 2D cost matrix
solve_hungarian([[10, 5], [3, 9]])  # Correct
solve_hungarian([10, 5, 3, 9])      # Wrong: must be 2D

# Pathfinding: neighbors returns iterable
dijkstra('A', 'B', lambda n: graph[n])  # Returns [(neighbor, cost), ...]
dijkstra('A', 'B', graph)               # Wrong: pass function, not dict
```

### Forgetting to check `result.ok`

Always check if the solver succeeded:

```python
result = solve_lp(c, A, b)

if result.ok:
    print(f"Solution: {result.solution}")
else:
    print(f"Failed: {result.status}, {result.error}")
```

### Using wrong solver for the problem

| Problem Type | Wrong Choice | Right Choice |
|-------------|--------------|--------------|
| Integer variables | `solve_lp` | `solve_milp` |
| Weighted shortest path | `bfs` | `dijkstra` |
| Non-convex optimization | `gradient_descent` alone | `anneal` → then `adam` |
| One-to-one matching | `min_cost_flow` | `solve_hungarian` |
| Need shortest path | `dfs` | `bfs` or `dijkstra` |

---

## Still Stuck?

1. **Check the examples** in `examples/` folder - many common patterns are demonstrated
2. **Read the solver docstring** - they explain when to use and when not to use
3. **Simplify your problem** - can you reproduce with a minimal example?
4. **Try a different solver** - the decision tree in [Home](Home) can help

For bugs or feature requests, open an issue on [GitHub](https://github.com/StevenBtw/solvor/issues).
