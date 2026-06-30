# Agent adapters

Implementations of the `AgentAdapter` interface, one per agent runtime.
The orchestrator depends only on this interface, not on any specific
agent implementation, so the gateway, eval harness, and observability
layer work uniformly regardless of how an agent is built.

Planned adapters:
- `custom_sdk_adapter.py` — agents built with Azure AI Agent Service /
  Semantic Kernel, running fully inside this platform
- `copilot_studio_adapter.py` — agents built in Copilot Studio,
  invoked via their conversational API endpoint

Status: not yet implemented. See docs/decisions/ for the ADR on why
this pattern was chosen.