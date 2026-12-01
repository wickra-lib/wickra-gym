# Wickra Gym examples — Go

`rollout.go` drives the `momentum_discrete` episode through the [Go binding](../../bindings/go): `load`, `reset` with seed 42, then action `2` until truncation, each answer decoded with `json.Unmarshal`. Its module resolves the binding from this checkout, so cgo links whatever library sits in `bindings/go/lib/<goos>_<goarch>/` — stage one first (Linux x86-64 shown):

```bash
cargo build -p wickra-gym-c --release
mkdir -p bindings/go/lib/linux_amd64
cp target/release/libwickra_gym.so bindings/go/lib/linux_amd64/
```

## Run

From the repository root, as the CI `examples` job runs it:

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `rollout.go` | Prints the reset observation and, per step, reward, running equity and the two done flags. |
