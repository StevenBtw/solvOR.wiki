# Welcome to the solvOR wiki

**Solvor all your optimization needs.**

solvOR is a pure Python optimization library that's readable, practical, and doesn't need numpy or scipy. Each solver fits in one file you can actually read.

## Requirements

**Python 3.12+** is required. Tested on Python 3.12, 3.13, and 3.14.

> **Performance tip:** Python 3.14 is fastest, then 3.13, then 3.12. If performance matters, use the latest Python.

---

## Solvers

### Exact Methods

| Solver | Description |
|--------|-------------|
| [Linear Programming](solve_lp) | Continuous optimization with linear constraints |
| [Mixed-Integer LP](solve_milp) | Linear programming with integer variables |
| [SAT Solver](solve_sat) | Boolean satisfiability problems |
| [CP-SAT Model](Model-(CP-SAT)) | Constraint programming with complex constraints |

### Metaheuristics

| Solver | Description |
|--------|-------------|
| [Simulated Annealing](anneal) | Temperature-based local search |
| [Tabu Search](tabu_search) | Memory-based local search |
| [Genetic Algorithm](evolve) | Population-based evolution |
| [Differential Evolution](differential_evolution) | Continuous evolutionary optimization |
| [Particle Swarm](particle_swarm) | Swarm intelligence optimization |

### Gradient-Based

| Solver | Description |
|--------|-------------|
| [Gradient Descent](gradient_descent) | Basic first-order optimization |
| [Adam Optimizer](adam) | Adaptive moment estimation |
| [BFGS](bfgs) | Quasi-Newton method |
| [RMSprop](rmsprop) | Root mean square propagation |
| [Momentum](momentum) | Gradient descent with momentum |

### Derivative-Free

| Solver | Description |
|--------|-------------|
| [Nelder-Mead](nelder_mead) | Simplex-based direct search |
| [Powell's Method](powell) | Direction set optimization |
| [Bayesian Optimization](bayesian_opt) | Expensive function optimization |

### Pathfinding

| Solver | Description |
|--------|-------------|
| [Breadth-First Search](bfs) | Unweighted shortest path |
| [Depth-First Search](dfs) | Graph exploration |
| [Dijkstra's Algorithm](dijkstra) | Weighted shortest path |
| [A* Search](astar-&-astar_grid) | Heuristic-guided pathfinding |
| [Bellman-Ford](bellman_ford) | Handles negative weights |
| [Floyd-Warshall](floyd_warshall) | All-pairs shortest paths |

### Network Flow & MST

| Solver | Description |
|--------|-------------|
| [Max Flow](max_flow) | Maximum network throughput |
| [Min Cost Flow](min_cost_flow) | Cheapest network routing |
| [Network Simplex](network_simplex) | LP-based network flow |
| [Kruskal's MST](kruskal) | Minimum spanning tree (edge-based) |
| [Prim's MST](prim) | Minimum spanning tree (vertex-based) |

### Specialized Solvers

| Solver | Description |
|--------|-------------|
| [TSP Solver](solve_tsp) | Traveling salesman problem |
| [Knapsack Solver](solve_knapsack) | 0/1 knapsack problem |
| [Bin Packing](solve_bin_pack) | Bin packing problem |
| [Job Shop Scheduling](solve_job_shop) | Job shop scheduling |
| [Hungarian Algorithm](solve_hungarian) | Optimal assignment |
| [Exact Cover](solve_exact_cover) | Exact cover with Algorithm X |

---

## Cookbook

Learn by example with complete, runnable solutions:

| Recipe | Technique |
|--------|-----------|
| [Traveling Salesman](Cookbook-TSP) | Multiple approaches compared |
| [Sudoku Solver](Cookbook-Sudoku) | Constraint programming |
| [Diet Problem](Cookbook-Diet-Problem) | Linear programming classic |
| [Nurse Scheduling](Cookbook-Nurse-Scheduling) | SAT encoding |
| [N-Queens](Cookbook-N-Queens) | Backtracking |
| [Graph Coloring](Cookbook-Graph-Coloring) | Constraint satisfaction |
| [Knapsack Problem](Cookbook-Knapsack) | Dynamic programming |
| [Max Flow Network](Cookbook-Max-Flow-Network) | Network optimization |
| [Resource Allocation](Cookbook-Resource-Allocation) | Linear programming |
| [Shortest Path Grid](Cookbook-Shortest-Path-Grid) | Pathfinding |
| [Job Shop Scheduling](Cookbook-Job-Shop) | CP-SAT modeling |
| [Bin Packing](Cookbook-Bin-Packing) | First-fit decreasing |
| [Assignment Problem](Cookbook-Assignment) | Hungarian algorithm |

See the [full Cookbook](Cookbook) for more examples.

---

## Category Guides

Deep dives into each optimization category:

- **[Linear & Integer Programming](Linear-&-Integer-Programming)** - Resource allocation, scheduling, production planning
- **[Constraint Programming](Constraint-Programming)** - Sudoku, N-Queens, logic puzzles
- **[Metaheuristics](Metaheuristics)** - TSP, combinatorial optimization, local search
- **[Continuous Optimization](Continuous-Optimization)** - ML training, curve fitting, gradient-based methods
- **[Pathfinding](Pathfinding)** - Shortest paths, graph traversal, mazes
- **[Network Flow & MST](Network-Flow-&-MST)** - Maximum flow, minimum cost flow, spanning trees
- **[Assignment](Assignment)** - Optimal matching, task allocation
- **[Exact Cover](Exact-Cover)** - Tiling puzzles, exact cover problems

---

## Help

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
