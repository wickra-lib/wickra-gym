# Wickra Gym examples — C#

`Rollout/Program.cs` opens an `Env` from the [C# binding](../../bindings/csharp) with `using var`, loads `momentum_discrete` and its 30 candles, resets with seed 42 and steps action `2` until the episode truncates, reading every answer with `System.Text.Json`. The project references the binding, whose `DllResolver` looks for the C library in the Cargo `target/` tree as well, so a release build of it is all that is missing:

```bash
cargo build -p wickra-gym-c --release
```

## Run

From the repository root, the command of the CI `examples` job:

```bash
dotnet run --project examples/csharp/Rollout
```

## The examples

| Example | What it does |
|---------|--------------|
| `Rollout/Program.cs` | One `JsonDocument` per `step` answer, reward and equity printed with the same numbers as the Python rollout. |
