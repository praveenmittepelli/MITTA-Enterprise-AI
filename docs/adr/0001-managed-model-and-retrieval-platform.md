# ADR-0001: Use Amazon Bedrock and Pinecone for models and retrieval, with PostgreSQL as the system of record

- **Status:** Accepted
- **Date:** 2026-12-15 (recorded after implementation)
- **Deciders:** Praveen Kumar Mittepelli
- **Related:** [C4 container diagram](../architecture/c4-container.md), [ADR-0002](0002-deterministic-guardrails-and-record-only-hitl.md)

## Context

MITTA Enterprise AI answers questions over documents that users upload (retrieval-augmented generation). It needs:

- an LLM for generation and an embedding model for chunks and queries;
- a vector index for similarity search;
- durable storage for conversations, approvals, feedback and audit events;
- storage for the original documents.

Constraints and drivers:

- **One-person team.** Operating databases or GPU model servers would take time away from the agent workflow, which is the point of the project.
- **Already on AWS.** The app runs on EC2, images live in ECR, and CI authenticates with GitHub OIDC. An IAM instance role can call AWS services without long-lived keys.
- **Enterprise-shaped.** The design should resemble what a regulated enterprise (for example a bank) would accept: data kept in a known cloud boundary, swappable models, and an auditable record of what happened.
- **Low, spiky load.** A reference app with demo traffic, so pay-per-use pricing matters more than peak throughput.

## Decision

1. **Models: Amazon Bedrock.** Generation uses Amazon Nova Lite (`amazon.nova-lite-v1:0`); embeddings use Titan Text Embeddings V2 (`amazon.titan-embed-text-v2:0`, 1,024 dimensions). Model IDs are configuration (`BEDROCK_CHAT_MODEL`, `BEDROCK_EMBED_MODEL`, `EMBED_DIM`), not code.
2. **Vector index: Pinecone serverless** (`Mitta-rag-index`, AWS `us-east-1`), accessed only through `app/vector.py`.
3. **System of record: PostgreSQL** for document metadata, conversations, approvals, feedback and audit events (`infra/schema.sql`). Pinecone holds derived data only and can be rebuilt from S3 and PostgreSQL.
4. **Originals: a private S3 bucket**, written by the browser through presigned URLs so file bytes never pass through the API.

## Options considered

| Option | Pros | Cons |
|---|---|---|
| **Bedrock (chosen)** | IAM auth via instance role, no API keys in the app; several model families behind one API; data stays within AWS; pay per token | Model choice limited to Bedrock's catalog; regional availability varies |
| OpenAI / Azure OpenAI direct | Strong models, mature tooling | Separate key management and data boundary; adds a second cloud |
| Self-hosted open model on GPU EC2 | Full control, no per-token cost | GPU cost at idle, patching and scaling burden for a one-person team |
| **Pinecone serverless (chosen)** | No index operations; scales to zero cost at low use; metadata filtering | External SaaS outside AWS account; API key to manage; vendor lock-in on index format |
| pgvector in the same PostgreSQL | One database, transactional consistency, fewer vendors | Tuning and scaling vector search becomes our problem; Render-hosted Postgres plan limits |
| Amazon OpenSearch Serverless | Hybrid (BM25 + vector) search, stays in AWS | Minimum capacity cost is high for a demo workload |

## Consequences

**Positive**

- Swapping to a stronger or cheaper model is a configuration change plus an evaluation run, not a code change.
- No database or model servers to operate; the team's time goes to the graph, guardrails and evaluation.
- Clear data ownership: PostgreSQL and S3 are authoritative, Pinecone is a rebuildable index. A full re-index is possible after changing embedding models.

**Negative and risks**

- **Three vendors in the data path** (AWS, Pinecone, Render). Each is a dependency for availability and a party to data-processing review.
- **Pinecone and Render sit outside the AWS account boundary**, so their API keys and connection strings are secrets that must be rotated and kept in the GitHub `production` environment (and later AWS Secrets Manager).
- **Changing the embedding model requires re-embedding every document** because vectors from different models are not comparable. `EMBED_DIM` must match the index.
- Per-token Bedrock costs grow with traffic; caching and context budgets are needed before scale.

**Follow-ups**

- Add metadata filters (document ID, tenant) to every Pinecone query before tenant isolation is introduced.
- Move secrets to AWS Secrets Manager.
- Add a retrieval evaluation set so model or index changes can be compared objectively.

## When to revisit

- A requirement that all data stay inside one AWS account (move to pgvector on Amazon RDS or OpenSearch).
- Need for hybrid keyword + semantic search.
- Sustained traffic where self-hosted or provisioned-throughput models become cheaper than on-demand tokens.
