# Orchestrator

Core runtime: loads agents from the registry via the appropriate
adapter (custom SDK or external runtime like Copilot Studio), manages
handoff between agents, and persists workflow state so a run can pause
(e.g. at a human approval gate) and resume later.

Responsibilities:
- Read and validate agent configs from the registry
- Instantiate the correct `AgentAdapter` per agent based on `type`
- Route output from one agent to the next per `next_agent`
- Persist and resume workflow state

Status: not yet implemented.