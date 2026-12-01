<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Gym — a Gymnasium-compatible, microstructure-aware backtest environment with O(1) steps for fast, deterministic RL rollouts" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/ci.svg)](https://github.com/wickra-lib/wickra-gym/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-gym)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/license.svg)](https://github.com/wickra-lib/wickra-gym#license)

# Wickra Gym — R

---

**Reinforcement-learning rollouts over candle data, inside R — for R. `install.packages("wickragym", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

R bindings for [wickra-gym](https://github.com/wickra-lib/wickra-gym) — a
deterministic, Gymnasium-compatible backtest environment — over the C ABI, via
R's `.Call` interface. A rollout is byte-identical to every other language
binding.

## Install

From r-universe:

```r
install.packages("wickragym", repos = "https://wickra-lib.r-universe.dev")
```

On install, `configure` fetches the `wickra-gym-c` archive of this exact version from the GitHub release (base R's `download.file`, retried for about two minutes) and bundles the library with the package; the `.Call` glue still needs a C compiler, Rtools on Windows. To use a library built from a checkout instead, set both directories before installing:

```sh
export WKGYM_INC=/path/to/wickra-gym/bindings/c/include
export WKGYM_LIB=/path/to/wickra-gym/target/release   # holds libwickra_gym.*
R CMD INSTALL bindings/r
```

Such a local library is found at run time through `LD_LIBRARY_PATH` (Linux), `DYLD_LIBRARY_PATH` (macOS) or `PATH` (Windows).

## Quick start

```r
library(wickragym)

spec <- paste0(
  '{"dataset_ref":"demo","symbol":"BTCUSDT",',
  '"observation":{"features":[{"kind":"price","field":"close"}]},',
  '"action_space":{"type":"discrete","n":3},',
  '"reward":"pnl","episode":{"max_steps":256,"warmup":0}}'
)

env <- wkgym_new(spec)

candles <- paste0(
  '[', paste(vapply(0:299, function(i) {
    p <- 100 + i
    sprintf('{"ts":%d,"open":%f,"high":%f,"low":%f,"close":%f}', i, p, p, p, p)
  }, character(1)), collapse = ","), ']'
)
wkgym_command(env, paste0('{"cmd":"load","candles":', candles, '}'))

reset <- wkgym_command(env, '{"cmd":"reset","seed":0}')
step  <- wkgym_command(env, '{"cmd":"step","action":2}')
cat(step, "\n")
```

`wkgym_command` understands `load`, `reset`, `step`, `spec` and `version`. A bad spec stops `wkgym_new` with an R error; an R session that steps too early, too late or with an unknown action gets a string reading `{"ok":false,"error":"..."}` back instead.

## Benchmark

In R the expensive call is `load`, which builds the feature tensor — about 39 million bars a second in Rust at 100 000 bars; each `step` after it is a `.Call` into a row lookup ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-gym/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://gym.wickra.org/api/r>
- **Example:** [`examples/r/rollout.R`](https://github.com/wickra-lib/wickra-gym/blob/main/examples/r/rollout.R)
- **Repository:** <https://github.com/wickra-lib/wickra-gym>

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-gym/blob/main/SECURITY.md>.

## Disclaimer

`wickra-gym` is research and engineering tooling, not financial advice. A trained
agent's backtested performance says nothing about future returns; markets carry
risk and you are responsible for your own decisions. `wickra-gym` is free
software you run yourself: no hosted service, no data collection, no warranty.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-gym/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-gym/blob/main/LICENSE-MIT) at your option.
