<p align="center">
  <a href="https://drums.run">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Drums-Labs/.github/main/profile/assets/drums-symbol-light.svg">
      <img src="https://raw.githubusercontent.com/Drums-Labs/.github/main/profile/assets/drums-symbol.svg" alt="Drums" width="96">
    </picture>
  </a>
</p>

<h1 align="center">Drums</h1>

<p align="center">
  <a href="https://drums.run">Website</a> ·
  <a href="https://docs.drums.run">Docs</a> ·
  <a href="https://bench.drums.run">Benchmarks</a> ·
  <a href="https://console.drums.run">Console</a>
</p>

Drums is infrastructure for training and evaluating computer-use agents. One Linux server runs hundreds of isolated
desktops that share a single running OS, so a desktop can be forked into copies, reset to a clean start in about half
a second, and scored by the task's own checker with a validity verdict attached. How we measured that, and what we
haven't measured yet, is on [bench.drums.run](https://bench.drums.run).

## Repositories

| Repository | What it is |
|---|---|
| [drums-python-sdk](https://github.com/Drums-Labs/drums-python-sdk) | `pip install drums-sdk`: the Python client, the `drums` CLI and an MCP server |
| [drumsd](https://github.com/Drums-Labs/drumsd) | The host daemon, if you want to run desktops on your own server |
| [drums-verifiers](https://github.com/Drums-Labs/drums-verifiers) | Environments for [verifiers](https://github.com/PrimeIntellect-ai/verifiers) and prime-rl, plus a seeded task generator |
| [drums-agentenv](https://github.com/Drums-Labs/drums-agentenv) | `pip install drums-agentenv`: Drums desktops as an AgentEnv sandbox provider |
| [drums-cookbook](https://github.com/Drums-Labs/drums-cookbook) | Scripts that load tasks into a Drums project |
| [drums-criu](https://github.com/Drums-Labs/drums-criu) | Our fork of [CRIU](https://criu.org), which drumsd uses to restore and fork desktops |

## Try it

Drums Cloud is open to invited teams until January 2027 ([request access](https://console.drums.run/request-access)).
With an invite, create an API key in the console, then:

```bash
pip install drums-sdk
export DRUMS_URL=https://beta.drums.run/gw
export DRUMS_TOKEN=drums_sk_...
```

```python
import drums

with drums.connect() as client:
    with client.create(task="e0df059f", ttl=900) as env:   # an OSWorld task; ttl in seconds
        env.wait_valid()
        env.step("pyautogui.click(960, 540)")
        reward = env.verify(strict=False)
        print("score", reward.score, "valid", reward.valid)
```

To run desktops on your own Ubuntu 24.04 server instead, follow the
[drumsd install guide](https://github.com/Drums-Labs/drumsd/blob/main/docs/install.md).

Drums code is Apache-2.0; drums-criu is GPL-2.0, like upstream CRIU. Report security issues privately, as described
in each repository's SECURITY.md.
