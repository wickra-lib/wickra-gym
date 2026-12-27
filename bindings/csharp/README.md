<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Gym — a Gymnasium-compatible, microstructure-aware backtest environment with O(1) steps for fast, deterministic RL rollouts" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/ci.svg)](https://github.com/wickra-lib/wickra-gym/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-gym)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/nuget.svg)](https://www.nuget.org/packages/Wickra.Gym)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/license.svg)](https://github.com/wickra-lib/wickra-gym#license)

# Wickra Gym — C#

---

**A Gymnasium-style backtest environment for .NET reinforcement learning — for C#. `dotnet add package Wickra.Gym` — prebuilt native library, no system dependencies.**

.NET bindings for [`wickra-gym`](https://github.com/wickra-lib/wickra-gym) over
the C ABI hub, via source-generated P/Invoke. Build an `Env` from a spec JSON,
drive it with command JSON and read back observations and rewards — the same
protocol the CLI and every other binding speak, returning the same bytes.

## Install

```bash
dotnet add package Wickra.Gym
```

`Wickra.Gym` carries the C library per runtime identifier under `runtimes/<rid>/native/`. `DllResolver` loads it from there, from the app directory or from `PATH`, and only accepts a library that exports `wickra_gym_version`, so a different `wickra_gym` on the path is skipped. The package targets .NET 8 or later.

## Quick start

```csharp
using Wickra.Gym;

const string spec = """
{"dataset_ref":"demo","symbol":"BTCUSDT",
 "observation":{"features":[{"kind":"indicator","name":"Rsi","params":[14]},
                            {"kind":"price","field":"close"}]},
 "action_space":{"type":"discrete","n":3},
 "reward":"pnl","episode":{"max_steps":256,"warmup":15}}
""";

var candles = string.Join(",", Enumerable.Range(0, 300).Select(i =>
    $$"""{"ts":{{i}},"open":{{100 + i}},"high":{{100 + i}},"low":{{100 + i}},"close":{{100 + i}}}"""));

using var env = new Env(spec);
env.Command($$"""{"cmd":"load","candles":[{{candles}}]}""");
string reset = env.Command("""{"cmd":"reset","seed":7}""");
string step = env.Command("""{"cmd":"step","action":2.0}""");
Console.WriteLine(step);   // reward 1: long, and the close rose by one
```

The dataset is precomputed once into a fixed feature tensor, so every `step` is a
pure array index and a `(seed, policy)` pair fully determines the trajectory — in
this binding exactly as in the other nine.

`episode.warmup` must be at least the longest lookback the observation's
indicators declare: below it a column is `0.0` because nothing has been produced
yet, which an agent cannot tell from a market reading of zero. A spec below the
floor is refused rather than run. An indicator that reads an order book or a
funding print needs bars that carry them, and is likewise refused rather than
answered with a column of constant zeros.

## Benchmark

A rollout in C# is one `load` — the tensor build, about 2.58 ms for 100 000 bars in Rust — and then cheap `step` commands, each a P/Invoke into a row lookup; 100 steps and a reset take about 43 µs in the core ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-gym/blob/main/BENCHMARKS.md)).

## Documentation

- **C# API page:** <https://gym.wickra.org/api/csharp>
- **NuGet package:** [Wickra.Gym](https://www.nuget.org/packages/Wickra.Gym)
- **Example:** [`examples/csharp/Rollout/Program.cs`](https://github.com/wickra-lib/wickra-gym/blob/main/examples/csharp/Rollout/Program.cs)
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
