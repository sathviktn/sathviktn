# Hi, I'm Sathvik

**AI engineer in Melbourne. I build LLM features and ship them to production, across the full stack.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

Nearly four years of commercial engineering behind it: React and TypeScript in front,
Node.js, Java, C# and Python behind, Google Cloud and Azure underneath.

- **Now:** LLM features with streaming and tool calling on a multi-tenant conversational AI
  platform, plus the parts that make them a product: chat and SMS channels, live-agent handoff,
  usage-based billing, analytics.
- **Before:** C#/.NET microservices, Azure Functions and release pipelines for an enterprise client.
- **Study:** Master of Information Technology with Distinction, RMIT University.

## Featured project: Personal Copilot

<a href="https://github.com/sathviktn/personal-copilot">
  <img src="https://raw.githubusercontent.com/sathviktn/personal-copilot/main/docs/media/hero.gif"
       alt="Personal Copilot answering a question about a document and showing its source" width="720">
</a>

Ask your own documents a question and get an answer with its source, or an honest
"not in your documents". The AI model runs on your own computer.

- **Measured, not claimed.** 40 of 42 test questions answered correctly, including questions the
  documents cannot answer. Typical wait: 5 to 9 seconds.
- **Tested.** 1,692 backend, 571 frontend and 20 browser tests run before every merge.
- **Built for real use.** Search by keyword and by meaning, answers that follow your files as they
  change, and a read-only connection for Claude Desktop and Claude Code (MCP).

[See the project](https://github.com/sathviktn/personal-copilot) ·
[How it was measured](https://github.com/sathviktn/personal-copilot/blob/main/docs/evaluation.md)

## Decisions I made from measurements

| Idea | What the numbers said | Decision |
|---|---|---|
| Add a reranking model | The right passage was already in the top five for every test question | Not built |
| Let the model search again when unsure | 1 more correct answer of 42, but the wait doubled (8.5 s to 17.9 s) | Built, off by default |
| Add a context line to every passage at indexing time | Search scores unchanged overall; one question got worse | Built, off until it earns its cost |

## How I work

I design and direct; AI coding agents do much of the typing. Every change is written test-first,
reviewed, and has to pass the test suite and a measured accuracy check before it merges.

## Tools I use most

| Area | Tools |
|---|---|
| Languages | TypeScript, Java, Python, C#, SQL |
| Frontend | React, Vite, WebSockets |
| Backend | Node.js, Spring Boot, FastAPI, .NET Core |
| Data | PostgreSQL with pgvector, Redis, BigQuery |
| Cloud | Google Cloud (Cloud Run, Pub/Sub), Azure, Docker, GitHub Actions |
| AI | LLM APIs with streaming and tool calling, retrieval over documents (RAG), evaluation sets, Ollama, MCP |

## Get in touch

[LinkedIn](https://www.linkedin.com/in/sathviktn/)
