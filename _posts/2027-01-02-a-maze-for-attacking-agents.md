---
layout: post
title: "A Maze for Attacking Agents, and What We Learn From It"
date: 2027-01-02
author: "Evan Powell"
category: "Community"
tags: [deception, decoys, ai-agents, system-of-learning, open-source]
excerpt: "Trapman holds an AI attack agent in a maze of invented services. Connected to Vigil, the visit becomes a quiet hunt, and a record that makes the next deployment better."
---

A few days ago Champike Munasinghe published Trapman, an open source decoy network built for AI attack agents. A visitor finds a leaked token, the token opens another service, and that service leaks something else. There is no shell and no prize. In his own test, an agentic offensive framework worked through more than 1,200 hosts that never existed.

![Trapman's network map of one run: an AI agent works its way through more than 1,200 invented hosts, 28 levels deep.](/assets/blog/2027-01-02-a-maze-for-attacking-agents/trapman-network-map.png)

*Network map from the Trapman project by Champike Munasinghe, Apache 2.0. The host names are invented.*

I think it is a good piece of work. It is Apache 2.0, it needs only Node, it makes no outbound connections, and it has no language model inside. That last point matters to those of us who run air-gapped.

One reviewer asked a fair question: while the agent was busy in the fake company, what happened to the real one? The implication is: how could the real company get more intelligent?

That question is why we connected Trapman to the 100% open source system of learning for cyber we call Vigil (VigilSOC.org).

## What Vigil adds

A decoy buys time and captures signal. What a defender does with that time, and what the defender does with that signal afterward, is as important as the deception itself.

When something inside your system starts using the bait, Vigil quietly opens a hunt on whoever did it. If many addresses arrive together, Vigil keeps them as one story instead of fifty cases.

And where your own edge allows it, Vigil can send a suspicious address into the maze instead of blocking it, so the attacker keeps getting answers and learns little about your real systems.

The part we care most about starts to use that signal. Vigil is a [system of learning](https://www.deeptempo.ai/blogs/systems-of-record-vs-systems-of-learning). It records which decoys were read, which hunts found something, which responses people approved or reversed, and how long each step held an attacker.

Agents and people read that record the next time. So the second deployment with a maze can go better than the first: the decoys sit in better places, fewer hunts chase noise, and more of the response runs without waiting on a person, because the record shows where that trust has been earned and agents have taken on more of their autonomy.

![The learning loop: an AI attack agent enters the Trapman maze, a use of bait reaches Vigil, Vigil protects the real systems, and the record of outcomes improves decoy placement the next time.](/assets/blog/2027-01-02-a-maze-for-attacking-agents/vigil-trapman-learning-loop.png)

## How they connect

Vigil and Trapman remain loosely coupled.

Users run Trapman, on a single host or on Kubernetes, send its logs to their SIEM or to a Vigil push source, and declare the maze as a decoy. You can have Medic, Vigil's own health watcher, tell you if the maze stops reporting, so a quiet decoy is not mistaken for a network free of agentic probes and attacks.

Importantly, both projects can run on premises and air-gapped or in your own cloud.

Vigil's [decoy documentation](https://github.com/Vigil-SOC/vigil/blob/main/docs/decoys.md) has worked examples, and the approach is the same for other decoy projects although Trapman seems to be ahead of many we've seen so far.

## Thanks

Thank you, Champike, for building this in the open. Vigil is 100% open source and also Apache 2.0.

If tying together the deception and flexibility and power of Trapman into the System of Learning of Vigil for cyber is useful to you, a star on [Vigil](https://github.com/Vigil-SOC/vigil) and on [Trapman](https://github.com/colombo-77/trapman) helps both projects. Bring your own maze to our next [community office hours](https://luma.com/vigilcommunity) or to [Discord](https://discord.gg/nVprk5uHGq) or an upcoming DeepTempo hosted [design session](https://www.deeptempo.ai/design-review).
