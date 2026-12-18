---
layout: docs
title: "LLM Layer"
permalink: /docs/llm-layer/
---

{% raw %}
Everything Vigil does with a language model on the Python side lives here.
The layering below is the point of the package: it is what tells you where a
new file goes. The `.importlinter` contracts cover part of it — the
`deployables` contract keeps `core/` from importing `services/` — but there
is no automated gate for the layer's internal boundaries (see Rule 1).

## The harness boundary

The distinction that matters is **loop vs. call**. A *router* call is one
stateless completion. The multi-turn agent loop — executing tools between
turns — no longer lives in this package at all: it lives in the TypeScript
agent service (`services/agent/`: `services/agent/core/loop.ts` defines
the `Harness` interface and `commitTurn`, and
`services/agent/core/stream.ts` exports `streamTurn`, which together
wire the loop to tool dispatch). What remains on the Python side is the one-shot call: `core/llm/oneshot.py` resolves the assigned provider and dispatches through `LLMRouter`.

| Sub-package | Owns | Never does |
|---|---|---|
| `router/` | **One** stateless completion: provider selection, wire-format translation, pre-dispatch sanitization, budget VK resolution | Loop, execute tools, touch SOC domain models |
| `oneshot.py` | One-shot completions on whichever provider Settings assigns, via `LLMRouter`: one completion at a time, no tools and no loop | Run the agent loop: tools and the loop live in the agent layer (`services/agent/`) |
| `providers/` | The model registry, live model discovery, base-URL handling | Know about agents or tools |
| `cost/` | Pricing math, pre-call estimation, virtual-key budget enforcement | Call an LLM |
| `bifrost/` | The only place that speaks Bifrost's admin and logging REST APIs | — |
| `gateway/` | The ARQ enqueue side in front of the router | Run the jobs it enqueues — that worker is `services/worker/` |

`oneshot.py` goes through the router: it resolves the component assignment and calls `LLMRouter().dispatch`, so one-shot completions take the same Bifrost `/v1` path as every other call.

Local Ollama supervision is not part of this layer at all: the supervisor is
`core/platform/ollama_supervisor.py`, which runs `ollama serve` as a host
process. `providers/` holds Ollama discovery and capability tables alongside SDK client construction and the model registry.

`security.py` (prompt-injection defenses) sits at the top level because the
router and other callers inside and outside the layer need it — among them
`system_prompt.py`, detections drafting, the daemon processor, and the API's
skills router. Other top-level modules — `chat_layers.py`, `defaults.py`,
`gateway_retry.py`, `oneshot.py`, `outage.py`, `residency.py`,
`statements.py`, `system_prompt.py`, `target.py`, and `tool_schemas.py` —
hold shared pieces that do not belong to any single sub-package.

## Rules

1. `router/` is the single dispatch path: one-shot callers go through it
   rather than constructing provider SDK clients themselves. This rule
   currently has no automated gate: no import-linter contract covers
   the llm layer's internal boundaries.
2. Nothing under `core/llm/` imports `services` at module scope. Lazy
   in-function imports are the sanctioned escape hatch. The upward-import
   ban is covered generically by the import-linter `deployables` contract
   (core ↛ services).
3. `providers/registry.py` and `bifrost/admin.py` import each other lazily,
   by design: the registry imports `sync_all_provider_models` from the
   admin module inside a function, and the admin module imports registry
   helpers inside its functions. Do not hoist either import to module
   scope — it is a real cycle.
{% endraw %}
