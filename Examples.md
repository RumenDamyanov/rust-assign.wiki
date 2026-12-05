# Examples

Each example is one batch. The names, the map, and the queue live in the caller. The crate sees a cost table and returns pairs.

The runnable copies under `examples/` are `driver_balancing`, `courier_dispatch`, `taxi_fleet`, `shift_roster`, and `machine_jobs`. The totals below are the ones `tests/cases.rs` checks.

## Driver balancing

Idle drivers and open slots. The cost is ETA in seconds. Hungarian minimizes the sum for this cycle. Greedy takes the single cheapest pair first, which is a different product rule.

```text
        North  Center  South
Ada        8      4      7
Bo         5      9      6
Chen       6      3      5
```

```rust
use rumenx_assign::{minimize, Solver};

let drivers = ["Ada", "Bo", "Chen"];
let slots = ["North", "Center", "South"];
let eta_seconds = [[8, 4, 7], [5, 9, 6], [6, 3, 5]];

let optimal = minimize(&eta_seconds, Solver::Hungarian)?;
let greedy = minimize(&eta_seconds, Solver::Greedy)?;

assert_eq!(optimal.total(), 14);
assert_eq!(optimal.pairs(), &[(0, 1), (1, 0), (2, 2)]);
assert_eq!(greedy.total(), 15);
assert_eq!(greedy.pairs(), &[(0, 2), (1, 0), (2, 1)]);

for &(driver, slot) in optimal.pairs() {
    println!(
        "{} -> {} ({}s)",
        drivers[driver], slots[slot], eta_seconds[driver][slot]
    );
}
```

Hungarian: Ada–Center 4, Bo–North 5, Chen–South 5.

Greedy sees Chen–Center at 3 seconds and takes it. Bo then takes North (5) and Ada is left with South (7). The cycle is one second slower, and the reason is visible: the first pair was the cheapest cell, not the cheapest complete plan.

Run the same numbers with `cargo run --example driver_balancing`.

A live service repeats this. Each cycle rebuilds the table from drivers who are free now and slots that are open now. Previous pairs are not an input.

## Couriers and forbidden orders

Three couriers, three orders. The bike cannot take the catering order, so that cell is `None`. The solver does not know about vehicle classes. Your code writes `None` when the class, the distance cap, or the load says the pair is impossible.

```rust
use rumenx_assign::{minimize, Solver};

let couriers = ["bike", "car", "scooter"];
let orders = ["noodles", "catering", "pharmacy"];
let eta_minutes = [
    [Some(10), None, Some(12)],
    [Some(7), Some(9), Some(8)],
    [Some(15), Some(6), Some(11)],
];

let assignment = minimize(&eta_minutes, Solver::Hungarian)?;
assert_eq!(assignment.total(), 24);
assert_eq!(assignment.pairs(), &[(0, 0), (1, 2), (2, 1)]);

for &(courier, order) in assignment.pairs() {
    println!(
        "{} -> {} ({} min)",
        couriers[courier],
        orders[order],
        eta_minutes[courier][order].unwrap()
    );
}
```

Bike takes noodles (10), car takes pharmacy (8), scooter takes catering (6). The forbidden cell is unused. Jonker–Volgenant and auction return the same total of 24.

## Taxis when requests outnumber cars

Two free cars, three requests. The table is 2×3. Both cars are assigned. One request stays in `unassigned_cols()` for the next cycle or for a surge decision that is not this crate's job.

```text
            station  hospital  airport
car 12         4        8         6
car 40         9        3         7
```

```rust
use rumenx_assign::{minimize, Solver};

let requests = ["station", "hospital", "airport"];
let eta_minutes = [[4, 8, 6], [9, 3, 7]];

let assignment = minimize(&eta_minutes, Solver::Hungarian)?;
assert_eq!(assignment.total(), 7);
assert_eq!(assignment.pairs(), &[(0, 0), (1, 1)]);
assert_eq!(assignment.unassigned_cols(), &[2]);

println!("still waiting: {}", requests[assignment.unassigned_cols()[0]]);
```

Car 12 takes the station (4). Car 40 takes the hospital (3). The airport stays unassigned. Sending car 12 to the airport and car 40 to the hospital would total 9, which is worse.

## Shift roster

Workers score shifts. A high score is a shift they want. Maximize the sum.

```text
        morning  afternoon  night
Nia         9        2        7
Omar        4        8        3
Priya       6        5        8
```

```rust
use rumenx_assign::{maximize, Solver};

let preference = [[9, 2, 7], [4, 8, 3], [6, 5, 8]];
let assignment = maximize(&preference, Solver::Hungarian)?;
assert_eq!(assignment.total(), 25);
assert_eq!(assignment.pairs(), &[(0, 0), (1, 1), (2, 2)]);
```

Nia works the morning (9), Omar the afternoon (8), Priya the night (8). `total()` is 25 in the same points you stored. It is not a negated internal score.

## Machines and jobs

Setup cost for four machines and four jobs. This is the classic 4×4 whose optimal total is 140.

```rust
use rumenx_assign::{minimize, Solver};

let setup = [
    [82, 83, 69, 92],
    [77, 37, 49, 92],
    [11, 69, 5, 86],
    [8, 9, 98, 23],
];
let assignment = minimize(&setup, Solver::default())?;
assert_eq!(assignment.solver(), Solver::Hungarian);
assert_eq!(assignment.total(), 140);
assert_eq!(assignment.pairs(), &[(0, 2), (1, 1), (2, 0), (3, 3)]);
```

Machine 0 does job 2 (69), machine 1 does job 1 (37), machine 2 does job 0 (11), machine 3 does job 3 (23).

## Clinic rooms

Three doctors, two rooms, overtime minutes if that doctor takes that room. One doctor will have no room.

```text
        room A  room B
Dr 0       12      30
Dr 1       18      10
Dr 2       25       8
```

```rust
use rumenx_assign::{minimize, Solver};

let overtime = [[12, 30], [18, 10], [25, 8]];
let assignment = minimize(&overtime, Solver::JonkerVolgenant)?;
assert_eq!(assignment.total(), 20);
assert_eq!(assignment.pairs(), &[(0, 0), (2, 1)]);
assert_eq!(assignment.unassigned_rows(), &[1]);
```

Doctor 0 takes room A (12). Doctor 2 takes room B (8). Doctor 1 is unassigned. Giving room B to doctor 1 instead would total 22.

The name of the unassigned doctor is `doctors[assignment.unassigned_rows()[0]]` in your code.

## Warehouse aisles

Three pickers, three aisles, walking distance. The best plan happens to be the identity: each picker takes the aisle in the same index, total 8.

```rust
use rumenx_assign::{minimize, Solver};

let distance = [[4, 9, 2], [8, 3, 7], [6, 5, 1]];
let assignment = minimize(&distance, Solver::Auction)?;
assert_eq!(assignment.total(), 8);
assert_eq!(assignment.pairs(), &[(0, 0), (1, 1), (2, 2)]);
```

Auction, Hungarian, and Jonker–Volgenant share this total. The example uses auction only to show that the call site does not change.

## Reviewers in seniority order

Rows are reviewers, already sorted by seniority. Columns are papers. The cell is a fit score, and a higher score is better.

`Solver::GreedyByRow` gives the first reviewer their favorite remaining paper, then the next reviewer, and so on. That is the seniority rule. Hungarian maximizes the sum instead, so a junior reviewer can receive a paper the senior reviewer also liked when that raises the total.

```text
           paper 0  paper 1  paper 2
senior         3        5        9
middle         8        7        6
junior         9        2        1
```

```rust
use rumenx_assign::{maximize, Solver};

let fit = [[3, 5, 9], [8, 7, 6], [9, 2, 1]];

let fair_sum = maximize(&fit, Solver::Hungarian)?;
assert_eq!(fair_sum.total(), 25);
assert_eq!(fair_sum.pairs(), &[(0, 2), (1, 1), (2, 0)]);

let seniority = maximize(&fit, Solver::GreedyByRow)?;
assert_eq!(seniority.total(), 19);
assert_eq!(seniority.pairs(), &[(0, 2), (1, 0), (2, 1)]);
```

Hungarian: senior takes paper 2 (9), middle takes paper 1 (7), junior takes paper 0 (9). Total 25.

Seniority order: senior still takes paper 2 (9), middle then takes paper 0 (8), junior is left with paper 1 (2). Total 19.

Both results are useful. They answer different questions. The enum is how you say which question this batch is asking. Sort the rows before a greedy-by-row call if seniority, arrival time, or contract rank is the priority. The crate will follow that order and will not invent one.

## A cost computed from coordinates

Two drivers and three slots on a grid. Manhattan distance is the cost. There is no need to store the matrix if the coordinates already exist.

```rust
use rumenx_assign::{cost_fn, minimize, Solver};

let drivers = [(0i32, 0i32), (10, 2)];
let slots = [(1i32, 0i32), (9, 3), (4, 4)];
let costs = cost_fn(drivers.len(), slots.len(), |driver, slot| {
    let (x0, y0) = drivers[driver];
    let (x1, y1) = slots[slot];
    Some((x0 - x1).abs() + (y0 - y1).abs())
});

let assignment = minimize(&costs, Solver::Hungarian)?;
assert_eq!(assignment.total(), 3);
assert_eq!(assignment.pairs(), &[(0, 0), (1, 1)]);
assert_eq!(assignment.unassigned_cols(), &[2]);
```

The distances are `1, 12, 8` and `11, 2, 8`. Driver 0 takes slot 0 (1). Driver 1 takes slot 1 (2). Slot 2 stays open. The total is 3.

Return `None` from the closure when a driver is too far, or the slot needs a vehicle the driver does not have.

## Comparing every solver

`Solver::ALL` is the six solvers in a stable order. Exact ones share the total. Greedy ones may not, and their guarantee says so.

```rust
use rumenx_assign::{solve, Objective, Solver};

let eta = [[8, 4, 7], [5, 9, 6], [6, 3, 5]];

for solver in Solver::ALL {
    let assignment = solve(&eta, Objective::Minimize, solver)?;
    println!(
        "{:<16} {:>4}  {}",
        solver,
        assignment.total(),
        assignment.guarantee()
    );
}
```

On this table the three exact solvers and enumerate print 14 and `optimal`. Global greedy prints 15 and `heuristic`. Greedy by row also prints 14: walking these rows happens to pick the optimal pairs. The two greedy rules split on `[[4, 1], [3, 2], [5, 0]]`, which totals 3 for global greedy and 4 for greedy-by-row. Hungarian is 3 there as well.

## What you do with the pairs

```rust
for &(driver, slot) in assignment.pairs() {
    dispatch(&drivers[driver], &slots[slot]);
}
for &slot in assignment.unassigned_cols() {
    hold_for_next_cycle(&slots[slot]);
}
```

`dispatch` and `hold_for_next_cycle` are yours. They can write a database row, notify a phone, or leave the order in a queue. The next cycle builds a new table from whoever is free then.
