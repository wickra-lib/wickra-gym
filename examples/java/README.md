# Wickra Gym examples — Java

`Rollout.java` (under `src/main/java/org/wickra/gym/examples/`) runs the `momentum_discrete` episode through the [Java binding](../../bindings/java) and pulls reward and flags out of each answer with `java.util.regex`, so the example needs no JSON library. `exec:exec` in its `pom.xml` starts a fresh JVM, which carries the native-access flag and `-Dnative.lib.dir`; the CI job points that at a release build:

```bash
cargo build -p wickra-gym-c --release
```

## Run

From the repository root, JDK 22 or newer:

```bash
mvn -f bindings/java/pom.xml -q install -DskipTests
mvn -f examples/java/pom.xml -q compile exec:exec  -Dnative.lib.dir="$PWD/target/release"
```

## The examples

| Example | What it does |
|---------|--------------|
| `Rollout.java` | `try`-with-resources around an `Env`, `load`, `reset` with seed 42, then action `2` until the episode truncates. |
