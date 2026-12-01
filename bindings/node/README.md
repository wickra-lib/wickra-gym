<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Gym — a Gymnasium-compatible, microstructure-aware backtest environment with O(1) steps for fast, deterministic RL rollouts" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/ci.svg)](https://github.com/wickra-lib/wickra-gym/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-gym)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/npm.svg)](https://www.npmjs.com/package/wickra-gym)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/license.svg)](https://github.com/wickra-lib/wickra-gym#license)

# Wickra Gym — Node.js

---

**A trading-RL environment with constant-time steps — for Node.js. `npm install wickra-gym` — prebuilt native binary, no system dependencies.**

A deterministic, Gymnasium-compatible backtest environment, powered by Rust. The
whole candle dataset is precomputed once into a fixed feature tensor, so each
`step` is a constant-time array index — and the same spec, data, seed and actions
produce a byte-identical trajectory across every language binding.

## Install

```bash
npm install wickra-gym
```

Of the six `wickra-gym-<platform>` packages listed as optional dependencies (`wickra-gym-darwin-arm64`, `wickra-gym-linux-x64-gnu`, `wickra-gym-win32-x64-msvc` …), npm installs the one for your machine; Node 22 or newer.

## Quick start

```js
const { Env } = require('wickra-gym')

const spec = JSON.stringify({
  dataset_ref: 'demo',
  symbol: 'BTCUSDT',
  observation: { features: [
    { kind: 'price', field: 'close' },
    { kind: 'indicator', name: 'Rsi', params: [14] },
  ] },
  action_space: { type: 'discrete', n: 3 },
  reward: 'pnl',
  episode: { max_steps: 256, warmup: 14 },
})

const candles = Array.from({ length: 300 }, (_, i) => ({
  ts: i, open: 100 + i, high: 100 + i, low: 100 + i, close: 100 + i,
}))

const env = new Env(spec)
env.command(JSON.stringify({ cmd: 'load', candles }))
const reset = JSON.parse(env.command(JSON.stringify({ cmd: 'reset', seed: 0 })))
const step = JSON.parse(env.command(JSON.stringify({ cmd: 'step', action: 2 })))
console.log(step.reward, step.terminated)
```

`env.command` takes one JSON string per call — `load` the candles, `reset` with a seed, `step` with an action, or ask for the `spec` or `version`. `new Env(spec)` throws if the core rejects the spec; after that nothing throws: stepping before `reset`, past the end of the episode or with an action the space does not have returns `{"ok":false,"error":"..."}`.

### Determinism

`spec`, `data`, `seed` and the action sequence fully determine a byte-identical
`{reset, trajectory}`. See the [main repository](https://github.com/wickra-lib/wickra-gym)
for the observation and reward semantics.

## Benchmark

A `step` in the Rust core only reads one tensor row — 100 of them plus a `reset` take about 43 µs ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-gym/blob/main/BENCHMARKS.md)) — so what remains per step in Node is building the command string and `JSON.parse` of the answer.

## Documentation

- **Node.js API page:** <https://gym.wickra.org/api/node>
- **Example:** [`examples/node/rollout.js`](https://github.com/wickra-lib/wickra-gym/blob/main/examples/node/rollout.js) runs the `momentum_discrete` spec over its candle dataset with a fixed long policy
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
