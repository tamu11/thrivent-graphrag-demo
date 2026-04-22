---
description: "Phase 3 — Define hand-authored corpus + ingest into Neo4j with embeddings. NO LLM extraction."
mode: "agent"
---

# /03-schema-ingestion

You are implementing Phase 3 of `PLAN.md`. This is the phase where the demo's thesis lives or dies: **all edges are hand-authored**. Under no circumstances introduce `SimpleKGPipeline`, `LLMGraphTransformer`, or any LLM-driven extraction.

Read `docs/schema.md` before writing code. The schema there is the contract.

## What to produce

### 1. `src/ingestion/corpus.py`

Pydantic v2 models exactly matching `docs/schema.md`:

- `Chunk`: `id: str`, `content: str`, `document_id: str`, `position: int`
- `Document`: `id: str`, `title: str`, `doc_type: Literal["product", "rider", "regulation", "guidance"]`, `effective_from: date`, `effective_until: date | None`, `chunks: list[Chunk]`
- `Product`: `id: str`, `name: str`, `category: str`
- `Rider`: `id: str`, `name: str`, `product_id: str`, `effective_from: date`, `effective_until: date | None`, `supersedes_id: str | None`
- `Regulation`: `id: str`, `name: str`, `citation: str`, `effective_from: date`
- `Jurisdiction`: `code: str` (e.g., "WI", "MN", "US"), `name: str`

Plus a module-level constant `CORPUS` containing ~40 hand-authored records. Include these required elements:

- **At least one supersession chain**: Rider `R-315` (effective 2020-01-01) superseded by `R-401` (effective 2024-06-01). Both reference the same `Product` but have materially different content (e.g., different surrender-charge schedules). This is the core supersession demo.
- **Jurisdictional variation**: At least one rider valid only in `WI` and another valid only in `MN`, plus one `US`-wide regulation that both reference.
- **Temporal ambiguity**: At least one regulation amended mid-2023 — old version effective 2020-01-01 → 2023-06-30, new version effective 2023-07-01 onward. A question like "What was the rule on March 15, 2023?" must return the old version.

Each `Chunk.content` should be 2–4 sentences of plausible-sounding (but synthetic) insurance/regulatory text. Do NOT use real Thrivent content.

### 2. `src/ingestion/cypher/schema.cypher`

Idempotent constraints:

```cypher
CREATE CONSTRAINT chunk_id IF NOT EXISTS FOR (c:Chunk) REQUIRE c.id IS UNIQUE;
CREATE CONSTRAINT document_id IF NOT EXISTS FOR (d:Document) REQUIRE d.id IS UNIQUE;
CREATE CONSTRAINT product_id IF NOT EXISTS FOR (p:Product) REQUIRE p.id IS UNIQUE;
CREATE CONSTRAINT rider_id IF NOT EXISTS FOR (r:Rider) REQUIRE r.id IS UNIQUE;
CREATE CONSTRAINT regulation_id IF NOT EXISTS FOR (reg:Regulation) REQUIRE reg.id IS UNIQUE;
CREATE CONSTRAINT jurisdiction_code IF NOT EXISTS FOR (j:Jurisdiction) REQUIRE j.code IS UNIQUE;
```

### 3. `src/ingestion/load.py`

Runnable as `python -m src.ingestion.load [--reset]`. Steps:

1. Parse `--reset` flag. If set, run `MATCH (n) DETACH DELETE n` and drop both indexes before proceeding.
2. Execute `schema.cypher`.
3. For each `Product`, `Rider`, `Regulation`, `Jurisdiction`, `Document`, `Chunk` in `CORPUS`, run a `MERGE` query setting all properties. Use `UNWIND $batch AS row` pattern for efficiency (even though the corpus is small — it's better Cypher hygiene for the audience to see).
4. Create typed relationships:
   - `(:Document)-[:HAS_CHUNK]->(:Chunk)` with `position` property
   - `(:Rider)-[:BELONGS_TO]->(:Product)`
   - `(:Rider)-[:SUPERSEDES]->(:Rider)` (newer → older; only where `supersedes_id` is set)
   - `(:Rider)-[:APPLIES_IN]->(:Jurisdiction)` (many-to-many)
   - `(:Document)-[:DESCRIBES]->(:Rider | :Regulation | :Product)` (one-of, based on `doc_type`)
   - `(:Document)-[:REFERENCES]->(:Regulation)` (many-to-many where the text cites a reg)
5. For each `Chunk`, call `BedrockEmbeddings.embed_query(chunk.content)` and `SET c.embedding = $vec` via a parameterized query. Show progress with `rich.progress.track`.
6. Create the vector index:
   ```python
   from neo4j_graphrag.indexes import create_vector_index
   create_vector_index(driver, name=VECTOR_INDEX_NAME, label="Chunk",
                       embedding_property="embedding", dimensions=EMBEDDING_DIM,
                       similarity_fn="cosine")
   ```
7. Create the fulltext index:
   ```cypher
   CREATE FULLTEXT INDEX chunk_fulltext IF NOT EXISTS FOR (n:Chunk) ON EACH [n.content];
   ```
8. Print a `rich.table.Table` summary: counts per label, count per relationship type, embeddings written, time elapsed.

### 4. Sanity-check query

Print the result of this Cypher at the end of the load for operator reassurance:

```cypher
MATCH (new:Rider)-[:SUPERSEDES]->(old:Rider)
RETURN old.id AS old, new.id AS new, new.effective_from AS since
ORDER BY since;
```

Operator should see the `R-315 → R-401` chain listed.

## Hard rules

- NO LLM extraction. Copilot should never suggest `SimpleKGPipeline`, `pipelineBuilder`, or similar.
- All dates are `date` objects → serialized as ISO strings → stored via Cypher `date()` conversion.
- All Cypher parameterized with `$name`; never string-interpolate.
- Idempotent. Running `load.py` twice without `--reset` should not duplicate anything.

## Verify before moving on

```bash
python -m src.ingestion.load --reset
```

Output ends with the supersession chain printed. In Neo4j Browser:

```cypher
SHOW INDEXES;  // chunk_embeddings (VECTOR, 1024) + chunk_fulltext (FULLTEXT) visible
MATCH (n) RETURN labels(n)[0] AS label, count(*) AS n ORDER BY n DESC;
```
