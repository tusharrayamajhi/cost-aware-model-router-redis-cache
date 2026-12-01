# Cost-Aware Model Router & Redis Semantic Cache Proxy

> Role: AI Evaluation, Infrastructure & Reliability Engineer · Project 3
> Build order: 25 of 40 · Status: not started

## Goal
Build an OpenAI-compatible gateway that classifies query complexity, routing easy requests to small fast models, serving repeated semantic queries from Redis, and logging per-tenant token spend.

## Stack
Python (FastAPI) or Node.js, Redis (with vector search or embeddings), OpenAI-compatible API, provider adapters

## Build plan
1. OpenAI-compatible /v1/chat/completions endpoint
2. Complexity classifier (rules + small model) choosing the model tier
3. Semantic cache in Redis with similarity threshold and TTL
4. Per-tenant token and cost ledger with a dashboard endpoint

## Definition of done
Cache hit rate and cost savings measured on a replayed workload; routing decisions logged.

## Working rules for Claude
- Never commit secrets. Keep keys in `.env` and commit `.env.example` only.
- Use synthetic or public data. Do not use real customer data or PHI.
- Keep a `README.md` in this folder updated with setup, run, and test commands once built.
- Add tests for the core logic and an evaluation or benchmark where the goal says measurable.
- Log decisions in a `DECISIONS.md` file when you choose between approaches.
