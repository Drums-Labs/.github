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

Post-training infrastructure for companies that want to own their models, starting with computer-use.

You get a model trained on your own tasks. It looks at a screen, clicks and types. You call it from your code, and you
can download it and run it on hardware you own.

## What works today

Drums Cloud is open to invited teams ([request access](https://console.drums.run/request-access)). There you can:

- write tasks with automatic checks, and [measure a model](https://docs.drums.run/guides/run-an-evaluation) on them on
  real Linux desktops
- train an open model on those tasks, [on our GPUs](https://docs.drums.run/guides/train-on-drums-gpus) (switched
  on per workspace) or [on yours](https://docs.drums.run/guides/train-on-your-compute)
- [call the trained model](https://docs.drums.run/guides/deploy-and-call) with an API key
- [download its weights](https://docs.drums.run/guides/download-weights) and run them on your own hardware

Planned: adding your own app to the desktop yourself. Today, tasks run on our standard Linux desktop.

You can also run the desktops on your own server. One server runs many isolated Linux desktops. Each can be copied
mid-task, reset to a clean start, and scored by the task's own check. With 32 desktops running, a reset took a median
of 0.54 s ([how we measured it](https://bench.drums.run/benchmarks#how-long-a-reset-takes)). The program that drove
that test ran on the same server, and resets take longer when more desktops are running. The
[main results](https://bench.drums.run/results) are on bench.drums.run, with the comparisons we lost.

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

With an invite, create an API key in the [console](https://console.drums.run), then:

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

## About

Founders: Harun Khan (CEO) and Sahil Jagtap (CTO). The company is Drums Labs, Inc.

Drums code is Apache-2.0; drums-criu is GPL-2.0, like upstream CRIU. Report security issues privately, as described
in each repository's SECURITY.md.
