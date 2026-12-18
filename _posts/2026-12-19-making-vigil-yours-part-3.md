---
layout: post
title: "Making Vigil Yours, Part 3: Build Your Own Cyber Agent"
date: 2026-12-19
author: "Mayank Kumar"
category: "Tutorial"
tags: [agents, skills, customization, routing, mcp, claude-code, release-1.4.0]
excerpt: "Give your team's runbook an agent of its own. Fork investigate, add the phishing-close-out skill, route user-reported phishing to it, and try it on a past case before it takes any traffic, from the console, Claude Code, any MCP client or the API."
---

Every security team has a way it wants work done. You can find it in your runbooks, your tickets and your closed cases: which mail gateway to search first, when a reported email is spam and when it is a credential phish, and what “closed” means for each.

Vigil learns from the cases it works. Over time, it learns which alerts repeat and how your analysts close them. But that takes many cases, and each lesson waits for the case that teaches it. A runbook gives the agent what your team already knows, on day one.

Take user-reported phishing. An employee clicks “Report phish”, and a finding lands in Vigil. The built-in `investigate` agent handles it well, but generically. Without your close-out procedure, it has to work out your steps, and what “closed” means to you, one case at a time.

In [Part 2](https://vigilsoc.org/blog/2026/11/20/making-vigil-yours-part-2/), Gray wrote that procedure down as a skill, `phishing-close-out`: search the gateway, check the proxy logs, look for sign-ins, recommend a reset, confirm the domain is blocked. In this part, we give that skill an agent of its own, and we send the reported-phishing alerts to it.

Before you start, you need three things: Vigil 1.4.0 or later running, a model provider set under Settings → AI models, and the `phishing-close-out` skill from Part 2 in your skill library.

## What a custom agent is

A custom agent is a copy of a base agent, with your changes on top:

- **Instructions and steps**: what it does and in which order.
- **Skills**: the procedures it can follow, such as `phishing-close-out`.
- **Tools**: the integrations it may use, and what to do if one is missing.
- **Harmless bar**: the evidence it needs before it may call a case harmless.
- **Route**: which alerts go to it.

For now, a new agent forks from `investigate` or from one of your saved custom agents. The next release will offer more base types.

## Build it where you work

You can build an agent in the Vigil console, Claude Code, any MCP client, or the API. They all do the same thing, and they all run the same check before a save. Pick the one that fits how your team works.

![Four ways in, one pipeline: the console, Claude Code, an MCP client or the REST API all draft an agent, run the same check and try it, then save a versioned agent at the assist tier and a route that is saved off.](/assets/blog/2026-12-19-making-vigil-yours-part-3/build-paths.svg)

## In the console

**New in v1.4.0.** The console agent builder is now a full page with six steps. It replaces the side drawer from v1.3.0.

Open **Agents & workflows** and start a new agent. The builder is one page with six steps. A summary on the right marks each part as the same as the base or different from it.

**1. Base and intent.** Choose `investigate` as the base. The new agent is a copy taken when you make it. After that it is your own file, and later changes to the base do not reach it. Describe what you want in plain words: *“Handle user-reported phishing. Follow the phishing-close-out skill. Close spam and marketing mail as harmless. Escalate credential phishing.”* Select **Draft**, and Vigil drafts the changes into the agent file and tells you what it changed. Then give the agent a name and an id, here `custom-reported-phish`. Nothing is saved yet.

![Base and intent step: investigate as the base, the intent drafted, name Reported phishing, id custom-reported-phish](/assets/blog/2026-12-19-making-vigil-yours-part-3/base-and-intent.png)

**2. Route.** Set the rules for which alerts come to this agent: source, attack technique, severity and title words. All set fields must match, and sub-techniques are included. For our agent: source `email`, technique `T1566.002`, title words “User-reported phishing”. The preview shows what the route would have taken over the last 30 days (the Days field starts at 7; set it to 30). In our demo, it matched 10 alerts. Custom routes are checked before built-in routing, and the first match wins.

![Route step: source email, technique T1566.002, title words User-reported phishing; the preview matched 10 alerts in 30 days](/assets/blog/2026-12-19-making-vigil-yours-part-3/route.png)

**3. Steps and skills.** Review the drafted instructions, then pick skills from the library. `investigate` brings two bundled skills. Tick `phishing-close-out` to add the third.

![Steps and skills step: phishing-close-out ticked beside the two bundled skills](/assets/blog/2026-12-19-making-vigil-yours-part-3/steps-and-skills.png)

**4. Tools.** Our agent keeps the same 11 tools as `investigate`. Mark each tool Required or Optional: this sets what the agent does if the tool is missing. A tool that is not connected on your install is a note, not an error.

![Tools step: the same 11 tools as investigate, each marked Required or Optional](/assets/blog/2026-12-19-making-vigil-yours-part-3/tools.png)

**5. Harmless bar.** Set the evidence the agent needs before it may return a harmless verdict: the minimum number of independent sources, the evidence that never counts, the verdicts that go to a reviewer agent first, and what happens if the bar is not met. A higher bar means fewer false closes and more work for the agent. We kept the bar the same as `investigate`: two sources, and a person reviews the case if the bar is not met.

![Harmless bar step: the same bar as investigate, two sources, hold for a person to review](/assets/blog/2026-12-19-making-vigil-yours-part-3/harmless-bar.png)

**6. Check, try, save.** Vigil checks the agent and shows each note. When the check passes for a new agent, it notes: *“It’s a new agent, so it will start at the assist tier.”* Then try the draft beside `investigate` on a past case or alert. The try is read-only and files nothing on the case. On our demo alert, the new agent said **Malicious**, with high confidence, in about a minute for $0.088. `investigate` said **Needs review**, in 59.6 seconds for $0.072. With the skill, it reached a verdict where `investigate` stopped at review.

![Check, try, save step: the assist tier note, the try beside investigate, and the Save assist button](/assets/blog/2026-12-19-making-vigil-yours-part-3/check-try-save.png)

Select **Save · assist**. Vigil saves version 1 at the assist tier, records `investigate` as its base, and saves the route off. The Versions tab shows who saved each version and from where: here, from the console.

![Saved agent: v1, assist tier, route off, saved from console](/assets/blog/2026-12-19-making-vigil-yours-part-3/saved-agent.png)

## The same agent from Claude Code

If your team works in a terminal, the `vigil-soc` plugin for Claude Code does the same job with one command, once you have opened Vigil's MCP surface, minted a credential and installed the plugin (steps in [`clients/claude-code/README.md`](https://github.com/Vigil-SOC/vigil/blob/main/clients/claude-code/README.md)).

Claude drafts the agent, shows each part as the same as or different from the base, and runs Vigil’s check. A session looks like this (illustrative):

<div class="terminal" aria-label="Claude Code session building the agent">
<div class="terminal-bar"><span class="terminal-dot"></span><span class="terminal-dot"></span><span class="terminal-dot"></span><span class="terminal-title">claude · ~/soc</span></div>
<pre><code><span class="t-prompt">&gt;</span> <span class="t-cmd">/vigil-soc:build</span> Handle user-reported phishing.
  Start from investigate. Follow the phishing-close-out
  skill. Close spam and marketing mail as harmless;
  escalate credential phish. Route email alerts with
  technique T1566.002 and "User-reported phishing" in
  the title. Try it on alert demo-phish-001 and compare
  with investigate before you save.

<span class="t-head">Draft: Reported phishing</span> <span class="t-dim">(from investigate)</span>
  Instructions ...... <span class="t-diff">different</span>
  Skills ............ <span class="t-diff">different: + phishing-close-out</span>
  Tools ............. <span class="t-same">same as investigate</span>
  Harmless bar ...... <span class="t-same">same as investigate</span>
  Route ............. email, T1566.002, "User-reported phishing"

<span class="t-head">Check</span>
  <span class="t-dim">Note:</span> It's a new agent, so it will start at the assist tier.

<span class="t-head">Try on demo-phish-001</span>
  This agent ........ <span class="t-bad">Malicious (High)</span>
  investigate ....... <span class="t-warn">Needs review</span>

<span class="t-ask">Save as v1 at the assist tier? (yes / no)</span>
<span class="t-prompt">&gt;</span> yes
<span class="t-same">✓</span> Saved custom-reported-phish v1 at the assist tier, via MCP.

<span class="t-head">Route preview:</span> 10 alerts matched
<span class="t-ask">Save the route? It is saved off. (yes / no)</span>
<span class="t-prompt">&gt;</span> <span class="t-cursor"></span></code></pre>
</div>

It saves the agent only after you say yes. Then it previews the route, and saves it off after a second yes, the same as in the console. Any other MCP client can do the same with Vigil’s MCP tools: `get_agent_starter`, `check_agent`, `try_agent`, `save_agent`, `preview_route` and `save_route`. The REST API offers the same calls.

## Safe before live

An agent that closes cases should earn trust before it gets traffic. Vigil builds that into every path:

- **The check.** Every way to build runs the same check, and it shows each note before you save.
- **The try.** Run the draft beside `investigate` on a past case or alert. You see both verdicts side by side, with confidence, time and cost. The try is read-only.
- **The route is saved off.** A new route takes no alerts until a person turns it on, on the agent’s Route step. That needs permission to raise autonomy, and it is refused while autonomy is stopped. Tokens, service accounts and MCP clients can never turn a route on.
- **The assist tier.** A new agent starts at the assist tier: it recommends, and your analysts decide.
- **Versions.** Each save is a version in the agent’s Versions tab, with who saved it and from where: console, MCP or API. If a change goes wrong, roll back to the previous version.

## Limits

- A new agent forks from `investigate` or from a saved custom agent. More base types come in the next release.
- A harmless bar with exceptions, such as fewer sources for a known VPN, is not supported yet.

## Try it

Fork `investigate`, add one of your own skills, and try the result on a case you closed last week. Tell us what you built, and what got in the way, on [GitHub](https://github.com/Vigil-SOC/vigil) or [Discord](https://discord.gg/nVprk5uHGq).
