# Quick start

Three drivers, three open slots, travel time in seconds. Hungarian returns the assignment whose times add up to the smallest total.

```rust
use rumenx_assign::{minimize, Solver};

fn main() -> Result<(), rumenx_assign::Error> {
    let drivers = ["Ada", "Bo", "Chen"];
    let slots = ["North", "Center", "South"];
    let eta_seconds = [[8, 4, 7], [5, 9, 6], [6, 3, 5]];

    let assignment = minimize(&eta_seconds, Solver::Hungarian)?;
    assert_eq!(assignment.total(), 14);

    for &(driver, slot) in assignment.pairs() {
        println!(
            "{} -> {} ({}s)",
            drivers[driver], slots[slot], eta_seconds[driver][slot]
        );
    }
    Ok(())
}
```

Ada goes to Center, Bo to North, Chen to South.

| Driver | Slot | Seconds |
| --- | --- | ---: |
| Ada | Center | 4 |
| Bo | North | 5 |
| Chen | South | 5 |
| **Total** |  | **14** |

The pairs are `(row, column)` in the table you passed. Map them back onto your own records.

`assignment.guarantee()` is `Guarantee::Optimal` for Hungarian, Jonker–Volgenant, auction, and enumerate. It is `Guarantee::Heuristic` for both greedy solvers.

The same table with `Solver::Greedy` totals 15. Use that when the product rule is "take the cheapest open pair", and use Hungarian when the product rule is "minimize the whole cycle".

Next: [Solvers](Solvers), [Costs](Costs), [Examples](Examples).
