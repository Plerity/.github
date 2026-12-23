# Plerity, Inc.

Small, tested tools and studies from a software platform that coding agents build and run under human direction.
Each repository has one purpose, and its README says what it does not do.

**How these are made.** Written with AI coding assistants under human direction. Before release, separate AI review
passes read each repository's files, and a person approved each release; each README says how far that review went.
Known limits are listed in each repository's README and in an open issue whose title begins "Known issues".

## Start here

| Repository | In brief |
|---|---|
| [agent-instructions-ablation](https://github.com/Plerity/agent-instructions-ablation) | Which lines of a coding agent's written instructions change what it does, on a synthetic order service: the same 40 tasks with and without each piece of guidance, each diff checked for the conventions by code |
| [coding-agent-guard-bench](https://github.com/Plerity/coding-agent-guard-bench) | Three checks that run before a coding agent's shell command, measured on the author's labelled synthetic commands, including commands a model rewrote to keep their effect in a new form. A check for ordinary mistakes, not a security boundary |
| [mcp-gateway-policy](https://github.com/Plerity/mcp-gateway-policy) | A small policy gateway for MCP (Model Context Protocol) servers, measured on a labelled test corpus: a permission tier for each client, writes held for a person to approve where the tier requires it, tools refused when their definition changes after review. A work sample, not a security product |
| [durable-agent-run](https://github.com/Plerity/durable-agent-run) | Does an agent run resume after a crash without sending the email twice? Three designs, each killed at planned positions, on recorded replies of a rule-based policy (not a language model) and in smaller live-model runs. Exactly-once holds only where the service honours idempotency keys |
| [agent-guard-field-data](https://github.com/Plerity/agent-guard-field-data) | Weekly rates of commands flagged as errors, from one developer's coding agents, around dated changes to the checks, set beside dates with no change. Observational: the main finding is that the fall in pytest failures cannot be credited to the check under study |
| [support-agent-sim](https://github.com/Plerity/support-agent-sim) | Simulated customers, including ones who push for what policy forbids, are run against a support agent and graded on the final state of the order database, not on how the conversation sounded |

## Everything, by theme

**Evaluate agents, models and retrieval.** [agent-trajectory-eval](https://github.com/Plerity/agent-trajectory-eval) ·
[analytics-agent-eval](https://github.com/Plerity/analytics-agent-eval) ·
[retrieval-eval-hybrid](https://github.com/Plerity/retrieval-eval-hybrid) ·
[voice-agent-turn-eval](https://github.com/Plerity/voice-agent-turn-eval) ·
[support-agent-sim](https://github.com/Plerity/support-agent-sim) ·
[agent-instructions-ablation](https://github.com/Plerity/agent-instructions-ablation) ·
[local-model-eval-history](https://github.com/Plerity/local-model-eval-history)

**Guard coding agents and tools.** [coding-agent-guard-bench](https://github.com/Plerity/coding-agent-guard-bench) ·
[mcp-gateway-policy](https://github.com/Plerity/mcp-gateway-policy) ·
[agent-guard-field-data](https://github.com/Plerity/agent-guard-field-data)

**Build and run agents reliably.** [durable-agent-run](https://github.com/Plerity/durable-agent-run) ·
[agent-run-traces](https://github.com/Plerity/agent-run-traces) ·
[remediation-ledger](https://github.com/Plerity/remediation-ledger) ·
[workflow-to-agent](https://github.com/Plerity/workflow-to-agent) ·
[grounded-critic](https://github.com/Plerity/grounded-critic)

**Measure honestly.** [measurement-honesty](https://github.com/Plerity/measurement-honesty)

Each repository is licensed under Apache-2.0 (see its LICENSE file). This page is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Copyright 2026 Plerity, Inc. No licence to the names or marks of Plerity, Inc. is granted. More at
[plerity.com](https://plerity.com).
