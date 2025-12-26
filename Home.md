# Welcome to the solvOR wiki

**Solvor all your optimization needs.**

solvOR is a pure Python optimization library that's readable, practical, and doesn't need numpy or scipy. Each solver fits in one file you can actually read.

## Requirements

**Python 3.12+** is required. Tested on Python 3.12, 3.13, and 3.14.

> **Performance tip:** Python 3.14 is fastest, then 3.13, then 3.12. If performance matters, use the latest Python.

## Quick Navigation

### By Category


- **[Linear & Integer Programming](Linear-&-Integer-Programming)** - Resource allocation, scheduling, production planning
- **[Constraint Programming](Constraint-Programming)** - Sudoku, N-Queens, logic puzzles
- **[Metaheuristics](Metaheuristics)** - TSP, combinatorial optimization, local search
- **[Continuous Optimization](Continuous-Optimization)** - ML training, curve fitting, gradient-based methods
- **[Pathfinding](Pathfinding)** - Shortest paths, graph traversal, mazes
- **[Network Flow & MST](Network-Flow-&-MST)** - Maximum flow, minimum cost flow, spanning trees
- **[Assignment](Assignment)** - Optimal matching, task allocation
- **[Exact Cover](Exact-Cover)** - Tiling puzzles, exact cover problems

### Quick Decision Tree

**I need the optimal solution and...**
- My constraints are linear → [`solve_lp`](solve_lp)
- Some variables must be integers → [`solve_milp`](solve_milp)
- It's all boolean logic → [`solve_sat`](solve_sat)
- I have complex constraints → [`Model`](Model) (CP-SAT)

**I'm exploring, good enough is fine...**
- I have a decent starting point → [`tabu_search`](tabu_search) or [`anneal`](anneal)
- I'm searching in the dark → [`evolve`](evolve) or [`differential_evolution`](differential_evolution)
- Continuous, no gradients → [`particle_swarm`](particle_swarm) or [`nelder_mead`](nelder_mead)
- My function is smooth → [`adam`](adam), [`bfgs`](bfgs), or [`gradient_descent`](gradient_descent)
- Each evaluation is expensive → [`bayesian_opt`](bayesian_opt)

**I need a path through a graph...**
- Unweighted graph → [`bfs`](bfs) or [`dfs`](dfs)
- Weighted, non-negative → [`dijkstra`](dijkstra) or [`astar`](astar)
- Negative edge weights → [`bellman_ford`](bellman_ford)
- All pairs shortest paths → [`floyd_warshall`](floyd_warshall)

**I'm working with networks...**
- Maximum throughput → [`max_flow`](max_flow)
- Minimum cost routing → [`min_cost_flow`](min_cost_flow) or [`network_simplex`](network_simplex)
- Connect all nodes minimally → [`kruskal`](kruskal) or [`prim`](prim)
- One-to-one matching → [`solve_hungarian`](solve_hungarian)

**I have a classic problem...**
- 0/1 knapsack → [`solve_knapsack`](solve_knapsack)
- Bin packing → [`solve_bin_pack`](solve_bin_pack)
- Job shop scheduling → [`solve_job_shop`](solve_job_shop)
- Traveling salesman → [`solve_tsp`](solve_tsp) or [`anneal`](anneal)

### Learn by Example

Check out the **[Cookbook](Cookbook)** for complete examples solving real problems:
- [Traveling Salesman](Cookbook-TSP) - Multiple approaches compared
- [Sudoku Solver](Cookbook-Sudoku) - Constraint programming
- [Diet Problem](Cookbook-Diet-Problem) - Linear programming classic
- [Nurse Scheduling](Cookbook-Nurse-Scheduling) - SAT encoding
- [N-Queens](Cookbook-N-Queens) - Backtracking
- And more in the [full cookbook](Cookbook)!

### Help & Troubleshooting

Having issues? Check the **[Troubleshooting](Troubleshooting)** guide for common problems and solutions.

## Philosophy

1. **Pure Python** - No compiled dependencies, runs anywhere Python runs
2. **Readable** - Each solver is one file you can understand
3. **Consistent** - Same `Result` format, same conventions
4. **Practical** - Solves real problems (and Advent of Code puzzles!)

## Result Format

Every solver returns the same `Result` namedtuple:

```python
Result(
    solution,     # best solution found
    objective,    # objective value
    iterations,   # solver iterations
    evaluations,  # function evaluations
    status        # OPTIMAL, FEASIBLE, INFEASIBLE, UNBOUNDED, MAX_ITER
)
```

## Getting Started

```bash
uv add solvor
```

```python
from solvor import solve_lp, dijkstra, solve_hungarian

# Linear programming
result = solve_lp(c=[1, 2], A=[[1, 1]], b=[4])
print(result.solution)  # optimal x

# Shortest path
graph = {'A': [('B', 1), ('C', 4)], 'B': [('C', 2)], 'C': []}
result = dijkstra('A', 'C', lambda n: graph.get(n, []))
print(result.solution)  # ['A', 'B', 'C']

# Assignment
costs = [[10, 5], [3, 9]]
result = solve_hungarian(costs)
print(result.solution)  # [1, 0]
```

Ready to dive in? Pick a category above or jump straight to the [Cookbook](Cookbook)!
