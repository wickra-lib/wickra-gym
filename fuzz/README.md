# Fuzzing Wickra Gym

Four [`cargo-fuzz`](https://rust-fuzz.github.io/book/cargo-fuzz.html) targets aimed at what an outside caller can feed wickra-gym: a spec, a command string, a candle series for the tensor build, and a stream of actions. They need nightly Rust.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01
```

`ci.yml` pins `nightly-2026-07-01` for its fuzz job: after a rolling nightly crashed the compiler in codegen, the date became one every Wickra repository changes in step.

## Targets

| Target | What it exercises |
| --- | --- |
| `spec_parse` | Spec parsing/validation. |
| `command_json` | The FFI command boundary — the surface every language binding forwards verbatim. |
| `tensor_build` | The feature-tensor precompute. |
| `step_sequence` | A loaded, reset environment driven by an arbitrary action stream, one action per input byte; stepping past the episode end must be an error, not a crash. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu command_json
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu tensor_build
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu step_sequence
```

A target runs until it hits a crash or you stop it. CI gives each of the four 30 seconds, like this:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse -- -max_total_time=30
```

For wickra-gym, a pass means: a spec that does not parse or validate is an `Err`, a bad command or an action outside the space is an `{"ok":false,...}` answer from `command_json`, any candle series either builds a tensor or is refused, and no byte sequence of actions makes a step panic.
