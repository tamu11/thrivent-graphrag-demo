# PLAN.md — Thrivent Graph-RAG demo build plan

This is the execution plan. Work through the phases top-to-bottom. Each phase has a **Copilot prompt** you can invoke in Chat (e.g. `/01-environment`) that expands the brief here into concrete code suggestions.

**Estimated total effort**: ~1 working day for phases 1–6, plus ~half a day for phase 7 (narrative + rehearsal).

---

## Phase 0 — Prerequisites (do these before opening VS Code)

- [ ] AWS account with Bedrock model access approved for:
  - `anthropic.claude-sonnet-4-5-20250929-v1:0` (or the current Sonnet 4.5 model ID; see `docs/bedrock-setup.md` for how to confirm)
  - `amazon.titan-embed-text-v2:0`
  - Requested in the same region you plan to use (`us-east-1` and `us-west-2` have the broadest Bedrock model availability; `docs/bedrock-setup.md` walks through confirming model availability in your region).
- [ ] AWS credentials configured locally via one of: `aws configure sso`, `aws configure` (long-lived keys — discouraged), or a named profile in `~/.aws/credentials`.
- [ ] Docker Desktop installed and running (Apple Silicon is fine — `neo4j:5` is multi-arch).
- [ ] Python 3.12 or 3.13 installed (`pyenv install 3.12.7` or via `uv python install 3.12`). Not 3.14.
- [ ] VS Code with extensions:
  - GitHub Copilot
  - GitHub Copilot Chat
  - Python (Microsoft)
  - Neo4j (official, for `.cypher` syntax highlighting)
- [ ] `uv` installed (`curl -LsSf https://astral.sh/uv/install.sh | sh`) — optional but recommended.

---

## Phase 1 — Local environment + Neo4j

**Copilot prompt**: `/01-environment`

**Goal**: Neo4j running in Docker with APOC, Python project initialized, `.env` populated, smoke test passes.

- [ ] Clone/copy this scaffold into your target workspace.
- [ ] Copy `.env.example` → `.env`. Fill in `NEO4J_PASSWORD` (anything — it's local), `AWS_REGION`, `AWS_PROFILE` (if using SSO/named profile).
- [ ] `docker compose up -d` — starts Neo4j 5.x with APOC enabled.
- [ ] Visit `http://localhost:7474`, log in as `neo4j` with your password. Confirm APOC is installed: `RETURN apoc.version();`
- [ ] `uv sync` (or `pip install -r requirements.txt`) to install dependencies.
- [ ] Run `python -m src.smoke_test` — should connect to Neo4j AND make one Bedrock `converse` call with a trivial prompt.

**Done when**: You see "Neo4j OK" and "Bedrock OK — model responded: …" in the console.

---

## Phase 2 — Bedrock adapters for LLM + embeddings

**Copilot prompt**: `/02-bedrock-adapter`

**Goal**: Two adapter classes that conform to `neo4j-graphrag-python`'s interfaces and route through `boto3` `bedrock-runtime`.

- [ ] `src/llm/bedrock_llm.py`: `class BedrockLLM(LLMInterface)` implementing `invoke()` and `ainvoke()`. Use `bedrock-runtime.converse` (not the legacy `invoke_model` API). Target Claude Sonnet 4.5.
- [ ] `src/embeddings/bedrock_embeddings.py`: `class BedrockEmbeddings(Embedder)` implementing `embed_query(text: str) -> list[float]`. Use `amazon.titan-embed-text-v2:0`, dimensions=1024.
- [ ] `src/config.py`: single source of truth for `EMBEDDING_DIM = 1024`, `VECTOR_INDEX_NAME = "chunk_embeddings"`, `FULLTEXT_INDEX_NAME = "chunk_fulltext"`, model IDs, region.
- [ ] Add a `test_bedrock.py` script that embeds "hello world" and prints `len(vec), vec[:3]` — confirms dimensions.

**Done when**: `python -m src.test_bedrock` prints `1024, [0.0123, -0.0456, 0.0789]` (values will differ).

**Key gotchas** (from framework memo):
- Titan v2 = 1024 dims, NOT 1536 (OpenAI). Your vector index must match.
- `bedrock-runtime.converse` is the right API — ignore older examples that use `invoke_model` with Anthropic's legacy `messages` wrapper.
- Credentials come from the default chain. Do not pass `aws_access_key_id` explicitly.

---

## Phase 3 — Schema + hand-authored corpus + ingestion

**Copilot prompt**: `/03-schema-ingestion`

**Goal**: Neo4j loaded with a small, hand-crafted corpus of synthetic Thrivent-flavored documents with explicit relationships.

**Read first**: [`docs/schema.md`](./docs/schema.md).

- [ ] `src/ingestion/corpus.py`: Pydantic models (`Document`, `Chunk`, `Product`, `Rider`, `Regulation`, `Jurisdiction`) plus a module-level constant `CORPUS: list[Document]` containing 30–80 entries. Include at least:
  - 3 products with 2–3 riders each
  - At least one `SUPERSEDES` chain (old rider → new rider)
  - 3 jurisdictions (e.g., WI, MN, national)
  - 2–3 regulations referenced by multiple products
- [ ] `src/ingestion/load.py`:
  1. Open a Neo4j session.
  2. Drop existing constraints/indexes (idempotent reload).
  3. Create uniqueness constraints on each label's primary key.
  4. `MERGE` all nodes and relationships from `CORPUS`.
  5. For each `Chunk`, call `BedrockEmbeddings.embed_query(chunk.content)` and SET the `embedding` property.
  6. Create the vector index via `neo4j_graphrag.indexes.create_vector_index(driver, name=VECTOR_INDEX_NAME, label="Chunk", embedding_property="embedding", dimensions=EMBEDDING_DIM, similarity_fn="cosine")`.
  7. Create the fulltext index: `CREATE FULLTEXT INDEX chunk_fulltext IF NOT EXISTS FOR (n:Chunk) ON EACH [n.content]`.
- [ ] Print a summary table (rich.table) at the end: N documents, N chunks, N relationships, N embeddings written.

**Done when**: In Neo4j Browser, `MATCH (n) RETURN count(n)` returns the expected count, AND `SHOW INDEXES` lists both `chunk_embeddings` (VECTOR) and `chunk_fulltext` (FULLTEXT).

---

## Phase 4 — Retrievers: baseline + three graph retrievers

**Copilot prompt**: `/04-retrievers`

**Goal**: Four interchangeable retrievers, all behind a common interface, backed by the same Neo4j DB and same embeddings.

- [ ] `src/retrievers/vector_baseline.py`: uses `neo4j_graphrag.retrievers.VectorRetriever` against `chunk_embeddings`. This is the **"pure vector RAG" baseline** the graph retrievers are measured against.
- [ ] `src/retrievers/cypher/supersession.cypher`: Cypher that returns chunks belonging only to riders that are NOT superseded. ~10 lines. Readable on a slide.
- [ ] `src/retrievers/graph_supersession.py`: wraps `HybridCypherRetriever` with the supersession Cypher loaded from the `.cypher` file at import time.
- [ ] `src/retrievers/cypher/jurisdiction.cypher`: filters by `$jurisdiction` parameter on `APPLIES_IN_JURISDICTION` edges.
- [ ] `src/retrievers/graph_jurisdiction.py`: same wrapping pattern.
- [ ] `src/retrievers/cypher/temporal.cypher`: filters by `effective_from <= $as_of_date AND (effective_until IS NULL OR effective_until > $as_of_date)`.
- [ ] `src/retrievers/graph_temporal.py`: same wrapping pattern.

Every retriever exposes the same method: `retrieve(query: str, **kwargs) -> list[RetrievedChunk]` where `RetrievedChunk` is a Pydantic model with `content`, `score`, `source_id`, and an optional `explanation` field populated by the Cypher (e.g., "effective 2024-06-01, jurisdiction WI").

**Done when**: You can run a Python REPL / notebook and call each retriever with the same query, comparing results side by side.

---

## Phase 5 — Demo UI (Streamlit)

**Copilot prompt**: `/05-demo-ui`

**Goal**: A single-page Streamlit app presenters can drive live. Layout:

```
+---------------------------------------------------------------+
| [Retriever dropdown: Vector / Supersession / Jurisdiction /   |
|                      Temporal]                                |
| [Query textbox]             [As-of date]  [Jurisdiction]      |
| [Run button]                                                   |
+---------------------------------------------------------------+
|  ┌──────────────── Retrieved chunks ───────────────────────┐  |
|  │ score  source_id         explanation   preview          │  |
|  │ 0.87   rider_R-401       effective …   "Surrender …"    │  |
|  │ 0.82   rider_R-401       effective …   "As of …"        │  |
|  └──────────────────────────────────────────────────────────┘  |
|  ┌────────────────── Generated answer ────────────────────┐   |
|  │  (Claude Sonnet 4.5 response, streamed)                │   |
|  └──────────────────────────────────────────────────────────┘  |
|  ┌────── Cypher that ran (collapsible, syntax-highlighted)┐   |
|  │  MATCH (c:Chunk) ...                                    │   |
|  └──────────────────────────────────────────────────────────┘  |
+---------------------------------------------------------------+
```

- [ ] Dropdown toggles retriever.
- [ ] "As-of date" and "Jurisdiction" inputs only enable when the relevant retriever is selected.
- [ ] Retrieved chunks table shows `score`, `source_id`, `explanation`, content preview.
- [ ] Generated answer is streamed from `BedrockLLM` via Streamlit's `st.write_stream`.
- [ ] The actual Cypher executed is displayed in a collapsible `st.expander("Cypher that ran")` block, syntax-highlighted with `st.code(..., language="cypher")`.
- [ ] A sidebar preset of 5–6 **demo questions** the presenter clicks to populate the query box instantly (see `docs/demo-narrative.md`).

**Done when**: `streamlit run src/ui/app.py` opens the UI, all four retrievers return results, Cypher is visible, answers stream.

---

## Phase 6 — Tabular-data comparison (optional but recommended)

**Goal**: A small detour in the demo showing why the same reasoning applies to structured enterprise data (Salesforce, Datadog).

**Read first**: [`docs/graph-vs-tabular.md`](./docs/graph-vs-tabular.md).

- [ ] `tabular_comparison/salesforce_as_rows.py`: 20 fake Account/Opportunity/Contact rows flattened into natural-language strings, embedded, stored in a second vector index (`salesforce_rows`). Answer a multi-hop question ("Which accounts closed-won in Q4 with a renewal due in 90 days?") using pure vector similarity. Show that it's lossy.
- [ ] `tabular_comparison/salesforce_as_graph.py`: same 20 rows, but modeled as `(:Account)-[:HAS_OPPORTUNITY]->(:Opportunity)` etc. Answer the same question with a 6-line Cypher query. Show that it's exact.
- [ ] Add a second Streamlit tab ("CRM mini-demo") that runs both and shows them side-by-side.

**Done when**: The on-screen contrast is obvious: vector search returns semantically-similar-but-wrong rows; graph query returns the exact set.

---

## Phase 7 — Demo narrative + rehearsal

**Read**: [`docs/demo-narrative.md`](./docs/demo-narrative.md) — the actual script.

- [ ] Walk through the narrative once with the UI open. Time it. Target 20 minutes + Q&A.
- [ ] Verify each "teaching moment" has a visible on-screen artifact (retrieval row, Cypher expander, table comparison).
- [ ] Prepare a one-slide fallback PDF of the Neo4j graph viz in case the live DB is slow.
- [ ] Dry-run the Bedrock path end-to-end on the network you'll actually present from. Bedrock latency varies by region.

---

## Phase 8 — Nice-to-haves (time permitting)

- [ ] Neo4j Bloom perspective or a static PNG of the graph for the "show the schema" slide.
- [ ] A tiny eval script (`src/eval/run.py`) that runs each retriever against a fixed set of 10 questions with known correct chunks, and prints precision@k per retriever. This is **the closing slide** — quantifies the improvement.
- [ ] Graphiti spike as a third arm: ingest a handful of documents via `add_episode()` and show its bi-temporal edges. Scope-creep warning — only attempt if phases 1–7 are solid.

---

## Kill criteria — stop if any of these are true

- Bedrock model access is not approved in your region 24 hours before the demo → escalate before continuing.
- Neo4j Docker container won't start on your machine after 30 minutes of troubleshooting → fall back to [Neo4j AuraDB Free](https://neo4j.com/cloud/aura-free/) and change `NEO4J_URI` in `.env`.
- Titan embedding dim mismatch with the vector index → drop and recreate the index via `src/ingestion/load.py --reset`. Do not paper over.
