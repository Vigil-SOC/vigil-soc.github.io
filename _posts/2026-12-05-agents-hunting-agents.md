---
layout: post
title: "Agents Hunting Agents"
date: 2026-12-05
author: "Evan Powell"
category: "Engineering"
tags: [agents, agent-security, ai-agent-defense, gitops, ledger, community]
excerpt: "Securing AI agents turns out to be one more use case for Vigil's primitives: agents declared in Git, judged by their behavior, blocked at your own gateway and remembered in the ledger."
---

Enterprises are putting AI agents to work faster than they can govern them. Agents are fast becoming the primary users of enterprise IT: they hold identities, call tools over MCP, read mailboxes, move money, and build and harness other agents.

Securing agents turns out to be "just another use case" for Vigil's primitives. In fact, the community has been hunting agents with Vigil for a while now. This fall we ran a couple of hands-on agent hunting workshops as part of the [AI Cyber Alliance](https://ai-cyber-alliance.org/). Here is the short version of how it works. The long version is on the [DeepTempo blog](https://www.deeptempo.ai/blogs/agent-security-on-vigils-own-architecture).

## The same three primitives

Vigil declares intent in markdown stored in Git, acts through the integrations you run, and keeps a ledger of what happened and what your people decided. When a case closes, or a person reverses a decision, Vigil writes that outcome onto the entities involved, so the next run that meets them knows. That loop is what makes Vigil a System of Learning, a term I introduced in [Systems of Record vs. Systems of Learning](https://www.deeptempo.ai/blogs/systems-of-record-vs-systems-of-learning).

![The Vigil learning loop: Declare, Observe, Judge, Act and Remember around the ledger, with what each step covers for agents](/assets/blog/2026-12-05-agents-hunting-agents/learning-loop.jpg)

## What hit the repo

- **Declared agents.** An agent enters Vigil the way a crown jewel does: in a site file, reviewed like any other code change, with what it acts as and which MCP servers it may call. An agent that no file declares becomes a Finding once, and Vigil remembers how you closed it ([#5661](https://github.com/Vigil-SOC/vigil/issues/5661)).
- **One chain from tool call to process.** Vigil joins spans from your tracing, records from your gateway, identity events and process activity ([#5555](https://github.com/Vigil-SOC/vigil/issues/5555)).
- **Verdicts, not prompts.** Vigil reads no prompt content. It takes the verdicts your guardrails already record, from LlamaFirewall, NeMo Guardrails, LLM Guard or Guardrails AI, and judges each agent against its own history and its declaration ([#5557](https://github.com/Vigil-SOC/vigil/issues/5557)).
- **Red team scoring.** Runs against your agents are scored by layer and mapped to MITRE ATLAS ([#5556](https://github.com/Vigil-SOC/vigil/issues/5556)).
- **Granted reach.** Vigil reads an Entra app identity's app permissions and delegated grants ([#5565](https://github.com/Vigil-SOC/vigil/issues/5565)).

LogLM is optional here, as it is throughout Vigil. Where you run it, classifiers adapted on agentic traces catch concerning sequences zero-shot, without waiting for a baseline to form for each agent.

## What we are building next

Stopping a misbehaving agent is the same kind of work as isolating a compromised host, so it becomes a new act carried by an integration ([#5800](https://github.com/Vigil-SOC/vigil/issues/5800)). The first is [agentgateway](https://agentgateway.dev), the Linux Foundation project that sits between agents and the MCP servers and models they call. Once a person approves, Vigil adds a Deny rule for the agent's declared identity to the one policy your operators created for Vigil, and Unblock removes it. The block follows the same governance as other acts, and when someone reverses one, Vigil keeps the reason with the agent so the next run reads it.

After that, site files will list the grants each agent should hold, and Vigil will raise a Finding for any grant the declaration doesn't cover ([#5801](https://github.com/Vigil-SOC/vigil/issues/5801)).

## Why this approach

Agent security built this way fits the environment you already have. Vigil runs on premises, in your own cloud account or air-gapped with local models, reads metadata rather than prompts, and sends nothing to DeepTempo. It's 100% open source under Apache 2.0.

![Vigil as an open platform versus a closed point solution: where it runs, prompt content, policy, enforcement, learning and source code](/assets/blog/2026-12-05-agents-hunting-agents/open-platform-vs-closed-point-solution.jpg)

## Get involved

Do you run agentgateway, or another gateway you'd like Vigil to support? Join us at [community office hours](https://luma.com/vigilcommunity), open an issue, drop into our [Discord](https://discord.gg/nVprk5uHGq), or just [give us a star](https://github.com/Vigil-SOC/vigil). Together we win.
