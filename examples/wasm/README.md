# Wickra Gym WASM examples

[`rollout.html`](rollout.html) runs an episode of the [WebAssembly binding](../../bindings/wasm) in the browser: its module script imports the `--target web` build from `bindings/wasm/pkg`, calls `await init()`, builds an `Env` whose only feature is `Sma(3)`, loads a short inline candle series, resets with a fixed seed, takes six steps of one action and fills a table with each step's `Sma(3)`, close and reward.

## Build

From the repository root:

```bash
wasm-pack build bindings/wasm --target web
```

## Serve

A module script and its `.wasm` load only over HTTP, never from `file://`; any static server at the repository root will do:

```bash
python -m http.server 8000      # or: npx http-server -p 8000
```

Open `http://localhost:8000/examples/wasm/rollout.html`. CI has no browser for that, so the examples job cuts the `<script type="module">` out of the page and runs `node --check` on it, which at least catches a syntax error before a reader does.

## Demos

| Demo | What it shows |
|------|---------------|
| `rollout.html` | The `init` → `Env` → `load` → `reset` → `step` sequence in a page, with the per-step table. |

## See also

- [`examples/README.md`](../README.md) — the `momentum_discrete` rollout in the other nine languages.
