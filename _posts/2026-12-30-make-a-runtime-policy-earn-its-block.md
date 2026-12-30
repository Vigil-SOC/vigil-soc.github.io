---
layout: post
title: "Make a Runtime Policy Earn Its Block"
date: 2026-12-30
author: "Evan Powell"
category: "Community"
tags: [runtime-security, deception, detection-engineering, prevention, open-source]
excerpt: "Blocking an attacker feels great. Blocking your own payroll run does not. Here is how Vigil makes a policy prove itself first, and why deception is sometimes the better move."
---

Blocking an attacker feels great. Blocking your own payroll run does not.

That is the catch with automated prevention. With AI, you can draft a policy from an attack in moments. Knowing that it will stop the attacker, and leave everyone else alone, takes proof.

So in Vigil, a policy earns its block. It starts by watching. It has to catch a test attack without raising false alarms about your legitimate work. Only then will Vigil use it to contain a workload without asking you first, and you can undo that and remain 100% in control of this and other logic.

Blocking isn't your only option, either. Sometimes deception is the better move. Put out a decoy, and when an attacker touches it, Vigil can start a quiet hunt and suggest the least visible response. They burn time and tokens. You learn how they work.

I explain the larger idea, Dynamic Attack Prevention, over on the DeepTempo blog: [Dynamic Attack Prevention, Inside Your Boundary](https://www.deeptempo.ai/blogs/dynamic-attack-prevention-on-premises).

Vigil is 100% open source. [Give it a try](https://github.com/Vigil-SOC/vigil), then come tell us what you think [on Discord](https://discord.gg/nVprk5uHGq).
