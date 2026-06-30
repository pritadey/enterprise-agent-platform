# Eval harness

Scores every agent run against a rubric (accuracy, safety, task
completion) using an LLM-as-judge pattern. Runs automatically after
each agent execution and logs results for the dashboard.

Note: for agents behind the Copilot Studio adapter, scoring is limited
to final output only, since intermediate reasoning steps aren't
exposed by that runtime — this is a documented tradeoff, not a bug.

Status: not yet implemented.