# Security Policy

`wickra-gym` turns a candle dataset and an `EnvSpec` into a reinforcement-learning
environment and steps through it. It places no orders, holds no secrets and opens no
connection in its default build. What an attacker can reach is the JSON it parses:
the spec, the candles of `load` and the action of `step`. See
[THREAT_MODEL.md](THREAT_MODEL.md) for the assets and the trust boundary.

## Supported versions

Security fixes are applied to the latest released version, `0.2.3`, only; please
upgrade to the newest release before reporting an issue.

| Version | Supported |
|---------|-----------|
| 0.2.3 (latest) | ✅ |

## Reporting a vulnerability

Please report suspected vulnerabilities privately via GitHub's
[security advisories](https://github.com/wickra-lib/wickra-gym/security/advisories/new)
form rather than a public issue. You will have an
acknowledgement within 5 working days.

A trajectory that differs between two languages or two runs for the same seed and the
same actions counts as a security defect here, because the determinism is what the
library is for. Please send the spec, the candles, the seed and both trajectories.

## Scope

In scope: memory-safety faults and panics that untrusted input can cause at the C ABI
or WASM boundary, and any divergence of a trajectory for identical input.

Out of scope: whether an agent trained here makes money, third-party registries, and
the memory or time of an input as large as the caller made it.

## Checking a release file

```bash
gh attestation verify <file> --repo wickra-lib/wickra-gym
```

It works for the crates, the wheels and sdist, the NuGet package, the jar and the C
ABI archives. For what a good answer looks like, for the npm packages and the signed
tag, and for how the dependencies are kept, see
[Releases and supply chain](https://docs.wickra.org/Releases-and-Supply-Chain).
