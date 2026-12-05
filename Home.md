## rumenx-assign

`rumenx-assign` pairs each row of a cost table with at most one column and returns the total. You choose the solver. Your program decides what a row and a column are.

Repository: [RumenDamyanov/rust-assign](https://github.com/RumenDamyanov/rust-assign)

Crate: [rumenx-assign](https://crates.io/crates/rumenx-assign)

### Start here

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Solvers](Solvers)
- [Costs](Costs)
- [Examples](Examples)
- [Development](Development)

### One batch

A driver-balancing cycle, a dispatch wave, or a roster build is one call. Build the table from your own data, read `pairs()`, and apply them. The crate keeps no memory of the previous call.

`Solver::Hungarian` is the exact default. `Solver::Greedy` and `Solver::GreedyByRow` are explicit cheaper rules. See [Examples](Examples) for the numbers behind a few real batches.
