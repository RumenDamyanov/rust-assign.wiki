# Solvers

Every solver takes the same table and returns the same kind of result: pairs, a total, and the rows and columns that were left unused.

| Solver | Guarantee | Bound | Use it when |
| --- | --- | --- | --- |
| Hungarian | Optimal total | O(n³) | The cycle must be the best sum. This is the default. |
| Jonker–Volgenant | Optimal total | O(n³), smaller constant | The batch is large enough that the constant matters. |
| Auction | Optimal total on integers | O(n A log(nC)) | You want the same optimum from a bidding method. |
| Greedy | Cheapest remaining pair | O(DS log DS) | The rule itself is "closest open pair first". |
| Greedy by row | Each row takes its best free column | O(DS) | Row order is a priority you already chose. |
| Enumerate | Optimal total | O(n!) | The longer side is at most 10 and you want every permutation checked. |

```rust
use rumenx_assign::{solve, Objective, Solver};

let assignment = solve(&costs, Objective::Minimize, Solver::Hungarian)?;
```

`Solver::default()` is `Solver::Hungarian`. `minimize` and `maximize` fix the objective.

## Hungarian

The Kuhn–Munkres method in its O(n³) form. Dual potentials keep every reduced cost non-negative, and each step augments the matching along a shortest path. The total is the best possible for the objective.

Use it as the default when a cycle must minimize travel time, or maximize a preference score, over the whole batch.

Kuhn published the method in 1955. Munkres gave a constructive polynomial version in 1957. The cubic running time used here is the shortest-augmenting-path form described by Tomizawa in 1971.

## Jonker–Volgenant

The same optimum, with a different preparation. Column reduction, a reduction transfer, and a short auction-like pass assign most rows before the shortest-path phase starts. The worst case is still O(n³). On dense batches it usually does less work than Hungarian.

Roy Jonker and Anton Volgenant published it in 1987. The dense and sparse searches live inside this one solver. A missing cost is already a forbidden pair, so you do not pick a sparse mode yourself.

## Auction

Dimitri Bertsekas's auction (1988). Each row bids for the column that looks best at the current prices, and a bid raises that price. Epsilon starts large and shrinks. The crate scales integer costs by `n + 1` and finishes at epsilon `1`, which makes the total optimal for those integers.

The running time is O(n A log(nC)): `A` allowed pairs, `C` the largest absolute cost. It is the exact solver to keep in mind when a later version needs parallel bidding. The result today is still a single-threaded optimal assignment.

## Greedy

Sort every allowed pair by cost, then by row, then by column. Walk that list and take a pair when both ends are free. `Objective::Maximize` sorts the largest cost first. The direct repeated scan is O(DS min(D, S)). The crate sorts once, which makes the same choices in O(DS log DS).

On the driver table below, the cheapest cell is 3. Greedy takes it and finishes at 15. Hungarian finishes at 14.

```text
        North  Center  South
Ada        8      4      7
Bo         5      9      6
Chen       6      3      5
```

Use greedy when the product rule really is "give the closest open pair to whoever is cheapest right now", and when you want that rule to be explainable one pair at a time.

## Greedy by row

Walk rows from index 0. Each row takes its best free column. Ties take the smaller column index. Row order is the priority you already chose when you built the table: senior reviewer first, earliest vehicle first, first machine in the file.

This is a different rule from global greedy. On

```text
4  1
3  2
5  0
```

global greedy totals 3 and greedy-by-row totals 4. Hungarian also totals 3.

## Enumerate

Every permutation of the square working table. The first optimum in lexicographic order of the column indexes is kept. The longer side may be at most 10, because a rectangular table is padded to a square before the permutations start. A larger side returns `Error::EnumerateLimit`. The other solvers still accept that table, up to 2048 on a side.

Enumerate exists so tests, and a small batch you want to double-check, can see the optimal total without trusting one implementation.

## Same total, different pairs

Two exact solvers can return different pairs when more than one assignment has the best total. A table of all ones has total `2` for every perfect matching of a 2×2. `Solver::Enumerate` returns `[(0, 0), (1, 1)]`. Another exact solver may return the other pair of ones. Compare totals across solvers. Compare pairs only against one named solver.

## What stays out of this list

A shortest path on a road graph produces a cost. It is not an assignment. A transportation problem moves quantities from sources to sinks. Stable matching uses preference lists from both sides. Those are different calculations. Build the cost with whatever routing you already have, then call `solve`.
