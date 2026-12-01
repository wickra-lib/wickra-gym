# Wickra Gym — C / C++ examples

Four programs against the wickra-gym C library. `rollout.c` and `rollout.cpp` play the `momentum_discrete` episode; `golden_test.c` replays every case in `golden/` and `streaming_test.c` checks that stepping through the tensor matches the batch precompute — both are `ctest` cases in CI. All include [`wickra_gym.h`](../../bindings/c/include/wickra_gym.h); `rollout.cpp` uses the move-only C++ class from [`wickra_gym.hpp`](../../bindings/c/include/wickra_gym.hpp) instead of the bare handle.

## Build the library

From the workspace root:

```sh
cargo build -p wickra-gym-c --release
```

The result in `target/release/` is `libwickra_gym.so` (Linux), `libwickra_gym.dylib` (macOS) or `wickra_gym.dll` plus the import library `wickra_gym.dll.lib` (Windows, MSVC), next to the static `libwickra_gym.a` / `wickra_gym.lib`.

## Build and run the examples

### With CMake (portable, used by CI)

CMake passes the data directory in as `DATA_DIR`, which `rollout.c` reads the spec and candles from:

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/rollout.c -DDATA_DIR=\"examples/data\" -I bindings/c/include -L target/release -lwickra_gym -lm -o rollout
LD_LIBRARY_PATH=target/release ./rollout        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/rollout.c -DDATA_DIR=\"examples/data\" -I bindings/c/include target/release/wickra_gym.dll -lm -o rollout.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `rollout.c` | Reads the spec and `candles.json` as text, builds the `load` command by string concatenation, then steps action `2` and prints each raw answer. |
| `rollout.cpp` | The same episode through the C++ wrapper, which frees the environment when it goes out of scope. |
| `golden_test.c` | For each committed `golden/<case>`: spec, candles, blessed seed and policy in, the trajectory compared byte for byte. |
| `streaming_test.c` | Proves the two-call idiom advances exactly one bar per `step`: on an inline dataset with an `Sma(3)` column, every streamed observation must equal the batch tensor's row. |

## Usage shape

`wickra_gym_new` → `load` → `reset` → `step` … → `wickra_gym_free`. Because a `step` changes the environment, the handle keeps a measured answer until it is written, so the measure-then-write pair still advances the episode by one step; the return codes are in [`bindings/c/README.md`](../../bindings/c/README.md).
