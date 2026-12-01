<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Gym — a Gymnasium-compatible, microstructure-aware backtest environment with O(1) steps for fast, deterministic RL rollouts" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/ci.svg)](https://github.com/wickra-lib/wickra-gym/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-gym)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-gym-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/license.svg)](https://github.com/wickra-lib/wickra-gym#license)

# Wickra Gym — Go

---

**Seeded RL rollouts over a precomputed feature tensor — for Go. `go get github.com/wickra-lib/wickra-gym-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

Go bindings for [wickra-gym](https://github.com/wickra-lib/wickra-gym) — a
deterministic, Gymnasium-compatible backtest environment — over the C ABI via
cgo. A rollout is byte-identical to every other language binding.

## Install

```bash
go get github.com/wickra-lib/wickra-gym-go
```

The release workflow publishes this directory as the standalone `wickra-gym-go` module, with `include/wickra_gym.h` and a prebuilt `wickra_gym` library for every supported `lib/<goos>_<goarch>/`; a C compiler for cgo is the one thing you add. The rpath finds the library on Linux and macOS, while a Windows executable needs `wickra_gym.dll` beside it or on `PATH`.

### Building from this repository (contributors)

In the repository, `lib/<goos>_<goarch>/` is git-ignored and starts empty; put a library built from this checkout there before `go build` or `go test` — on Linux x86-64:

```bash
cargo build -p wickra-gym-c --release
mkdir -p bindings/go/lib/linux_amd64
cp target/release/libwickra_gym.so bindings/go/lib/linux_amd64/
```

With that directory on the loader path, `go test ./...` here runs the env, golden and streaming tests.

## Quick start

```go
package main

import (
	"encoding/json"
	"fmt"

	wickra "github.com/wickra-lib/wickra-gym/bindings/go"
)

func main() {
	spec := `{"dataset_ref":"demo","symbol":"BTCUSDT",
	  "observation":{"features":[{"kind":"price","field":"close"}]},
	  "action_space":{"type":"discrete","n":3},
	  "reward":"pnl","episode":{"max_steps":256,"warmup":0}}`

	env, err := wickra.New(spec)
	if err != nil {
		panic(err)
	}
	defer env.Free()

	candles := make([]map[string]float64, 300)
	for i := range candles {
		p := 100.0 + float64(i)
		candles[i] = map[string]float64{"ts": float64(i), "open": p, "high": p, "low": p, "close": p}
	}
	load, _ := json.Marshal(map[string]any{"cmd": "load", "candles": candles})
	env.Command(string(load))

	reset, _ := env.Command(`{"cmd":"reset","seed":0}`)
	fmt.Println(reset)
	step, _ := env.Command(`{"cmd":"step","action":2}`)
	fmt.Println(step)
}
```

`Command` takes `load`, `reset`, `step`, `spec` or `version`. `New` returns an `error` for a spec the core rejects; a later mistake — no `load` yet, a step past the episode end, an action the space lacks — is no Go `error` but an answer reading `{"ok":false,"error":"..."}`.

### Header

`include/wickra_gym.h` is a copy of the canonical C ABI header
(`bindings/c/include/wickra_gym.h`); CI fails if the two drift.

## Benchmark

Go reaches the core's speed through two cgo calls per command: on `load`, 1 000 bars become a feature tensor in about 20.6 µs, and every `step` afterwards only reads a row ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-gym/blob/main/BENCHMARKS.md)).

## Documentation

- **Go API page:** <https://gym.wickra.org/api/go>
- **Example:** [`examples/go/rollout.go`](https://github.com/wickra-lib/wickra-gym/blob/main/examples/go/rollout.go)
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
