# Shared tool library

Reusable connectors any registered agent can call, regardless of
adapter type where applicable: doc/RAG search, internal API calls,
ticket creation. Built once, exposed through a standard interface, so
no team re-implements the same integration twice.

Planned tools:
- `search_logs` — query mock/sample incident logs
- `search_past_incidents` — RAG search over Azure AI Search index
- `create_ticket` — stub call to an internal ticketing API

Status: not yet implemented.