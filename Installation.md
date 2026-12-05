# Installation

Rust 1.85 or newer. The crate has no dependencies.

```toml
[dependencies]
rumenx-assign = "0.1.0-beta.1"
```

`cargo add rumenx-assign` will not select a prerelease. Pin the beta above.

```rust
use rumenx_assign::{minimize, Solver};

let assignment = minimize(&costs, Solver::Hungarian)?;
```

See [Quick start](Quick-Start).
