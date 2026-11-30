---
layout: post
title: "Long-Running Agents Need an Open Harness"
date: 2026-12-01
author: "Evan Powell"
category: "Engineering"
tags: [long-running-agents, agent-hygiene, autonomous-soc, model-neutral, open-source, system-of-learning]
excerpt: "Frontier models now complete tasks that take experts days. Seven criteria for running defensive agents that long, where each lives in Vigil, and why the harness should be open and model neutral."
---

<!-- IMAGE: METR time horizon chart with SOC task bands. Suggested path: /assets/blog/2026-12-01-long-running-agents-need-an-open-harness/metr-time-horizon-soc.png -->

On November 20, METR published its [quarterly capability update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/). The length of task, in skilled human working time, that frontier models complete half the time now stands near 40 hours, and it has doubled roughly every 3.6 months since GPT-4o managed about 7 minutes in May 2024.

For anyone building an autonomous SOC, that is a design input. Hunts, investigations and validation campaigns will run for days, and the harness around the model decides whether they stay trustworthy that long. The full argument is on the DeepTempo blog: [Autonomy Runs Long](https://www.deeptempo.ai/blogs/autonomy-runs-long). This post is the short version for the community, with pointers into the code.

## Seven criteria

Published guidance from Anthropic, Google, Meta, OpenAI, OWASP and the 12-Factor Agents project converges on seven criteria for long-running agents. Most concern how to control and focus very capable models rather than how to prop up weak ones.

| Criterion | Where to read it in Vigil |
|---|---|
| Durable state | Append-only agent ledger, one chain per run: [docs/audit-trail.md](https://github.com/Vigil-SOC/vigil/blob/main/docs/audit-trail.md) |
| Owned context | Declared intent and skills as Markdown under change control: [INTENT.md](https://github.com/Vigil-SOC/vigil/blob/main/INTENT.md) |
| Verified completion | State read back after acts; emulation scored by detection layer: [docs/acts.md](https://github.com/Vigil-SOC/vigil/blob/main/docs/acts.md), [docs/emulators.md](https://github.com/Vigil-SOC/vigil/blob/main/docs/emulators.md) |
| Limited powers | Autonomy ceiling, crown-jewel and reversal holds, hourly cap, per-step bars: [docs/acts.md](https://github.com/Vigil-SOC/vigil/blob/main/docs/acts.md) |
| Untrusted input kept apart | Tool-less reader for hunt results, experimental and off by default |
| Human control | Tightening needs only the stop permission; loosening needs a person; break-glass accounts: [docs/break-glass.md](https://github.com/Vigil-SOC/vigil/blob/main/docs/break-glass.md) |
| Observable operation | Hash-chained audit trail, OpenTelemetry and Prometheus, Medic: [docs/telemetry.md](https://github.com/Vigil-SOC/vigil/blob/main/docs/telemetry.md) |

SOC agents face the hardest version of the problem. They read telemetry that attackers write, hold sensitive access and exist to act, the three properties Meta's Rule of Two says an agent should not combine. The untrusted-input row is where we most want help.

## Open and model neutral

When the horizon doubles every few months, the best model for a hunt changes several times a year, and the lead passes between labs within weeks. Controls that live in one vendor's prompt must be rebuilt at each switch. Vigil keeps them in the harness and runs with Anthropic, OpenAI or Google Vertex models, or a local model through Ollama, behind one gateway. Work under way ties each workflow's autonomy to the model that earned it.

The harness is also where an organization's most sensitive context accumulates over a long run. You can only verify controls you can read, which is why Vigil is 100% open source under Apache 2.0 and why its learning stays in your environment.

## Help wanted

Read the seven, read the code, and open an issue where Vigil falls short. Bring questions to **Vigil SOC Office Hours on Tuesday, December 15, at 2:00 PM Central** ([register on Luma](https://luma.com/vigilcommunity)).
