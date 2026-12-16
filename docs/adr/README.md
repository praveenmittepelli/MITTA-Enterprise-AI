# Architecture Decision Records

Significant architecture decisions for MITTA Enterprise AI, one file per decision. Each record states the context, the decision, the options considered and the consequences. Records are not edited after acceptance; a later ADR supersedes an earlier one instead.

| ADR | Title | Status |
|---|---|---|
| [0001](0001-managed-model-and-retrieval-platform.md) | Use Amazon Bedrock and Pinecone for models and retrieval, with PostgreSQL as the system of record | Accepted |
| [0002](0002-deterministic-guardrails-and-record-only-hitl.md) | Govern the agent with deterministic guardrails and record-only human approvals inside the LangGraph workflow | Accepted |

See also the [C4 container diagram](../architecture/c4-container.md).
