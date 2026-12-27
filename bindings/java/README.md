<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Gym — a Gymnasium-compatible, microstructure-aware backtest environment with O(1) steps for fast, deterministic RL rollouts" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/ci.svg)](https://github.com/wickra-lib/wickra-gym/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-gym)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-gym)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-gym/license.svg)](https://github.com/wickra-lib/wickra-gym#license)

# Wickra Gym — Java

---

**Constant-time RL environment steps on the JVM — for Java. `org.wickra:wickra-gym` — prebuilt native library inside the jar, no JNI, no system dependencies.**

Java bindings for [wickra-gym](https://github.com/wickra-lib/wickra-gym) — a
deterministic, Gymnasium-compatible backtest environment — over the C ABI using
the Foreign Function & Memory API (FFM / Project Panama). A rollout is
byte-identical to every other language binding.

## Requirements

- Java 22+ (FFM). Run with `--enable-native-access=ALL-UNNAMED`.
- The native `wickra_gym` library on the load path. The Maven build points to the
  workspace `target/debug` via the `native.lib.dir` system property; a release
  jar bundles the library under `resources/native/<os>-<arch>/`.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-gym</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-gym:0.2.3")
```

The jar holds the `wickra_gym` library under `/native/<os>-<arch>/`; `Native.java` copies it to a temporary file on first use unless `-Dnative.lib.dir` names another directory.

### Building from this repository (contributors)

```sh
cargo build -p wickra-gym-c          # produces target/debug/wickra_gym.<ext>
mvn -q test                          # -Dnative.lib.dir=... to override the path
```

## Quick start

```java
import org.wickra.gym.Env;

String spec = """
    {"dataset_ref":"demo","symbol":"BTCUSDT",
     "observation":{"features":[{"kind":"price","field":"close"}]},
     "action_space":{"type":"discrete","n":3},
     "reward":"pnl","episode":{"max_steps":256,"warmup":0}}
    """;

String candles = java.util.stream.IntStream.range(0, 300)
    .mapToObj(i -> "{\"ts\":" + i + ",\"open\":" + (100 + i) + ",\"high\":" + (100 + i)
        + ",\"low\":" + (100 + i) + ",\"close\":" + (100 + i) + "}")
    .collect(java.util.stream.Collectors.joining(","));

try (Env env = new Env(spec)) {
    env.command("{\"cmd\":\"load\",\"candles\":[" + candles + "]}");
    String reset = env.command("{\"cmd\":\"reset\",\"seed\":0}");
    String step = env.command("{\"cmd\":\"step\",\"action\":2}");
    System.out.println(step);
}
```

`command` accepts `load`, `reset`, `step`, `spec` and `version`. Only the constructor throws on a bad spec (`IllegalArgumentException`); a step before `reset`, after `done`, or with an out-of-range action is answered with `{"ok":false,"error":"..."}` like any other result.

## Benchmark

From Java, `load` triggers the tensor build — some 48 million bars a second in the Rust core at 1 000 bars — and each `step` is an FFM downcall into a constant-time lookup ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-gym/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://gym.wickra.org/api/java>
- **Example:** [`Rollout.java`](https://github.com/wickra-lib/wickra-gym/blob/main/examples/java/src/main/java/org/wickra/gym/examples/Rollout.java) under `examples/java`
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
