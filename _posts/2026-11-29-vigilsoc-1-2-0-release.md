---
layout: post
title: "Vigil 1.2.0: Beyond Investigation and Hunting"
date: 2026-11-29
author: "Evan Powell"
category: "Engineering"
tags: [release, 1.2.0, system-of-learning, ai-soc, open-source, community, adoption, use-cases, detection-engineering, red-team]
excerpt: "Vigil 1.2.0, the open source AI SOC built as a system of learning for cyber: adoption up sixteenfold, five use cases strengthened, office hours Dec 15."
---

<!-- IMAGE: release banner goes here. Suggested path: /assets/blog/2026-11-29-vigilsoc-1-2-0-release/vigil120-release-banner.png -->

Vigil 1.2.0 shipped on November 27. Notes and artifacts are on the [GitHub release page for v1.2.0](https://github.com/Vigil-SOC/vigil/releases/tag/v1.2.0).

**Join us at Vigil SOC Office Hours on Tuesday, December 15, at 2:00 PM Central.** Bring questions about 1.2.0, or a problem to work through. [Register on Luma](https://luma.com/vigilcommunity).

Before the features, the people.

## Adoption

More teams clone Vigil each week. Cumulative unique cloners stood at 1,631 at the end of August and at 26,381 on November 28, a sixteenfold rise in three months. The daily figure tells the same story: about 50 unique cloners a day in August, about 390 a day over the past week.

GitHub counts unique cloners per day, so the cumulative figure sums those daily counts. The daily rows are public in [Vigil-SOC/metrics](https://github.com/Vigil-SOC/metrics), where anyone can check them.

<!-- IMAGE: chart of cumulative unique cloners, 31 July to 28 November 2026 -->

## Commits

The pace of work rose with adoption. Each change reaches `main` as one merged commit, however many commits its pull request held, so two counts describe the work.

- **Merged changes on `main`:** 85 in August, 279 in September, 1,017 in October and 933 in the first 29 days of November.
- **Commits written, pull request branches included:** 695 in August, 946 in September, 3,391 in October and 2,504 in the first 29 days of November. Contributors have written more than 8,200 commits since March.

The work did not pause at the tag. Between 1.1.0 and 1.2.0, seventeen days apart, contributors merged 519 changes. In the two days since, they have merged 29 more, which ship in 1.3.

## Thank you

Thank you to the community. More than thirty people now have commits on `main`, and many more filed issues, tested builds and told us what broke.

Two community members deserve particular thanks, because each asked for something real SOC work needs:

- [@rmsferreira](https://github.com/Vigil-SOC/vigil/issues/5353) asked to connect two instances of one integration, such as two Microsoft Defender tenants. A SOC with a subsidiary or a split tenant needs exactly that.
- [@HunterX0R](https://github.com/Vigil-SOC/vigil/issues/5363) showed, from a live queue, that 18 of 40 open cases were failed external sign-ins that no workflow could close. An investigation can now conclude that a real attack was blocked and close the case as resolved.

The maintainers built and merged both within a day of the request. Both are on `main` and ship in the next minor release.

## Beyond investigation and hunting

Teams first adopted Vigil to investigate alerts and to hunt threats. They now use it for much more.

## A system of learning for cyber

That breadth follows from the architecture. We built Vigil as a system of learning for cyber, a term I introduced in [Systems of Record vs. Systems of Learning](https://www.deeptempo.ai/blogs/systems-of-record-vs-systems-of-learning).

A system of learning is where the context held in many systems of record is put to work by intelligence, and where what the organization learns is kept and improved. In a SOC the division of labor is plain. A SIEM stores and searches. An EDR sees the endpoint and contains it. A threat intelligence platform curates what is known. An emulator attacks. Each does what it does well, and Vigil replaces none of them. Vigil takes on more of the decisions that sit between them, and records each decision with its evidence and its outcome: what an agent concluded, and what a person approved, undid or overruled. That record is what lets a team hand agents more of the work, and check that the work was right.

## Five use cases, strengthened

Release 1.2.0 strengthens five use cases on that foundation.

**Detection engineering.** Most teams cannot say which of their detections would catch a given attack, or which layer would catch it. Vigil now maps each ATT&CK technique to the layer that catches it, whether the SIEM's rules, an alert source such as an EDR, or LogLM (optional), and shows what the layers catch together. Engineers see where coverage is thin and where two layers duplicate each other. A team can import a rule library from a Git repository, and Vigil counts a new rule toward coverage only after it passes its check or a person approves it, so the map shows rules that work and omits rules that merely exist.

**Red team validation.** A rule nobody has seen catch an attack is a claim. Vigil integrates with Atomic Red Team to turn claims into proof: an agent runs the atomic test for a technique on hosts an operator lists, and Vigil scores each step as caught by a rule, caught by LogLM (optional) only, or missed. A miss becomes a confirmed gap with a drafted rule, and running the test again proves the fix in shadow before rollout. The loop closes: attack, observe, fix, prove. Vigil keeps each result, so the next decision about that technique rests on evidence.

**Response and containment.** An investigation that ends in a recommendation leaves the attacker in place until someone acts. Vigil now carries out the response through the tools a team already owns: an approved host isolation or account disable runs through Microsoft Defender, Carbon Black or Entra ID, and approved blocks and session revocations run through Cloudflare and Palo Alto. The harder question is who decides. A person approves by default and can undo each act from the case. A team that wants speed sets an autonomy ceiling under which a run may act unattended, and a declared crown jewel still waits for a person. Vigil records each approval, undo and rejection, and a person's undo holds the same act on the same target afterward. The agents learn where the team draws its lines.

**Posture and onboarding.** A team should know what a new SOC tool can and cannot see before it trusts a verdict. The Day 1 Report says so plainly: the sources connected, the coverage gaps, the endpoints the EDR has not heard from, and settings checked against their cited values. The Production Start Report then measures the install in service: time to verdict, time to close and spend against forecast. Operators declare zones, crown jewels, owners and blind spots as files, and a site agent drafts them, because the right decision about an alert depends on what the host is and who owns it.

**AI agent defense.** Enterprises deploy AI agents faster than they can watch them, and attackers now use agents of their own. Hunts can cite MITRE ATLAS techniques and name telemetry from agent spans and LLM gateways, so an analyst can ask what the agents in the estate are doing and whether any of it is misuse. Vigil's own agents get the same scrutiny. An operator adds a remote MCP server by declaring it as a file, reviewed like any other change. Vigil pins each tool to the definition a person approved and withdraws a tool whose definition changes, because a tool that changes silently is a way into an agent.

Investigation and hunting gained as well: investigations read OpenCTI when it is connected, and intel coverage records how each indicator was checked and how long that result stands.

The home page at [vigilsoc.org](https://vigilsoc.org/#usecases) is organized around these use cases. Find yours there, or write a workflow for the one we have not thought of.

## Office hours

**Vigil SOC Office Hours meet on the third Tuesday of each month at 2:00 PM Central. The next session is Tuesday, December 15.**

John Van Lowe and I host. The session is online, the floor is open, and nobody presents. Bring a question about 1.2.0, an install that will not behave, a detection you want to prove or a use case you want to build. Listening is welcome too.

**[Register on Luma](https://luma.com/vigilcommunity)** to get the link, and follow the calendar to hear about each session.

## Speakers and writers wanted

**We are looking for speakers and for blog authors.**

- **Speakers.** The [AI Cyber Alliance](https://ai-cyber-alliance.org/) runs meet-ups in Austin, the San Francisco Bay Area, Washington DC and Boston, and we are planning other events for 2027. If you run Vigil, or defend a network with AI in any form, we want you on stage. A fifteen-minute account of what worked and what did not is the talk people ask for.
- **Writers.** This blog is open to the community. Posts are Markdown files submitted by pull request; the [contributing guide](https://github.com/Vigil-SOC/vigil-soc.github.io/blob/main/CONTRIBUTING.md) explains how. A use case you built, a detection you proved, an integration you connected: each is a post.

To propose a talk or a post, come to office hours or reach us through the [community page](https://vigilsoc.org/community/).

## Get started

```bash
# Clone the release tag
git clone --recurse-submodules https://github.com/Vigil-SOC/vigil.git -b v1.2.0
cd vigil

# Launch Vigil
./start.sh
```

Upgrading from 1.1.x? Read the upgrade notes in the [changelog](https://github.com/Vigil-SOC/vigil/blob/main/CHANGELOG.md) first.

- **Release:** [v1.2.0](https://github.com/Vigil-SOC/vigil/releases/tag/v1.2.0)
- **Office hours:** [luma.com/vigilcommunity](https://luma.com/vigilcommunity), third Tuesday of each month, 2:00 PM Central
- **Use cases:** [vigilsoc.org](https://vigilsoc.org/#usecases)
- **Adoption figures:** [Vigil-SOC/metrics](https://github.com/Vigil-SOC/metrics)
- **Community:** [vigilsoc.org/community](https://vigilsoc.org/community/)
