# Gateway

Single entry point for every agent call in the platform, regardless of
which agent or adapter handles the request downstream.

Responsibilities:
- Content safety screening on input/output (Azure AI Content Safety)
- Rate limiting and per-team token/cost budgets
- Auth and tool permissioning per team

Status: not yet implemented.