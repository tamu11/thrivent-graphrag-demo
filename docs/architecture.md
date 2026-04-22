# Architecture

## Component diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Streamlit UI (src/ui/app.py)                 │
│  • Retriever dropdown                                               │
│  • Query box + filters (as-of date, jurisdiction)                   │
│  • Retrieved chunks table                                           │
│  • Streamed answer                                                  │
│  • Cypher inspector                                                 │
└───────────────┬─────────────────────────────────────────────────────┘
                │
        ┌───────┴────────┐
        │                │
        ▼                ▼
┌──────────────┐   ┌─────────────────────────────────────────────────┐
│  BedrockLLM  │   │                   Retrievers                    │
│  (Claude     │   │  ┌────────────────┐  ┌──────────────────────┐   │
│   Sonnet     │   │  │ VectorRetriever│  │ VectorCypherRetriever│   │
│   4.5)       │   │  │   (baseline)   │  │  ├─ supersession.cyp │   │
│              │   │  │                │  │  ├─ jurisdiction.cyp │   │
│              │   │  │                │  │  └─ temporal.cypher  │   │
│              │   │  └────────┬───────┘  └──────────┬───────────┘   │
│              │   │           │                     │               │
└──────┬───────┘   └───────────┼─────────────────────┼───────────────┘
       │                       │                     │
       │                       ▼                     ▼
       │             ┌──────────────────────────────────────┐
       │             │         Neo4j 5.x (Docker)           │
       │             │  ─────────────────────────────────   │
       │             │  Nodes: Document, Chunk, Product,    │
       │             │         Rider, Regulation,           │
       │             │         Jurisdiction                 │
       │             │  Edges: HAS_CHUNK, BELONGS_TO,       │
       │             │         SUPERSEDES, APPLIES_IN,      │
       │             │         DESCRIBES, REFERENCES        │
       │             │  Indexes:                            │
       │             │    • chunk_embeddings (VECTOR, 1024) │
       │             │    • chunk_fulltext (FULLTEXT)       │
       │             └──────────────────┬───────────────────┘
       │                                │
       │       ┌────────────────────────┘
       │       │
       │       ▼                    ┌────────────────────────────┐
       │   ┌───────────────────┐    │   src/ingestion/load.py    │
       │   │BedrockEmbeddings  │◄───┤   (hand-authored corpus    │
       │   │(Titan v2, 1024d)  │    │    → MERGE statements)     │
       │   └──────┬────────────┘    └────────────────────────────┘
       │          │
       ▼          ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       Amazon Bedrock (us-east-1)                    │
│  • anthropic.claude-sonnet-4-5-20250929-v1:0 (LLM)                  │
│  • amazon.titan-embed-text-v2:0 (embeddings, 1024 dim)              │
└─────────────────────────────────────────────────────────────────────┘
```

## Data flow — ingestion (one-time, ~30 seconds)

1. Operator runs `python -m src.ingestion.load --reset`.
2. `corpus.py` is imported — its module-level `CORPUS` constant is a list of Pydantic `Document` objects.
3. `load.py` opens a Neo4j session, runs `schema.cypher` to create constraints.
4. For each entity, runs a parameterized `MERGE` query.
5. For each `Chunk`, calls `BedrockEmbeddings.embed_query(content)` → 1024-dim vector → `SET c.embedding = $vec`.
6. Creates the vector index (cosine, 1024 dim) and fulltext index.
7. Prints a summary table.

**No LLM is involved in deciding what the edges are.** The operator wrote them. This is the demo's core claim.

## Data flow — retrieval (per query)

1. User types a question in Streamlit.
2. UI calls the selected retriever's `retrieve(query, **filters)`.
3. Retriever calls `BedrockEmbeddings.embed_query(query)` → query vector.
4. Retriever submits a Cypher call to Neo4j:
   - **Vector baseline**: `db.index.vector.queryNodes($index, $top_k, $vec)` — cosine top-k.
   - **Graph retrievers**: same `queryNodes` call, over-fetched 5×, then filtered through a graph traversal (e.g., `WHERE NOT EXISTS { (newer)-[:SUPERSEDES]->(r) }`) before truncating to top-k.
5. Retriever returns `list[RetrievedChunk]` — same shape regardless of mode.
6. UI assembles a context prompt, calls `BedrockLLM.stream(prompt)`, and renders the streamed tokens.
7. UI shows the Cypher that executed in a collapsible panel.

## Why this architecture, not LightRAG or Microsoft GraphRAG

See the framework selection memo in the parent project. TL;DR: for a demo whose thesis is *"the graph is hand-designed, and here is the Cypher that proves it,"* any framework that inserts LLM extraction or its own proprietary retrieval conventions between you and the database adds abstraction without adding demo value. `neo4j-graphrag-python` is a thin wrapper that gets out of the way.

## Scaling beyond the demo (not in scope, but answers a likely Q&A question)

For a real Thrivent deployment, the same architecture supports:

- **Larger corpora**: move embedding generation to an async batch (e.g., Step Functions + Bedrock Batch), stream updates via Neo4j's Change Data Capture.
- **Multi-tenant isolation**: Neo4j databases per tenant, or label-based partitioning.
- **Hybrid edges**: mix hand-authored edges (authoritative — supersession, jurisdiction) with LLM-suggested edges (advisory — topical similarity). Flag the latter with a `source: 'llm'` property and a confidence score so retrieval logic can weight or exclude them.
- **Observability**: wrap retrievers in an OpenTelemetry span, emit the Cypher + parameters + chunk IDs + score distribution as span attributes.

None of this belongs in the demo. Call it out if asked; otherwise stay focused.
