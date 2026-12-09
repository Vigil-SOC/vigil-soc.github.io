---
layout: post
title: "Stability in a World of Velocity"
date: 2026-12-09
author: "Nestor Martinez"
category: "Engineering"
tags: [release, stable, backport, vigil-factory, software-factories, open-source]
excerpt: "Vigil merges about thirty changes a day. Here is how we gave it a stable line anyway: a daily beta, a stable tag, and fix releases that Vigil Factory picks and a label copies."
---

We’ve made blog posts about how fast Vigil Factory lets us ship, but we hadn’t addressed another key point: stability. Vigil is an open source AI SOC. The people running it want a version they trust, and they want the fix for a security bug the day it lands. Until recently, they couldn't have both.

## Why we care

Vigil is built mostly by [Vigil Factory](https://github.com/Vigil-SOC/vigil-factory), our lights-off software factory. In November, there were more than 950 changes merged to `main`.

Vigil's version numbers follow the usual convention. A major release (2.0) can break things, a minor release (1.3) adds features, and a patch (1.2.1) only fixes things, so it's safe to install without much thought. We had clear rules for majors and minors, but not for patches. Every release was built straight from `main`, and since the factory doesn't group its work into releases, a patch held whatever had merged since the last one. So 1.1.4 included everything since 1.1.3, sometimes new features and database changes too. That doesn't hold up for teams running Vigil in production, who want something more stable and verified.

## What you can run now

| IMAGE TAG | POINTS TO | WHO IT'S FOR |
|---|---|---|
| `1.3.0` | One release, pinned | Production, upgrading on your schedule |
| `stable` (same as `latest`) | The newest stable release | Anyone who wants stable without pinning |
| `beta` | A daily signed build of `main` | Testers, and our own deployments |

`stable` points at the newest release: a minor, or a patch on top of it that carries only fixes. `beta` is new. It's built from `main` every day, so it has everything merged so far. That can include database changes, which run when you upgrade and can't be undone, so run it somewhere you can throw away.

## How a fix gets to stable

![How a fix reaches stable: Vigil Factory grooms a bug, checks the backport rule and builds a minimal fix labeled backport. Fixes merge to main, which ships a daily beta. Releasing v1.2.0 cuts release/1.2.x. Each labeled fix is cherry-picked onto release/1.2.x through the release guard, and v1.2.1 becomes stable.](/assets/blog/2026-12-09-stability-in-a-world-of-velocity/how-it-works.png)

We still ship each release by merging a pull request that a bot keeps open. What changed is the version it proposes: it used to be the next patch, and now it's always the next minor. Shipping 1.2.0 also creates a branch called `release/1.2.x` from that exact code, and patches (1.2.1, 1.2.2 and so on) are built only from it. New features keep landing on `main` and wait for 1.3.0.

Fixes are still written on `main` first. When one should also reach people on 1.2, a maintainer adds a `backport` label (copying a fix back to an older release is called a backport), and a bot copies just that change onto the release branch as a new pull request. A check blocks the copy if it changes the database, is over 300 lines, or didn't copy over cleanly. Once the copy is merged, the bot opens the next patch release for us to merge.

We keep only one release branch at a time. When 1.3.0 shipped on December 8, `release/1.3.x` replaced `release/1.2.x`. We'd rather keep one line properly than half-maintain several.

## Who decides what counts as a fix

A label a person has to remember gets forgotten, and at thirty merges a day, it gets forgotten a lot. So the factory asks the question itself.

Before it builds anything for a bug, the factory checks two things: whether the broken code exists on the release branch, and whether the fix meets the backport rule in its [principles](https://github.com/Vigil-SOC/vigil-factory/blob/main/principles.md). The rule is a security problem, a crash, lost or corrupted data, or something serious with no workaround, and no database change. If both are yes, it writes down why and adds the label, and the agent that builds the fix is told to keep it small. A person can always take the label off, and the factory never removes one a person added.

## The first patch

We shipped [1.2.1](https://github.com/Vigil-SOC/vigil/releases/tag/v1.2.1) on December 7. In the ten days between 1.2.0 and 1.2.1, about 240 changes were merged to `main`. 1.2.1 has ten of them: fixes for security problems around the account lock, a vulnerable dependency, Kafka and Splunk ingestion, and investigations and hunts that could fail outright. Nothing else came along with them. A day later we shipped 1.3.0, which moved `stable` to 1.3.0 and started `release/1.3.x`.

## Going from here

One release line means 1.2.x stopped getting fixes when 1.3.0 shipped, eleven days after 1.2.0. We'll find out soon whether a line that short is long enough for the people running it. We also want to see how good the factory's backport calls are, and how often a person takes a label off.

If you run Vigil in production, move to `stable` or pin a release. If you hit a bug you think belongs on the release line, say so in the issue. The details are in [releasing](https://github.com/Vigil-SOC/vigil/blob/main/docs/releasing.md) and the factory's [how it works](https://github.com/Vigil-SOC/vigil-factory/blob/main/docs/how-it-works.md). And if you handle fix releases differently at this pace, we'd love to hear how.
