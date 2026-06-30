# Enterprise AI Agent Platform

A platform — not a single bot — for building, governing, and observing
multi-agent AI systems inside an enterprise. Teams define new agents as
config, not custom orchestration code, and agents can be backed by
different runtimes (custom Azure SDK agents or low-code platforms like
Copilot Studio) through a common adapter interface. Every agent call,
regardless of how the agent is built, passes through a shared gateway,
registry, evaluation harness, and observability layer.

A reference workflow (incident triage -> investigation -> remediation,
with a human approval gate before any action fires) is built on top of
the platform to prove the architecture end-to-end.

## Why a platform, not a chatbot

Most internal AI projects are one-off bots built by individual teams,
with no shared guardrails, no cost visibility, and no consistent way to
evaluate whether outputs are actually good. Many orgs also end up with
a mix of citizen-developer bots (built in tools like Copilot Studio)
and engineer-built custom agents, with no shared governance across the
two. This project builds the shared infrastructure instead: a single
place to register, run, govern, and monitor every agent in the org,
regardless of how it was built.


## Architecture

See [`docs/architecture.md`](docs/architecture.md) for the full diagram
and component breakdown. Short version:
teams -> gateway (guardrails, auth, rate limit)
-> orchestrator (registry, agent adapters, handoff, state)
-> agents (triage / investigator / remediation; custom SDK or
Copilot Studio, via adapter interface)
-> shared tools (RAG search, internal APIs)
-> eval harness (scores every run)
-> observability dashboard (traces, cost, latency)
-> human approval gate -> action


## Skills demonstrated, by folder

| Folder | Skill |
|---|---|
| `services/orchestrator` | Multi-agent handoff logic, state machine design, adapter pattern for multi-runtime agents |
| `services/agents/*` | Prompt engineering, function/tool calling, structured output |
| `services/tools` | RAG, vector search, hybrid search, internal API integration |
| `services/eval` | LLM-as-judge evaluation, rubric design |
| `services/gateway` | Guardrails (content safety), rate limiting, auth/permissioning |
| `dashboard` | Observability, distributed tracing, cost tracking |
| `infra` | Infrastructure as code (Bicep/Terraform) |
| `docs/decisions` | Architecture decision records (ADRs) |

## Status

This is being built incrementally. Each service folder has its own
README noting whether it's implemented, in progress, or planned.

| Component | Status |
|---|---|
| Repo scaffold | Done |
| Agent registry | Planned |
| Triage agent (custom SDK) | Planned |
| Orchestrator handoff | Planned |
| Copilot Studio adapter | Planned |
| Eval harness | Planned |
| Gateway / guardrails | Planned |
| Human approval gate | Planned |
| Dashboard | Planned |

## Running locally

```bash
cp .env.example .env   # fill in your Azure resource keys
# setup instructions per service will be added as they're built
```

## Design decisions

Key architectural tradeoffs are documented as ADRs in
[`docs/decisions/`](docs/decisions/), e.g. why agents are config-driven
rather than hardcoded, why the platform uses an adapter pattern to
support multiple agent runtimes, and why evaluation runs as a gate
before deployment rather than after.