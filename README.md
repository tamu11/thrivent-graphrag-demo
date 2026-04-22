# Thrivent Graph-RAG Demo

A hand-curated Graph-RAG demo built on **`neo4j-graphrag-python`** and **Amazon Bedrock** (Claude Sonnet 4.5 + Titan Embeddings v2), designed to teach an audience:

1. How Graph-RAG **ingestion** works when you bring your own schema (no LLM extraction).
2. How Graph-RAG **retrieval** works — Cypher traversals layered on top of vector search.
3. Why graph traversals beat naive embedding search for **supersession**, **jurisdiction**, and **as-of-date temporal** questions.
4. How the same lesson generalizes from unstructured policy docs to **structured enterprise data** (Salesforce CRM, Datadog telemetry) — and why flattening structured data into embeddings throws away the most useful signal.

## Why this stack

Per the framework selection memo, `neo4j-graphrag-python` is the right primary tool when the demo premise is *"we design the edges, not an LLM."* It ships a `HybridCypherRetriever` that takes a vector index + fulltext index + your own Cypher `retrieval_query` — which is exactly the primitive for modeling supersession and temporal validity.

## Read these first

| Doc | Purpose |
|---|---|
| [`PLAN.md`](./PLAN.md) | **Start here.** Phased build plan you drive with Copilot. |
| [`docs/architecture.md`](./docs/architecture.md) | High-level component diagram + data flow. |
| [`docs/schema.md`](./docs/schema.md) | Graph schema: node labels, relationships, properties. |
| [`docs/bedrock-setup.md`](./docs/bedrock-setup.md) | AWS account / IAM / model-access steps. |
| [`docs/demo-narrative.md`](./docs/demo-narrative.md) | What you actually say during the demo. |
| [`docs/graph-vs-tabular.md`](./docs/graph-vs-tabular.md) | The Salesforce / Datadog teaching piece. |

## How to work this with Copilot in VS Code

1. Open this folder as a workspace in VS Code.
2. `.github/copilot-instructions.md` is automatically loaded as repo-wide context for Copilot Chat and inline suggestions — you do not need to attach it manually.
3. For each phase in `PLAN.md`, invoke the matching slash-command prompt in Copilot Chat:
   - `/01-environment`
   - `/02-bedrock-adapter`
   - `/03-schema-ingestion`
   - `/04-retrievers`
   - `/05-demo-ui`
4. Keep the relevant doc open in a side editor so Copilot can see it as context.

## Ground rules (also enforced via `copilot-instructions.md`)

- **No LLM-driven graph extraction.** Edges are authored by hand. The whole demo collapses if edges are inferred.
- **Cypher is visible, not hidden.** Store retrieval queries in plain `.cypher` files so the audience can read them on screen.
- **Python 3.12 or 3.13.** Not 3.14 (spaCy import bug, per the framework memo).
- **Titan Embeddings v2 = 1024 dimensions.** The vector index MUST match.
