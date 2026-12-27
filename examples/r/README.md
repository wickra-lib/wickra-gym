# Wickra Gym examples — R

`rollout.R` runs the `momentum_discrete` episode through `wickragym` and parses each step's answer with `jsonlite::fromJSON`. The CI `examples` job installs the [R binding](../../bindings/r) from this checkout over a release build of the C library:

```bash
cargo build -p wickra-gym-c --release
R CMD INSTALL bindings/r
```

`jsonlite` has to be installed too.

## Run

```bash
Rscript examples/r/rollout.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `rollout.R` | `wkgym_new`, then `load`, `reset` with seed 42 and steps of action `2`, printing reward and running equity per step. |
