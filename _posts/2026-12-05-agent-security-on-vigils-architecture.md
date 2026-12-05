---
layout: post
title: "Agent Security on Vigil's Own Architecture"
date: 2026-12-05
author: "Evan Powell"
category: "Architecture"
tags: [agents, agent-security, gitops, integrations, ledger]
excerpt: "How Vigil secures the AI agents you run: declared in Git, judged by behavior, blocked at your own gateway and remembered in the ledger. No new product, and nothing leaves your walls."
---

<!-- IMAGE: banner. Suggested path: /assets/blog/2026-12-05-agent-security-on-vigils-architecture/banner.png -->

Enterprises are putting AI agents to work faster than they can govern them. Within a few years we expect agents to be the primary users of enterprise IT: they will hold identities, call tools over MCP, read mailboxes and move money. Gartner has named the role that answers this. In its [Market Guide for Guardian Agents](https://www.gartner.com/en/documents/7509053) (February 2026): "Guardian agents supervise AI agents, helping ensure agent actions align with goals and boundaries."

The usual answer is a new product: another console, another cloud that inspects your prompts, another policy store to keep in sync with the rest. We are taking the other path. Vigil already declares intent in Git, carries acts through the integrations you run, and keeps a ledger of what happened and what your people decided. Agent security on Vigil is those three pieces, turned toward a new kind of actor.

## Three pieces already in place

- **Declarations in Git.** A declared directory, set with `VIGIL_INTENT_DIR`, holds `INTENT.md` (how far Vigil may act without a person) and `site/*.md` (crown jewels, zones, owners, blind spots and now agents, [#5660](https://github.com/Vigil-SOC/vigil/issues/5660)). The daemon applies a commit that tightens autonomy at once and records one that loosens it as pending until a person accepts it.
- **Acts carried by integrations.** Each act Vigil may take, such as isolating a host or blocking a domain, has a done word, an undo verb and a carrier: the integration whose tools perform it, bound in `core/integrations/bindings.yaml`. Cloudflare and Palo Alto ship as carriers today. Each act passes the same governance: the autonomy ceiling, four eyes, the crown-jewel hold and the hourly cap.
- **The ledger.** Each run keeps an append-only record of what it read, what it judged and why. Case closures and people's reversals are distilled onto the keys of the entities involved and recalled by the next run that meets them. That loop is what makes Vigil a System of Learning, a term I set out in [Systems of Record vs. Systems of Learning](https://www.deeptempo.ai/blogs/systems-of-record-vs-systems-of-learning).

<!-- IMAGE: the Vigil learning loop (declare, observe, judge, act, remember), with the agent security pieces highlighted -->

## Declare

An agent enters Vigil the way a crown jewel does: in a site file, reviewed like code.

```markdown
---
agents:
  - name: invoice-assistant
    selectors: ["agent:billing/invoice-assistant"]
    identities: ["user:svc-invoice-agent"]
    mcp_servers: ["url:https://erp-mcp.internal/*", "host:mail-mcp.internal"]
---
Drafts and sends invoices. Owned by Finance Systems.
```

The selector matches the agent key that hunts mint from traces: the service name and the agent name. `identities` says what the agent acts as; `mcp_servers` says what it may call. An agent Vigil sees that no file declares becomes a Finding, once ([#5661](https://github.com/Vigil-SOC/vigil/issues/5661)), and a person's closure of that Finding is recalled on the agent's key.

## Judge

Vigil's `ai-agent-activity` skill reads metadata, never prompt content: spans from your tracing, records from your gateway, identity events and process activity. It joins them on strict keys into one chain from tool call to process ([#5555](https://github.com/Vigil-SOC/vigil/issues/5555)), takes injection verdicts from the guardrails you already run ([#5557](https://github.com/Vigil-SOC/vigil/issues/5557)), and judges each agent against its own history and its declaration. Red-team runs against your agents are scored by layer and mapped to MITRE ATLAS ([#5556](https://github.com/Vigil-SOC/vigil/issues/5556)).

LogLM is optional. Where you run it, classifiers adapted on agentic traces add zero-shot detection of concerning sequences, with no per-agent baseline to wait for.

## Control: a carrier, not a product

Stopping an agent is SOC work, the same in kind as isolating a host. So we are adding it the way Vigil adds any act: a new act kind, and a carrier for it.

The first carrier is [agentgateway](https://agentgateway.dev), the Linux Foundation project that sits between agents and the MCP servers and models they call. The design is in pre-grooming for the factory now:

- **The act.** `block_agent` targets an agent's key. Vigil resolves the key to the identity the site declares for that agent. When there are several, a person picks one, and the approval names any other declared agent that shares it.
- **The carrier.** The operator creates one `AgentgatewayPolicy` for Vigil. Vigil adds a Deny entry for the agent's identity to that policy and to no other; it never creates, edits or deletes a policy of yours. agentgateway evaluates Deny rules before Allow rules, so the block stands beside your own policies.
- **The state.** The case reads *blocked* once the gateway accepts the change. Unblock removes the entry, and the case reads *unblocked*.
- **The governance.** The act asks a person first until an operator raises its autonomy in `INTENT.md`, and an agent declared as a crown jewel waits for a person.

Only the carrier is specific to agentgateway. Another gateway, an agent platform's own kill switch or a sandbox can carry the same act through a binding of its own, with the same governance and the same record.

<!-- IMAGE: sequence diagram. A run proposes block_agent; a person approves; Vigil writes the Deny into its own policy; the gateway refuses the agent's next call; Unblock removes it -->

## GitOps on both sides

The integration is governed where the rest of your infrastructure is: in Git.

- **Vigil's side.** Which agents exist, what they act as, and how far Vigil may act without a person all live in your declared directory. A commit that widens Vigil's autonomy waits for a person to accept it.
- **The gateway's side.** The gateway's own repository declares the Role and RoleBinding that let Vigil's credential read and patch that one policy, by name. Kubernetes RBAC cannot limit `create` to a name, so the operator creates the empty policy once, and your sync leaves its rules to Vigil. An admission policy can narrow Vigil's credential further, to Deny rules on exact identities.

Read together, the two repositories show which agents Vigil may block, under which identities, at which gateway, and how far it may go without asking.

## Learning from each decision

A block that a person reverses is the most valuable record in the system.

- A person's Unblock, or rejection of a proposed block, carries a reason. Vigil writes it as a reversal note on the agent's key, and the next run that meets the agent recalls it.
- For seven days after a reversal, the ceiling will not block that agent again without a person.
- When a case about an agent closes, its determination is recalled on the agent's key.

Over time, the confidence Vigil places in its own proposals, and the autonomy you choose to grant it, follow your team's decisions rather than a vendor's defaults.

## Granted reach

An agent's grants are the blast radius of its hijacking. Vigil already reads an Entra app identity's app permissions and delegated grants as entity facts ([#5565](https://github.com/Vigil-SOC/vigil/issues/5565)). Next, a declared agent may list the grants it is sanctioned to hold. After a hunt sees agents, Vigil reads their grants, directory roles included, and raises a grant the declaration does not list as a Finding, once. A person who closes it as expected teaches the next run. Agent platforms and other gateways join when you bind their read; no release is needed.

## Why build it this way

- **It fits your environment.** Vigil binds the tools you already run over MCP. Your gateway, identity provider, tracing and guardrails become Vigil's senses and hands; you replace none of them.
- **You keep sovereignty.** Vigil runs on premises, in your cloud account or air-gapped with local models. It reads metadata, not prompts, and nothing goes to DeepTempo.
- **It is 100% open source.** Apache 2.0, from the parser that reads your site files to the carrier that writes the Deny.
- **It sharpens with use.** Each decision your team makes lands in the ledger and shapes the next run.

In Gartner's terms, Vigil is a guardian agent you own: goals and boundaries declared in your Git, behavior judged across the chain, agents blocked at your own gateway.

## Get involved

The agent block and granted-reach epics will be filed on [the Vigil repository](https://github.com/Vigil-SOC/vigil) once grooming settles. If you run agentgateway, or another gateway you would like to see as a carrier, tell us at [community office hours](https://luma.com/vigilcommunity) or open an issue.
