# Examples

Each example is one batch. Names, maps, and queues stay in your code. The crate sees a cost table and returns pairs.

Runnable copies live in `examples/`: `driver_balancing`, `courier_dispatch`, `taxi_fleet`, `shift_roster`, and `machine_jobs`. The totals below are the ones `tests/cases.rs` checks.

**On this page**

- [Driver balancing](Examples#driver-balancing)
- [Couriers and forbidden orders](Examples#couriers-and-forbidden-orders)
- [Taxis when requests outnumber cars](Examples#taxis-when-requests-outnumber-cars)
- [Shift roster](Examples#shift-roster)
- [Machines and jobs](Examples#machines-and-jobs)
- [Clinic rooms](Examples#clinic-rooms)
- [Warehouse aisles](Examples#warehouse-aisles)
- [Reviewers in seniority order](Examples#reviewers-in-seniority-order)
- [A cost computed from coordinates](Examples#a-cost-computed-from-coordinates)
- [Comparing every solver](Examples#comparing-every-solver)
- [What you do with the pairs](Examples#what-you-do-with-the-pairs)

---

## Driver balancing

Idle drivers and open slots. The cost is ETA in seconds. Hungarian minimizes the sum for this cycle. Greedy takes the single cheapest pair first.

|  | North | Center | South |
| --- | ---: | ---: | ---: |
| Ada | 8 | 4 | 7 |
| Bo | 5 | 9 | 6 |
| Chen | 6 | 3 | 5 |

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

| Solver | Total | Plan |
| --- | ---: | --- |
| Hungarian | 14 | Ada–Center 4, Bo–North 5, Chen–South 5 |
| Greedy | 15 | Chen–Center 3, Bo–North 5, Ada–South 7 |

> Greedy takes the cheapest cell. Hungarian takes the cheapest complete plan. On this cycle that gap is one second.

Run the same numbers with `cargo run --example driver_balancing`. The next cycle builds a new table from whoever is free then. Previous pairs are not an input.

---

## Couriers and forbidden orders

Three couriers, three orders. The bike cannot take the catering order, so that cell is `None`. The solver does not know about vehicle classes. Your code writes `None` when the class, the distance cap, or the load says the pair is impossible.

|  | Noodles | Catering | Pharmacy |
| --- | ---: | ---: | ---: |
| Bike | 10 | forbidden | 12 |
| Car | 7 | 9 | 8 |
| Scooter | 15 | 6 | 11 |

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
```

| Courier | Order | Minutes |
| --- | --- | ---: |
| Bike | Noodles | 10 |
| Car | Pharmacy | 8 |
| Scooter | Catering | 6 |
| **Total** |  | **24** |

Jonker–Volgenant and auction return the same total.

---

## Taxis when requests outnumber cars

Two free cars, three requests. The table is 2×3. Both cars are assigned. One request stays in `unassigned_cols()`.

|  | Station | Hospital | Airport |
| --- | ---: | ---: | ---: |
| Car 12 | 4 | 8 | 6 |
| Car 40 | 9 | 3 | 7 |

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

| Car | Request | Minutes |
| --- | --- | ---: |
| Car 12 | Station | 4 |
| Car 40 | Hospital | 3 |
| — | Airport | waiting |

> Sending car 12 to the airport and car 40 to the hospital would total 9.

---

## Shift roster

Workers score shifts. A high score is a shift they want. Maximize the sum.

|  | Morning | Afternoon | Night |
| --- | ---: | ---: | ---: |
| Nia | 9 | 2 | 7 |
| Omar | 4 | 8 | 3 |
| Priya | 6 | 5 | 8 |

```rust
use rumenx_assign::{maximize, Solver};

let preference = [[9, 2, 7], [4, 8, 3], [6, 5, 8]];
let assignment = maximize(&preference, Solver::Hungarian)?;
assert_eq!(assignment.total(), 25);
assert_eq!(assignment.pairs(), &[(0, 0), (1, 1), (2, 2)]);
```

| Worker | Shift | Points |
| --- | --- | ---: |
| Nia | Morning | 9 |
| Omar | Afternoon | 8 |
| Priya | Night | 8 |
| **Total** |  | **25** |

`total()` is 25 in the points you stored. It is not a negated working value.

---

## Machines and jobs

Setup cost for four machines and four jobs. The optimal total is 140.

|  | Bracket | Shaft | Plate | Housing |
| --- | ---: | ---: | ---: | ---: |
| Lathe | 82 | 83 | 69 | 92 |
| Press | 77 | 37 | 49 | 92 |
| Welder | 11 | 69 | 5 | 86 |
| Mill | 8 | 9 | 98 | 23 |

```rust
use rumenx_assign::{minimize, Solver};

let setup = [
    [82, 83, 69, 92],
    [77, 37, 49, 92],
    [11, 69, 5, 86],
    [8, 9, 98, 23],
];
let assignment = minimize(&setup, Solver::default())?;
assert_eq!(assignment.total(), 140);
assert_eq!(assignment.pairs(), &[(0, 2), (1, 1), (2, 0), (3, 3)]);
```

| Machine | Job | Setup |
| --- | --- | ---: |
| Lathe | Plate | 69 |
| Press | Shaft | 37 |
| Welder | Bracket | 11 |
| Mill | Housing | 23 |
| **Total** |  | **140** |

---

## Clinic rooms

Three doctors, two rooms. The cost is overtime minutes. One doctor has no room.

|  | Room A | Room B |
| --- | ---: | ---: |
| Doctor 0 | 12 | 30 |
| Doctor 1 | 18 | 10 |
| Doctor 2 | 25 | 8 |

```rust
use rumenx_assign::{minimize, Solver};

let overtime = [[12, 30], [18, 10], [25, 8]];
let assignment = minimize(&overtime, Solver::JonkerVolgenant)?;
assert_eq!(assignment.total(), 20);
assert_eq!(assignment.pairs(), &[(0, 0), (2, 1)]);
assert_eq!(assignment.unassigned_rows(), &[1]);
```

| Doctor | Room | Minutes |
| --- | --- | ---: |
| Doctor 0 | A | 12 |
| Doctor 2 | B | 8 |
| Doctor 1 | — | unassigned |
| **Total** |  | **20** |

> Giving room B to doctor 1 instead would total 22.

The name of the unassigned doctor is `doctors[assignment.unassigned_rows()[0]]` in your code.

---

## Warehouse aisles

Three pickers, three aisles, walking distance. The best plan is the identity: total 8.

|  | Aisle 0 | Aisle 1 | Aisle 2 |
| --- | ---: | ---: | ---: |
| Picker 0 | 4 | 9 | 2 |
| Picker 1 | 8 | 3 | 7 |
| Picker 2 | 6 | 5 | 1 |

```rust
use rumenx_assign::{minimize, Solver};

let distance = [[4, 9, 2], [8, 3, 7], [6, 5, 1]];
let assignment = minimize(&distance, Solver::Auction)?;
assert_eq!(assignment.total(), 8);
assert_eq!(assignment.pairs(), &[(0, 0), (1, 1), (2, 2)]);
```

Auction, Hungarian, and Jonker–Volgenant share this total. The example uses auction to show that the call site does not change.

---

## Reviewers in seniority order

Rows are reviewers, already sorted by seniority. Columns are papers. A higher score is a better fit.

`Solver::GreedyByRow` gives the first reviewer their favorite remaining paper, then the next reviewer. Hungarian maximizes the sum, so a junior reviewer can receive a paper a senior reviewer also liked when that raises the total.

|  | Paper 0 | Paper 1 | Paper 2 |
| --- | ---: | ---: | ---: |
| Senior | 3 | 5 | 9 |
| Middle | 8 | 7 | 6 |
| Junior | 9 | 2 | 1 |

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

| Rule | Total | Plan |
| --- | ---: | --- |
| Hungarian | 25 | Senior–paper 2 (9), middle–paper 1 (7), junior–paper 0 (9) |
| Greedy by row | 19 | Senior–paper 2 (9), middle–paper 0 (8), junior–paper 1 (2) |

Sort the rows before a greedy-by-row call when seniority, arrival time, or contract rank is the priority. The crate follows that order.

---

## A cost computed from coordinates

Two drivers and three slots on a grid. Manhattan distance is the cost.

|  | x | y |
| --- | ---: | ---: |
| Driver 0 | 0 | 0 |
| Driver 1 | 10 | 2 |
| Slot 0 | 1 | 0 |
| Slot 1 | 9 | 3 |
| Slot 2 | 4 | 4 |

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

---

## Comparing every solver

`Solver::ALL` is the six solvers in a stable order.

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

| Solver | Total | Guarantee |
| --- | ---: | --- |
| Hungarian | 14 | optimal |
| Jonker–Volgenant | 14 | optimal |
| Auction | 14 | optimal |
| Greedy | 15 | heuristic |
| Greedy by row | 14 | heuristic |
| Enumerate | 14 | optimal |

Greedy by row prints 14 here because walking these rows happens to pick the optimal pairs. The two greedy rules split on this table:

|  | Slot 0 | Slot 1 |
| --- | ---: | ---: |
| Row 0 | 4 | 1 |
| Row 1 | 3 | 2 |
| Row 2 | 5 | 0 |

Global greedy totals 3. Greedy by row totals 4. Hungarian totals 3.

---

## What you do with the pairs

```rust
for &(driver, slot) in assignment.pairs() {
    dispatch(&drivers[driver], &slots[slot]);
}
for &slot in assignment.unassigned_cols() {
    hold_for_next_cycle(&slots[slot]);
}
```

`dispatch` and `hold_for_next_cycle` are yours. They can write a database row, notify a phone, or leave the order in a queue.
