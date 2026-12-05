# Costs

A cost table has one row per agent and one column per task. The number in a cell is whatever you want optimized: seconds, cents, a preference point, a setup charge. The solver adds those numbers. It does not convert units.

## Integers

The cost type is an integer: `i8`, `i16`, `i32`, `i64`, `i128`, `u8`, `u16`, `u32`, or `u64`. Values move through `i128` while a solver runs, and the total is converted back. If the sum does not fit, the error is `TotalOverflow` and no pairs are returned.

Scale before the call.

- Travel time: milliseconds, or whole seconds.
- Money: cents.
- Preferences: points from a survey, already rounded.
- A floating ETA: multiply by 1000 and round to an integer. Do that in your code, so two exact solvers cannot disagree about a fraction.

`usize` is not a cost type. Use `u32` or `u64`.

## Shapes the call accepts

A fixed array:

```rust
let eta = [[8, 4, 7], [5, 9, 6], [6, 3, 5]];
```

A `Vec<Vec<T>>` when the size comes from the database. A `Vec<Vec<Option<T>>>`, or an array of `Option`, when some pairs are forbidden. `None` is forbidden. A normal `T` cell is allowed, including `0`.

A function, when the cost is computed from data you already hold:

```rust
use rumenx_assign::cost_fn;

let drivers = [(0, 0), (10, 2)];
let slots = [(1, 0), (9, 3), (4, 4)];
let costs = cost_fn(drivers.len(), slots.len(), |driver, slot| {
    let (x0, y0) = drivers[driver];
    let (x1, y1) = slots[slot];
    Some((x0 - x1).abs() + (y0 - y1).abs())
});
```

Return `None` from the function to forbid that pair. `solve` asks for the dimensions once, then calls the function only inside that rectangle.

Rows must share one length. A short row is `Error::Ragged`.

## Rectangular tables

Two taxis and three requests is a 2×3 table. The result assigns both taxis and leaves one request in `unassigned_cols()`. Three doctors and two rooms is a 3×2 table. One doctor stays in `unassigned_rows()`.

Exact solvers assign as many pairs as the shorter side allows, whenever the allowed cells permit it, and optimize the sum among those assignments. Greedy stops when it cannot place another pair under its rule. The unassigned lists are sorted.

An empty table, or a table with zero columns, returns no pairs and a total of `0`. The zero is the zero of the cost type.

## Forbidden pairs

A courier who cannot carry a catering order is `None` in that cell. The solver will use a real cell instead of that pair whenever a full assignment of the shorter side still exists. If every cell in a row is `None`, that row comes back unassigned.

```rust
let eta = [
    [Some(10), None, Some(12)],
    [Some(7), Some(9), Some(8)],
    [Some(15), Some(6), Some(11)],
];
```

Hungarian assigns `(0, 0)`, `(1, 2)`, `(2, 1)` for a total of 24. The forbidden catering cell for the bike is unused.

## Objective

`Objective::Minimize` is the small total: travel time, setup cost, overtime.

`Objective::Maximize` is the large total: preference points, a fit score, a bid. The number you read from `total()` is still the sum of your original cells, not a negated working value. A shift matrix of `9, 8, 8` on the chosen diagonal reports `25`.

## Limits

A side longer than 2048 is `Error::TooLarge`, raised before the square working table is allocated. Enumerate refuses a longer side above 10 with `Error::EnumerateLimit`. A cost or an intermediate price that does not fit in `i128` is `Error::CostOutOfRange`.

## Reading the result

- `pairs()` is `(row, column)`, sorted by row.
- `column_for(row)` and `row_for(column)` look up one side.
- `total()` is the sum of the original costs of `pairs()`.
- `unassigned_rows()` and `unassigned_cols()` are the indexes your next step still has to handle.
- `guarantee()` tells you whether that total is optimal.
- `solver()` is the rule that produced it.

Your types stay outside the call. Keep `Vec<Driver>` and `Vec<Slot>` next to the table, and index them with the pairs.
