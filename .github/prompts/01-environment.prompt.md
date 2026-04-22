---
description: "Phase 1 — Set up local environment: Docker, Neo4j, Python deps, smoke test."
mode: "agent"
---

# /01-environment

You are helping set up Phase 1 of the Thrivent Graph-RAG demo. Read `PLAN.md` § Phase 1 for the acceptance criteria. Read `.github/copilot-instructions.md` for standing constraints.

## What to produce

1. **`docker-compose.yml`** — Neo4j 5.x Community with:
   - APOC plugin enabled via `NEO4JLABS_PLUGINS='["apoc"]'` or the newer `NEO4J_PLUGINS` env var (whichever the current `neo4j:5` image expects — verify by checking the image's `/startup/docker-entrypoint.sh`).
   - Auth from `.env` (`NEO4J_AUTH=neo4j/${NEO4J_PASSWORD}`).
   - Ports 7474 (HTTP) and 7687 (Bolt).
   - Named volume for `/data` so the graph persists across restarts.
   - Healthcheck on `cypher-shell` so downstream scripts can wait for readiness.

2. **`pyproject.toml`** — dependencies:
   - `neo4j-graphrag` (latest, 1.14.x range)
   - `neo4j` (driver, for direct Cypher)
   - `boto3` (Bedrock)
   - `pydantic` (v2)
   - `python-dotenv`
   - `rich` (CLI output)
   - `streamlit` (UI, needed in Phase 5 — include now)
   - Dev: `ruff`, `pytest`

3. **`src/config.py`** — a single module exposing:
   - `NEO4J_URI`, `NEO4J_USER`, `NEO4J_PASSWORD` (from env)
   - `AWS_REGION`, `AWS_PROFILE`
   - `BEDROCK_LLM_MODEL_ID = "us.anthropic.claude-sonnet-4-6-v1:0"` (cross-region inference profile; verify against `docs/bedrock-setup.md` and swap prefix to match your region / compliance needs)
   - `BEDROCK_EMBEDDING_MODEL_ID = "amazon.titan-embed-text-v2:0"`
   - `EMBEDDING_DIM = 1024`
   - `VECTOR_INDEX_NAME = "chunk_embeddings"`
   - `FULLTEXT_INDEX_NAME = "chunk_fulltext"`
   - A `get_driver()` helper returning `neo4j.GraphDatabase.driver(...)`.

4. **`src/smoke_test.py`** — executable via `python -m src.smoke_test`. Does three things, printing `✓` or `✗` for each:
   - Connect to Neo4j, run `RETURN 1`.
   - Call `apoc.version()` to confirm APOC is loaded.
   - Instantiate a `boto3` `bedrock-runtime` client and call `converse` with a one-line prompt ("Say 'bedrock ok' and nothing else."). Print the response text.

5. **`.gitignore`** — standard Python + `.env` + `.venv/`.

## Non-goals for this phase

- Do not write the Bedrock adapter classes yet. The smoke test uses `boto3` directly, inline, to verify credentials and model access only.
- Do not define the graph schema or load data.
- Do not touch `src/llm/`, `src/embeddings/`, `src/retrievers/`, `src/ui/`, `src/ingestion/`.

## Verify before moving on

Tell the user to run:

```bash
cp .env.example .env
# edit .env
docker compose up -d
python -m src.smoke_test
```

Expected output contains three `✓` lines.
