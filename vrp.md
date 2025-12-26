# solve_vrptw

**Vehicle Routing Problem with Time Windows using ALNS.**

## At a Glance

- **Category:** [Routing & Scheduling](Routing-&-Scheduling)
- **Problem Type:** Capacitated VRP with time windows
- **Complexity:** NP-hard
- **Guarantees:** None (heuristic)
- **Status:** Returns `FEASIBLE`

## When to Use

- **Delivery/pickup routing** - last-mile logistics
- **Time window constraints** - customers available only during certain hours
- **Capacity constraints** - vehicle load limits
- **Multi-vehicle routing** - coordinate multiple vehicles from depot
- **Multi-resource visits** - customers requiring synchronized arrivals

## When NOT to Use

- **Simple TSP** - use `solve_tsp` for single vehicle, no constraints
- **Exact solutions needed** - this is a metaheuristic
- **No time windows** - simpler capacitated VRP solvers may be faster
- **Arc routing** - different problem type (e.g., snow plowing routes)

## Quick Example

```python
from solvor import Customer, solve_vrptw

customers = [
    Customer(id=1, x=10, y=20, demand=5, tw_start=0, tw_end=50),
    Customer(id=2, x=30, y=10, demand=8, tw_start=10, tw_end=60),
    Customer(id=3, x=20, y=30, demand=3, tw_start=5, tw_end=40),
]

result = solve_vrptw(
    customers,
    vehicles=2,
    depot=(0, 0),
    vehicle_capacity=15,
)
print(result.solution.routes)  # [[1, 3], [2]]
```

## Signature

```python
def solve_vrptw(
    customers: list[Customer] | list[tuple],
    vehicles: int | list[Vehicle],
    depot: tuple[float, float] = (0.0, 0.0),
    *,
    vehicle_capacity: float = float("inf"),
    distance_weight: float = 1.0,
    vehicle_weight: float = 0.0,
    tw_penalty: float = 1000.0,
    capacity_penalty: float = 1000.0,
    sync_penalty: float = 10000.0,
    max_iter: int = 10000,
    max_no_improve: int = 500,
    seed: int | None = None,
    on_progress: ProgressCallback | None = None,
    progress_interval: int = 0,
) -> Result
```

## Customer Dataclass

```python
@dataclass(frozen=True)
class Customer:
    id: int
    x: float
    y: float
    demand: float = 0.0
    tw_start: float = 0.0          # Time window opens
    tw_end: float = float("inf")   # Time window closes
    service_time: float = 0.0      # Time to serve customer
    required_vehicles: int = 1     # Multi-resource: vehicles needed
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `customers` | `list[Customer]` | required | Customers to visit |
| `vehicles` | `int` or `list[Vehicle]` | required | Fleet size or vehicle specs |
| `depot` | `tuple[float, float]` | `(0, 0)` | Depot location |
| `vehicle_capacity` | `float` | `inf` | Uniform capacity (if vehicles is int) |
| `distance_weight` | `float` | `1.0` | Weight for total distance |
| `vehicle_weight` | `float` | `0.0` | Weight for vehicles used |
| `tw_penalty` | `float` | `1000.0` | Penalty per unit TW violation |
| `capacity_penalty` | `float` | `1000.0` | Penalty per unit overload |
| `max_iter` | `int` | `10000` | ALNS iterations |
| `max_no_improve` | `int` | `500` | Stop after this many non-improving |

## Multi-Resource Visits

Some customers require multiple vehicles arriving simultaneously:

```python
# Heavy delivery needing 2 trucks
Customer(id=5, x=15, y=25, demand=20, required_vehicles=2)
```

The solver synchronizes arrival times across assigned vehicles.

## ALNS Operators

**Destroy (removal):**
- `random_removal` - remove random customers
- `worst_removal` - remove high-cost customers
- `related_removal` - remove nearby clusters
- `route_removal` - remove entire routes
- `sync_removal` - remove multi-resource customers

**Repair (insertion):**
- `greedy_insertion` - cheapest feasible position
- `regret_insertion` - prioritize customers with few options
- `sync_aware_insertion` - coordinate multi-resource assignments

## Result

The result contains a `VRPState` object:

```python
state = result.solution
state.routes           # List of routes (customer IDs per vehicle)
state.arrival_times    # Arrival time at each customer
state.total_distance() # Total travel distance
state.is_feasible()    # Check if all constraints satisfied
```

## See Also

- [tabu](tabu) - Includes `solve_tsp` for simpler routing
- [lns](lns) - The underlying ALNS framework
- [job_shop](job_shop) - Related scheduling problem
