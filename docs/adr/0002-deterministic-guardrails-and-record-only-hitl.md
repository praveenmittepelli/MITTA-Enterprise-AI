# ADR-0002: Govern the agent with deterministic guardrails and record-only human approvals inside the LangGraph workflow

- **Status:** Accepted
- **Date:** 2026-12-15 (recorded after implementation)
- **Deciders:** Praveen Kumar Mittepelli
- **Related:** [C4 container diagram](../architecture/c4-container.md), [ADR-0001](0001-managed-model-and-retrieval-platform.md)

## Context

An LLM-based assistant can be asked to do things it should not (reveal sensitive data, act on records, answer outside its documents) and can produce answers that should not reach a user. Enterprise reviewers, especially in regulated industries, expect three things before trusting such a system:

1. **Predictable controls:** the same input is blocked the same way every time, and the rule can be explained.
2. **Human oversight** for sensitive or action-like requests.
3. **An audit trail** showing what was asked, what was retrieved, what was generated and who decided what.

The application already runs its RAG flow as a LangGraph graph (`app/graph.py`), so every request passes through a known sequence of steps.

## Decision

1. **Guardrails are deterministic code, not a second LLM.** `app/guardrails.py` runs rule-based checks on the input before retrieval and on the output before it is returned. A failed check stops or redirects the graph and is recorded.
2. **Guardrails and human-in-the-loop (HITL) are nodes in the LangGraph graph**, not middleware around it. The graph's routing decides: answer, block, or send for approval.
3. **Approvals are record-only.** Sensitive or action-like requests are queued (`/api/approvals`); a reviewer's decision (`/api/approvals/{id}/decision`) is stored, but **no action is executed** by the system. For example, an approved deletion request is not carried out by the app.
4. **Everything is audited in PostgreSQL:** guardrail outcomes, approval requests and decisions, and user feedback. HITL can be switched off with `HITL_ENABLED` for local development.

## Options considered

| Option | Pros | Cons |
|---|---|---|
| **Deterministic rules (chosen)** | Explainable, testable with unit tests, zero extra latency or token cost, same result every time | Only catches what rules describe; needs maintenance as misuse patterns change |
| LLM-as-judge guardrails | Catches nuanced or novel misuse | Non-deterministic, adds latency and cost, itself needs evaluation; harder to defend to auditors |
| Managed guardrail service (e.g. Amazon Bedrock Guardrails) | Maintained filters for PII, topics, harmful content | Less transparent; tied to provider; may not cover domain-specific rules |
| **Record-only approvals (chosen)** | No path for the model to cause side effects; safe for a reference app with demo auth | Approval does not complete the user's task; less useful as a real workflow |
| Approvals that execute actions | End-to-end automation | Requires real authentication, authorization, idempotency and rollback, none of which exist yet |

## Consequences

**Positive**

- Controls are explainable and unit-testable, which is what an audit or model-risk review asks for.
- Because HITL is a graph node, the approval path is visible in traces and in the audit log alongside retrieval and generation.
- The model cannot change data or call external systems, so the blast radius of a prompt-injection or bad generation is limited to text shown to the user.

**Negative and risks**

- Rule-based checks miss paraphrased or novel attacks. They should be treated as a first layer, not the only one.
- Without authentication and RBAC, anyone with access can act as a reviewer. Approval records prove a decision was recorded, not who legitimately made it.
- Users may expect "approved" to mean "done". The UI must say clearly that approval only records the decision.

**Follow-ups**

- Add authentication and a reviewer role before any shared deployment; record the real reviewer identity on every decision.
- Add a red-team test set (prompt injection, PII requests, out-of-scope questions) run in CI against the guardrails.
- Consider layering a model-based or managed classifier behind the deterministic rules, keeping the rules as the explainable first gate.
- If approvals ever execute actions: require idempotent, reversible tool calls, scoped service credentials and a second check at execution time.

## When to revisit

- Real users and authentication are introduced.
- Guardrail misses are observed in feedback or tests that rules cannot reasonably cover.
- A use case needs the agent to take actions (tool calls with side effects).
