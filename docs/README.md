# Documentation

The guides to wickra-gym's spec and behaviour. They sit next to the crates because a change to how an observation column is built or a reward is computed has to update them in the same commit.

| Page | What it answers |
|------|-----------------|
| [OBSERVATIONS.md](OBSERVATIONS.md) | The shape of an `ObsSpec`: indicator, price and microstructure columns, and the order they appear in |
| [FEEDS.md](FEEDS.md) | Which indicator reads what beyond the candle, what the bar can supply, and why a spec is refused rather than answered with a column of zeros |
| [ACTIONS_REWARDS.md](ACTIONS_REWARDS.md) | The action spaces, the reward functions, and the episode fields |
| [MICROSTRUCTURE.md](MICROSTRUCTURE.md) | Order-book levels, funding and open interest as observation columns |
| [GYMNASIUM.md](GYMNASIUM.md) | The `gymnasium.Env` subclass, registration, and what it wraps |
| [Cookbook.md](Cookbook.md) | Worked environments |

Per-language API references come out of the code and are not copied into this folder: rustdoc for `wickra-gym-core`, the committed `index.d.ts` of the Node addon, the typed stubs in `wickra_gym/__init__.pyi`, and `wickra_gym.h` for C. The indicator names an `ObsSpec` uses resolve through the Wickra core, documented at <https://docs.wickra.org>.

What these pages add is what no generated reference says: what a spec field means, why the environment refuses a spec instead of filling a column with zeros, and complete example environments.

Elsewhere in the repository:

- [`../ARCHITECTURE.md`](../ARCHITECTURE.md) — crates, bindings, and where the feature tensor is built
- [`../BENCHMARKS.md`](../BENCHMARKS.md) — the rollout and `build_tensor` timings and how they were taken
- [`../golden/README.md`](../golden/README.md) — the cross-language rollouts and how to re-bless them
- [`../CONTRIBUTING.md`](../CONTRIBUTING.md) — building and testing the ten bindings before a pull request
- [`../THREAT_MODEL.md`](../THREAT_MODEL.md) — what the environment does and does not touch

## Editing the docs

[gym.wickra.org](https://gym.wickra.org) is a VitePress site built from the separate [wickra-gym-site](https://github.com/wickra-lib/wickra-gym-site) repository; changes to the website go there, changes to the pages above come with the code they describe.
