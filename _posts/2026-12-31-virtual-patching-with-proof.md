---
layout: post
title: "Virtual Patching, With Proof"
date: 2026-12-31
author: "Evan Powell"
category: "Community"
tags: [virtual-patching, runtime-security, ebpf, prevention, open-source]
excerpt: "A fix can take days to reach production. Attackers now need hours. Virtual patching covers the gap, and in Vigil each block comes with proof."
---

A fix for a serious vulnerability can take days to reach production. Attackers now need hours. Virtual patching covers the gap.

The idea is simple. You leave the vulnerable code alone and block the behavior the exploit needs, from the outside, until the real fix ships. Today that often means an eBPF policy in the kernel, through a sensor such as Tetragon, that denies the process, file write or connection the attack depends on. At the web edge, a request rule plays the same part.

Writing a block was always easier than trusting the block. After all, a block that takes down your checkout page is an outage you caused yourself.

So in Vigil, a virtual patch comes with proof:

- It watches before it blocks, and must catch a test attack first.
- It is narrow: one workload or one request path.
- It has an undo and an end time, so temporary stays temporary.
- Vigil tests it once it is in force and tells you whether it held.
- Each outcome goes on the ledger, so your own record decides how much Vigil may do without asking.

![Virtual patching: a definition on the left, and on the right six steps in Vigil: sense, draft, prove, block, verify and learn.](/assets/blog/2026-12-31-virtual-patching-with-proof/virtual-patching.png)

You run the sensor and the edge. Vigil brings the judgment and the record, on premises, in your cloud or air-gapped.

For more, see [Make a Runtime Policy Earn Its Block](https://vigilsoc.org/blog/2026/12/30/make-a-runtime-policy-earn-its-block/) and, on the DeepTempo blog, [Dynamic Attack Prevention, Inside Your Boundary](https://www.deeptempo.ai/blogs/dynamic-attack-prevention-on-premises).

Vigil is 100% open source. [Give it a try](https://github.com/Vigil-SOC/vigil), then come tell us what you think [on Discord](https://discord.gg/nVprk5uHGq).
