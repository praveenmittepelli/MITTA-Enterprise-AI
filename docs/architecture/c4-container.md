# C4 Container Diagram: MITTA Enterprise AI

Level 2 of the [C4 model](https://c4model.com): the containers (deployable or runnable units and data stores) that make up MITTA Enterprise AI, the people who use it, and the external systems it depends on.

![MITTA Enterprise AI C4 container diagram](c4-container.svg)

> Scope: the reference implementation in this repository. It is a teaching and reference build and is **not production-secure as shipped** (see "Known gaps").

## People

| Person | Description |
|---|---|
| Knowledge Worker | Uploads documents and asks questions about them through the chat UI. |
| Reviewer / Admin | Decides queued approval requests, reviews metrics and guardrail settings. |

## Containers

| Container | Technology | Responsibility |
|---|---|---|
| Web UI | HTML, CSS, JavaScript (`app/templates`, `app/static`) | Chat, document upload, approvals and admin views. Served by the API application. |
| API Application | Python, FastAPI, Uvicorn (`app/main.py`) | REST endpoints (`/api/chat`, `/api/documents/*`, `/api/conversations/{id}/messages`, `/api/feedback`, `/api/approvals/*`, `/api/admin/*`), health checks (`/health/live`, `/health/ready`), presigned S3 upload URLs. |
| RAG Orchestrator | Python, LangGraph (`app/graph.py`, `app/rag.py`, `app/guardrails.py`, `app/memory.py`) | Runs the graph: input guardrails, retrieval, generation, output guardrails, human-in-the-loop routing and conversation memory (last `MEMORY_TURNS` turns). |
| Ingestion Worker | Python (`worker/ingest.py`) | Reads uploaded files from S3, chunks, embeds and upserts them to Pinecone. Runs synchronously on upload completion today. |
| Document Store | Amazon S3 (private bucket) | Original uploaded documents. The browser uploads directly via presigned URL. |
| Operational Database | PostgreSQL, hosted on Render (`infra/schema.sql`) | Document metadata, conversations, approvals, feedback and audit events. |
| Vector Index | Pinecone serverless (`Mitta-rag-index`) | 1,024-dimension chunk embeddings for similarity search. |

All four code containers ship as **one Docker image**, run as one container on an AWS EC2 instance (port 8000) with an IAM instance role.

## External systems

| System | Used for |
|---|---|
| Amazon Bedrock | Generation with Amazon Nova Lite (`amazon.nova-lite-v1:0`); embeddings with Titan Text Embeddings V2 (`amazon.titan-embed-text-v2:0`). |
| GlassFlow Rius (optional) | Tracing and observability of graph runs (`app/observability.py`). |
| GitHub Actions | CI/CD: syntax checks, OIDC login to AWS, build and push image, deploy on a self-hosted runner on the EC2 host. |
| Amazon ECR | Container registry; images tagged with the Git SHA. |

## Key flows

1. **Ingest:** Web UI asks the API for a presigned URL, uploads the file straight to S3, then calls `/api/documents/complete`. The ingestion worker reads the file, embeds chunks with Titan V2 and upserts them to Pinecone; metadata goes to PostgreSQL.
2. **Ask:** Web UI calls `/api/chat`. The LangGraph orchestrator checks input guardrails, loads recent turns from PostgreSQL, embeds the query, searches Pinecone, generates with Nova Lite, checks output guardrails, then either answers or queues an approval. Each step is written to the audit log.
3. **Approve:** Reviewer lists `/api/approvals` and records a decision. Decisions are stored; they do not trigger actions.
4. **Deploy:** push to `main` runs the GitHub Actions workflow, which pushes the image to ECR and replaces the container on EC2 after health checks.

## Known gaps (from the README)

- No authentication, RBAC or tenant isolation; the app uses a demo principal.
- Ingestion runs synchronously; a durable async worker and queue are recommended for production.
- Deployment is stop-and-replace with an attempt to restore the previous image; there is no automatic rollback.

## Related decisions

- [ADR-0001: Managed model and retrieval platform](../adr/0001-managed-model-and-retrieval-platform.md)
- [ADR-0002: Deterministic guardrails and record-only human approvals](../adr/0002-deterministic-guardrails-and-record-only-hitl.md)


