# ResearchOS

How can a reader check a research report without retracing every search? ResearchOS pairs each factual claim with the passage that supports it and flags questions the sources leave open.

## Architecture

Decomposition → parallel search → hybrid retrieval → verification → review

1. A FastAPI endpoint accepts a question. A LangGraph coordinator splits it into subquestions and checkpoints the run.
2. Parallel agents search the web, uploaded documents and GitHub. A read-only Model Context Protocol (MCP) adapter limits repository access to retrieval tools.
3. The retrieval layer combines BM25 keyword matches with dense vectors in Qdrant. Reciprocal rank fusion merges the lists before reranking. Each passage retains its source URL and location.
4. A verifier checks individual claims against the retrieved excerpts. Unsupported claims go back for a targeted search. If the evidence still falls short, the report records the gap.
5. A reviewer inspects the citations in Next.js and approves the report or requests revisions. Checkpoints preserve completed searches across review cycles.

## Run contract

| Endpoint | Purpose |
| --- | --- |
| `POST /runs` | Start a run and return its ID |
| `GET /runs/{id}/events` | Stream progress via server-sent events |
| `POST /runs/{id}/approve` | Resume the reviewed run |

## Evaluation case

Ask which of two databases has lower write latency. Supply a feature guide for each database but no comparable benchmark. A supported answer can compare documented features and must leave the latency ranking unresolved. Add a controlled benchmark and check that the revised answer cites the exact table and workload.

Track retrieval recall@5, citation support, latency and cost per run separately. A fast answer with an unsupported comparison still fails the case.

**Technologies** · Python, FastAPI, LangGraph, LangChain, Qdrant, MCP, Next.js
