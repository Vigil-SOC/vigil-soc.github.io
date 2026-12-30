---
layout: post
title: "Make a Runtime Policy Earn Its Block"
date: 2026-12-30
author: "Evan Powell"
category: "Community"
tags: [runtime-security, falco, tetragon, detection-engineering, prevention, open-source]
excerpt: "A generated policy that kills the wrong process is an outage you wrote yourself. Here is how Vigil makes a Falco rule or Tetragon policy prove itself before it blocks."
---

A generated policy that kills the wrong process is an outage you wrote yourself.

That is the trouble with automated prevention. Drafting a policy from an attack is now the easy part. Knowing that it will stop the attacker, and leave payroll alone, is the hard part.

So Vigil makes a policy earn its block.

## Shadow first

You run the sensor. [Falco and Tetragon](https://github.com/Vigil-SOC/vigil/blob/main/docs/runtime-sensors.md) are the two worked examples, and any sensor that can post its alerts as JSON can join. Vigil ships no sensor code.

When Vigil drafts a rule or policy, it reaches your sensor through a pull request to your own repository, and it starts in shadow. It observes. Its findings are counted by day and nobody gets paged.

## What it must prove

A person can approve containment of a workload whenever they judge it right. A run that no person started must meet a higher bar with Tetragon today:

- An emulated attack has caught the policy's current version in the act.
- The policy has been live for a set number of days. The default is 14.
- Nobody has judged one of its findings false in that time.
- Nobody has released a workload from it in the last seven days.

Fall short on one and the proposal waits, with a sentence that says what is missing.

## One workload, with a way back

Containment touches one Kubernetes workload under one named policy. A shell in the next workload over is still only observed. Release undoes it, and a later run on that workload recalls why you did.

I wrote about the larger idea, and about why a loud block is often the wrong first move, in [Dynamic Attack Prevention, Inside Your Boundary](https://www.deeptempo.ai/blogs/dynamic-attack-prevention-on-premises).

Vigil is 100% open source. The code for this is on main. [Try it](https://github.com/Vigil-SOC/vigil), break it, and tell us where the bar should sit.
