# Hybrid RAG service and Telegram knowledge bot

Question answering over a company's document store, with hybrid search, a cross-encoder reranker and a continuous evaluation loop. A Telegram bot answers team questions with numbered source citations.

## What it is

A retrieval-augmented generation service that indexes several thousand business documents from Google Drive (Word, Excel, PDF, Markdown and more) and answers questions in several languages. It has two surfaces: an internal one for the team (web and Telegram) and a public support one that can only use a curated set of documents.

## The problem

The team kept asking the same factual questions, and the answers were spread over hundreds of files with near-duplicate and outdated versions. Plain vector search missed exact terms and mixed up similar documents. Answers had to cite their sources, and internal documents must never reach the public surface.

## My role

Designed and built the service end to end: ingestion, retrieval, ranking, generation, guardrails, evaluation, deployment and the Telegram bot.

## Stack

Python, PostgreSQL with pgvector and full-text search, fastembed (ONNX) for multilingual embeddings and the cross-encoder reranker (BAAI bge-reranker-base), Llama 3.3 70B on Groq with an 8B fallback, Google Drive API, Docker, cron, Telegram Bot API.

## Key features

- **Hybrid retrieval**: pgvector similarity and Postgres full-text search fused with reciprocal rank fusion inside one SQL function, then reranked by a local cross-encoder.
- **Multi-query mode**: the question is rewritten into variants in the same language, the result lists are fused, and the top of the pool is reranked.
- **Curated answers layer**: frequent factual questions are answered from reviewed Markdown concepts with aliases; an exact or high-similarity match answers first, everything else falls through to RAG.
- **Evaluation loop**: a golden set built from real logged questions (including jailbreak attempts), LLM-judge scores for faithfulness, context relevance and answer relevance, a nightly run with alerts, and parameter tuning that is kept only when the eval score improves. Adding the reranker raised context relevance by 45%.
- **Guardrails**: prompt-injection and credential-extraction requests are blocked; every document carries a sensitivity label, and the public surface uses a stricter relevance threshold so it refuses off-topic questions.
- **Ingestion from Google Drive**: incremental sync every 30 minutes plus push notifications, per-file error isolation, scope filters, and soft-deleted files and source code kept out of answers.
- **Resilience**: rotation across several LLM API keys with a cool-down on rate limits, fallback to a smaller model, an answer cache, a per-IP rate limit and a metrics endpoint.
- **Telegram bot**: answers in a group topic with numbered citations and thumbs up/down buttons; a weekly job adds poorly rated and unanswered questions to the eval set.

## Architecture

```mermaid
flowchart LR
  D[Google Drive] -->|sync + push| ING[Ingestion<br/>parse, chunk, embed]
  ING --> PG[(PostgreSQL<br/>pgvector + full-text)]
  TG[Telegram bot] --> Q[Question]
  WEB[Web UI] --> Q
  Q --> GR[Guardrails]
  GR --> CA{Curated answer?}
  CA -->|yes| A[Answer + citations]
  CA -->|no| HS[Hybrid search<br/>vector + full-text, RRF]
  HS --> PG
  HS --> RR[Cross-encoder reranker]
  RR --> LLM[LLM generation<br/>70B, 8B fallback]
  LLM --> A
  A --> TG
  TG -->|thumbs up/down| EV[(Eval set)]
  EV --> NE[Nightly eval<br/>LLM judge]
```

---

Internal system, so there is no public link or screenshot. Source code is private. Happy to walk through it on a call.
