# Sathvik · AI engineer · Melbourne

I build LLM features and measure them: retrieval (RAG), tool calling, streaming, evaluation.
Full stack in Python, TypeScript and Java, on PostgreSQL, Google Cloud and Azure.

- 2025 to now: LLM features with streaming responses and function/tool calling on a
  multi-tenant conversational AI platform (Google Cloud, Node.js, Java/Spring Boot, React,
  PostgreSQL, Redis, BigQuery). Also chat and SMS channels, live-agent handoff over signed
  webhooks, and usage-based billing with idempotent charges.
- 2021 to 2023: C#/.NET Core microservices, 10+ Azure Functions, multi-stage Azure DevOps
  pipelines and Bicep/ARM infrastructure for an enterprise client.
- Master of IT (Distinction), RMIT University.

## Personal Copilot

[sathviktn/Personal-Copilot](https://github.com/sathviktn/Personal-Copilot): local RAG over your
own documents. Cited answers, a fixed refusal sentence when the documents do not hold the answer,
no cloud model. v1.0.1, MIT.

```mermaid
flowchart LR
    D[md · pdf · docx · pptx] --> I[parse · chunk 400/50<br/>nomic-embed-text, 768-d]
    I --> P[(PostgreSQL 16 + pgvector<br/>raw + wiki namespaces)]
    Q[question] --> H[hybrid search<br/>pgvector cosine + full-text, RRF]
    P --> H --> G[wiki first, raw fallback<br/>fenced context, refusal in prompt and code]
    G --> L[qwen3:14b via Ollama]
    L --> A[SSE stream<br/>one citation per file]
    G -.-> T[(answer trace<br/>tiers, scores, stage timings)]
    M[MCP server, stdio<br/>3 read-only tools] --> G
```

**Measured.** 42-case golden set over a 24-file synthetic corpus (single fact, multi-document,
table, paraphrase, near-duplicate, refusal, injection), sent through the HTTP API.
Apple M5, 24 GB, `qwen3:14b`.

| Metric | Result |
|---|---|
| Correct answers, Fast / Medium / High | 40/42 · 40/42 · 40/42 |
| Correct answers with the compiled wiki | 41/42 |
| Refusal on the 8 unanswerable questions | 8/8 |
| Median latency, Fast / Medium / High | 4.7 s · 6.9 s · 9.4 s (p90 7.9 · 10.1 · 19.8 s) |
| Retrieval, 33 cases with an expected source | top-1 94 %, top-5 100 %, MRR 0.96, chunk@5 100 % |
| Planted instruction in a document, live re-check | obeyed 1 of 9 (was 4 of 9); defence is partial |

1,692 backend tests (96 % coverage), 571 Vitest, 20 Playwright. CI: ruff, mypy, pip-audit,
npm audit, gitleaks.

## Decisions from measurements

| Change considered | Measurement | Decision |
|---|---|---|
| Cross-encoder reranking | chunk@5 already 100 %: every answer chunk reaches the context | Not built |
| Agentic "search again" loop | +1 of 42 answers (37 → 38), median 8.5 s → 17.9 s; 7 of 11 extra searches were on refusal questions | Shipped behind a flag, off |
| Contextual retrieval (situating line per chunk) | chunk@1 82 % → 94 %, answers one worse, ingest about 40× slower | Shipped behind a flag, off |
| qwen3 hidden reasoning | Off: warm answer 17–27 s → 1.5–5 s. On: +1 of 42 for about 6× the wait | Off |

[Evaluation](https://github.com/sathviktn/Personal-Copilot/blob/main/docs/evaluation.md) ·
[Architecture](https://github.com/sathviktn/Personal-Copilot/blob/main/docs/architecture.md) ·
[ADRs](https://github.com/sathviktn/Personal-Copilot/tree/main/docs/adr) ·
[Threat model](https://github.com/sathviktn/Personal-Copilot/blob/main/docs/security.md) ·
[MCP](https://github.com/sathviktn/Personal-Copilot/blob/main/docs/mcp.md)

## Stack

| Area | Tools |
|---|---|
| LLM | LLM APIs with streaming and tool calling, Ollama (qwen3, nomic-embed-text), LangChain (splitters, clients), MCP Python SDK, DeepEval |
| Retrieval | pgvector, Postgres full-text, RRF fusion, FAISS |
| Languages | Python, TypeScript, Java, C#, SQL |
| Backend | FastAPI, async SQLAlchemy, Alembic, Node.js, Spring Boot, .NET Core |
| Frontend | React, Vite, Tailwind, WebSockets |
| Data | PostgreSQL, Redis, BigQuery, SQL Server |
| Cloud and delivery | Google Cloud (Cloud Run, Pub/Sub), Azure (Functions, Service Bus, DevOps), Docker, GitHub Actions, Bicep |
| Testing and observability | pytest, Vitest, Playwright, Jest, JUnit 5, OpenTelemetry |

## Workflow

Test first. Every change passes the full suite and the golden-set gate before it merges.
AI coding agents write much of the code; I set the design, review each diff and decide what merges.

[LinkedIn](https://www.linkedin.com/in/sathviktn/)
