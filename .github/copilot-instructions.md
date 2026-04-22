# Copilot instructions — Thrivent Graph-RAG demo

These are repo-wide instructions. GitHub Copilot in VS Code reads this file automatically. Treat everything here as a standing rule unless a specific prompt file overrides it.

## Project identity

This project is a **Graph-RAG demo for a Thrivent audience**, built to contrast:

- A **pure-vector baseline** (embedding chunks of policy documents, top-k cosine search).
- A **hand-curated Graph-RAG** approach (same chunks, plus explicit typed edges: `SUPERSEDES`, `APPLIES_IN_JURISDICTION`, `REFERENCES`, with `effective_from` / `effective_until` properties).
- A short comparison segment showing the **same lesson applied to structured data** (Salesforce records, Datadog events): why flattening-then-embedding loses signal.

## Stack (non-negotiable)

- **Framework**: [`neo4j-graphrag-python`](https://github.com/neo4j/neo4j-graphrag-python) (Apache-2.0). NOT LightRAG, NOT Microsoft GraphRAG, NOT LlamaIndex PropertyGraphIndex.
- **Graph DB**: Neo4j 5.x Community via Docker Compose, with the APOC plugin.
- **LLM**: Claude Sonnet 4.6 via Amazon Bedrock (preferred — released Feb 2026, 1M-token context window, cheaper than 4.5). Use a cross-region inference profile, NOT the bare model ID: e.g. `us.anthropic.claude-sonnet-4-6-v1:0` or `global.anthropic.claude-sonnet-4-6-v1:0`. Sonnet 4.5 (`us.anthropic.claude-sonnet-4-5-20250929-v1:0`) is an acceptable fallback. Bare model IDs without the `us.`/`global.` prefix will return "on-demand throughput not supported" errors. Full details in `docs/bedrock-setup.md`. Accessed through `boto3` `bedrock-runtime.converse`.
- **Embeddings**: Amazon Titan Text Embeddings v2 (`amazon.titan-embed-text-v2:0`), **1024 dimensions**.
- **Python**: 3.12 or 3.13. Do NOT target 3.14.
- **Package manager**: `uv` preferred, `pip` acceptable.
- **Demo UI**: Streamlit.

## Hard rules Copilot MUST follow

1. **Never suggest LLM-driven graph extraction.** No `SimpleKGPipeline`, no `graphiti.add_episode`, no `LLMGraphTransformer`. All edges in this repo are authored by hand via `MERGE` statements in `.cypher` files or typed Python dicts. Extraction-based ingestion defeats the entire demo premise.

2. **Never suggest LightRAG, Microsoft GraphRAG, Cognee, R2R, nano-graphrag, or LlamaIndex** as alternative frameworks. The framework decision is locked.

3. **Keep Cypher visible and inspectable.** Retrieval queries live in `src/retrievers/cypher/*.cypher` files, loaded at runtime. Do NOT embed multi-line Cypher strings inside Python code — the audience needs to read the Cypher on screen.

4. **Parameterize all Cypher.** Use `$param` placeholders. Never f-string values into queries.

5. **Titan v2 = 1024 dims.** When creating vector indexes, set `dimensions=1024` and `similarity_fn="cosine"`. When in doubt, reference the constant `EMBEDDING_DIM = 1024` from `src/config.py`.

6. **Bedrock access goes through a single adapter class.** One `BedrockLLM` subclass of `neo4j_graphrag.llm.LLMInterface` in `src/llm/bedrock_llm.py`, one `BedrockEmbeddings` subclass of `neo4j_graphrag.embeddings.Embedder` in `src/embeddings/bedrock_embeddings.py`. Do not instantiate `boto3` clients elsewhere.

7. **Credentials come from the AWS SDK default credential chain** (profile, env vars, IAM role). Do NOT hardcode keys. `.env` holds only non-secret config (`AWS_REGION`, `BEDROCK_MODEL_ID`, `NEO4J_URI`, etc.) plus local Neo4j password.

8. **Temporal properties are ISO 8601 date strings** on relationships and nodes: `effective_from`, `effective_until`, `as_of_date`. Never use epoch ints. Cypher comparisons use Neo4j's `date()` function.

9. **The corpus is small** (30–80 hand-authored documents). Do NOT introduce streaming ingestion, batch jobs, message queues, or horizontal scaling. If a suggestion involves Celery, Kafka, or Airflow, it is wrong.

10. **The demo narrative is the product.** Every code artifact should map cleanly to a line the presenter will say aloud. When in doubt, optimize for on-screen legibility over engineering elegance.

## Repo layout (expected)

```
thrivent-graphrag-demo/
├── README.md
├── PLAN.md
├── .github/
│   ├── copilot-instructions.md        ← you are here
│   └── prompts/
│       ├── 01-environment.prompt.md
│       ├── 02-bedrock-adapter.prompt.md
│       ├── 03-schema-ingestion.prompt.md
│       ├── 04-retrievers.prompt.md
│       └── 05-demo-ui.prompt.md
├── docs/
│   ├── architecture.md
│   ├── schema.md
│   ├── bedrock-setup.md
│   ├── demo-narrative.md
│   └── graph-vs-tabular.md
├── docker-compose.yml
├── .env.example
├── pyproject.toml
├── src/
│   ├── __init__.py
│   ├── config.py                      ← single source of truth for model IDs, dims, index names
│   ├── llm/
│   │   └── bedrock_llm.py
│   ├── embeddings/
│   │   └── bedrock_embeddings.py
│   ├── ingestion/
│   │   ├── corpus.py                  ← Python dicts describing documents + edges
│   │   └── load.py                    ← runs MERGE statements + embeds chunks
│   ├── retrievers/
│   │   ├── vector_baseline.py
│   │   ├── graph_supersession.py
│   │   ├── graph_jurisdiction.py
│   │   ├── graph_temporal.py
│   │   └── cypher/
│   │       ├── supersession.cypher
│   │       ├── jurisdiction.cypher
│   │       └── temporal.cypher
│   └── ui/
│       └── app.py                     ← Streamlit harness
└── tabular_comparison/                ← optional "Salesforce/Datadog" mini-demo
    ├── salesforce_as_rows.py          ← naive flattened-embedding approach
    └── salesforce_as_graph.py         ← same data, graph-modeled
```

## Coding conventions

- Type hints on every public function signature.
- Use `pydantic.BaseModel` for structured inputs (corpus definitions, config).
- Use `rich.console.Console` for CLI output during ingestion — the audience watches the load script run.
- All scripts runnable as `python -m src.ingestion.load` (module style, not path style).
- Prefer `neo4j.GraphDatabase.driver` + explicit `session.execute_write`/`execute_read` over ORM patterns.

## When a user asks you to do something outside scope

Politely push back and reference `PLAN.md`. Scope creep to guard against:

- Adding auth / multi-tenancy.
- Replacing Streamlit with a React frontend.
- Swapping Bedrock for OpenAI "temporarily."
- Adding a second vector DB "for comparison" (the baseline is `VectorRetriever` on the same Neo4j index — that IS the comparison).
- Ingesting real Thrivent documents. The corpus is synthetic and hand-authored. Real documents require a separate data-governance conversation.
