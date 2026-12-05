# Development

```bash
make quality
make coverage
make wiki
```

`make quality` checks `cargo fmt`, runs Clippy with warnings denied, runs the tests, and runs the examples. Coverage uses `cargo-tarpaulin`. `make audit` uses `cargo-audit`.

`tests/cases.rs` locks the totals used in the wiki. `tests/random.rs` checks that every exact solver returns the same total, including tables with forbidden pairs and both objectives.

Check the wiki pages with:

```bash
wiki/scripts/update-wiki.sh
```

`--push` publishes `wiki/pages` to the GitHub wiki. Turn the wiki on and create one page in the browser before the first push.

Publishing the crate happens from a GitHub Release whose tag matches `Cargo.toml`. See the README.

Back to [Home](Home).
